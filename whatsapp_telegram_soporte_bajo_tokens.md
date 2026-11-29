# Soporte Rápido Automatizado con Telegram y WhatsApp
## Bajo consumo de tokens · Triggers por script · Mute cuando no hay cambios · Batch de mensajes

**Recomendación principal:** Telegram Bot API.  
WhatsApp Business Cloud API es viable solo si tus usuarios están exclusivamente allí y aceptas costos + fricción.

---

## 1. Comparación para el objetivo (soporte rápido + bajo tokens)

| Criterio | Telegram Bot API | WhatsApp Business Cloud API |
|----------|------------------|------------------------------|
| Costo de mensajería | Gratis | Per-message / per-conversation (desde jul 2025, y service desde oct 2026) |
| Setup | Minutos (@BotFather) | Días–semanas (verificación + BSP) |
| Trigger real | Webhook (event-driven) | Webhook (event-driven) |
| Ventana 24h / templates | No aplica (libre después del primer mensaje) | Obligatoria fuera de ventana |
| Batch / debounce | Fácil (script o n8n) | Fácil, pero más fricción |
| Mute cuando no hay cambios | Nativo en el script | Nativo en el script |
| Restricciones AI 2026 | Ninguna relevante | Prohíbe asistentes de propósito general (desde 15 ene 2026) |
| Latencia | Muy baja | Baja, pero con más capas |
| Multi-agente / fan-out | Excelente | Limitado |

**Conclusión:** Para el plan de hiper-optimización de tokens y respuestas rápidas, **Telegram gana claramente**. Usa WhatsApp solo como canal secundario si el alcance lo exige.

---

## 2. Arquitectura recomendada (reemplaza rutinas por scripts)

```
Usuario envía mensaje
        ↓
Webhook (Telegram / WhatsApp)
        ↓
Script receptor (FastAPI / Node / Python)
  - Valida firma / secret
  - Responde 200 OK inmediato (<100 ms)
  - Encola el mensaje (Redis / SQLite / archivo)
        ↓
Worker de batch + mute
  - Espera ventana corta (15–30 s) por chat
  - Si llegan más mensajes → los junta
  - Si no hay delta nuevo → mute (no despierta al agente)
  - Si hay contenido accionable → despierta al agente UNA sola vez
        ↓
Agente (Grok Bot / OpenAI / LangGraph / etc.)
  - Recibe el batch consolidado
  - Responde
  - El script envía la respuesta por la API
```

**Principios de bajo consumo:**
- Cero polling. Solo webhooks.
- Batch por chat (evita N llamadas al modelo por ráfaga).
- Mute: si el mensaje no aporta delta (saludo vacío, “ok”, spam), el script no despierta al agente.
- Estado externo corto (último mensaje procesado + hash) en lugar de historial largo.
- El agente solo se despierta cuando hay trabajo real.

---

## 3. Instalación y setup – Telegram (recomendado)

### 3.1 Crear el bot
1. Abre Telegram y habla con [@BotFather](https://t.me/BotFather).
2. `/newbot` → elige nombre y username.
3. Copia el **Bot Token**.

### 3.2 Webhook (event-driven)
```bash
curl -F "url=https://tu-dominio.com/telegram/webhook" \
     -F "secret_token=TU_SECRET_LARGO_ALEATORIO" \
     -F "allowed_updates=[\"message\",\"callback_query\"]" \
     https://api.telegram.org/bot<BOT_TOKEN>/setWebhook
```

### 3.3 Script receptor mínimo (Python + FastAPI ejemplo)
```python
from fastapi import FastAPI, Request, Header
import hashlib, hmac, time
from collections import defaultdict
import asyncio

app = FastAPI()
BOT_TOKEN = "TU_TOKEN"
SECRET = "TU_SECRET"
queues = defaultdict(list)
last_wake = {}

@app.post("/telegram/webhook")
async def webhook(request: Request, x_telegram_bot_api_secret_token: str = Header(None)):
    if x_telegram_bot_api_secret_token != SECRET:
        return {"ok": False}
    data = await request.json()
    if "message" in data and "text" in data["message"]:
        chat_id = data["message"]["chat"]["id"]
        text = data["message"]["text"].strip()
        queues[chat_id].append(text)
        # debounce
        asyncio.create_task(process_later(chat_id))
    return {"ok": True}

async def process_later(chat_id):
    await asyncio.sleep(20)  # ventana de batch
    if chat_id not in queues or not queues[chat_id]:
        return
    messages = queues[chat_id]
    queues[chat_id] = []
    combined = "\n".join(messages)
    # Mute si no hay contenido real
    if is_noise(combined):
        return
    # Aquí despiertas al agente UNA vez con el batch
    await wake_agent(chat_id, combined)

def is_noise(text: str) -> bool:
    noise = {"ok", "okay", "gracias", "thanks", "👍", "👌", "si", "sí", "no"}
    cleaned = text.lower().strip()
    return cleaned in noise or len(cleaned) < 3
```

### 3.4 Enviar respuesta
```python
import httpx
async def send_telegram(chat_id, text):
    async with httpx.AsyncClient() as client:
        await client.post(
            f"https://api.telegram.org/bot{BOT_TOKEN}/sendMessage",
            json={"chat_id": chat_id, "text": text, "parse_mode": "Markdown"}
        )
```

---

## 4. Instalación y setup – WhatsApp (solo si es necesario)

### 4.1 Requisitos
- Meta Business Account verificado
- Número de teléfono dedicado
- WhatsApp Business Account (WABA)
- Acceso a Cloud API (directo o vía BSP)

### 4.2 Webhook
- Registra la URL en Meta Developer Console.
- Verifica el `hub.verify_token`.
- Valida siempre la firma `X-Hub-Signature-256`.

### 4.3 Script receptor (estructura similar)
Mismo patrón: responde 200 inmediato, encola, batch + mute, despierta agente solo si hay delta.

**Restricciones importantes:**
- Fuera de la ventana de 24 h solo puedes enviar templates aprobados (cuestan).
- Desde enero 2026: no se permiten asistentes de propósito general.

---

## 5. Reglas de mute y batch (núcleo del ahorro)

1. **Ventana de batch**: 15–30 segundos por chat. Junta todos los mensajes que lleguen en ese periodo.
2. **Mute por ruido**:
   - Mensajes de < 3 caracteres
   - Lista negra: ok, gracias, 👍, sí, no, etc.
   - Hash del contenido igual al anterior (no hay delta)
3. **Un solo wake-up**: el agente recibe el texto concatenado una sola vez.
4. **Estado externo**:
   ```json
   {
     "chat_id": "123",
     "last_processed_hash": "abc...",
     "last_wake": "2026-11-29T12:00:00Z",
     "muted_until": null
   }
   ```
5. **Stop condition**: si el mismo error ocurre dos veces seguidas, mute temporal + notificación a humano.

---

## 6. Reemplazo de rutinas por scripts

| Antes (rutina) | Ahora (script) |
|----------------|----------------|
| Schedule cada 5–15 min que revisa “si hay mensajes” | Webhook + worker que solo actúa cuando llega algo |
| Agente que se despierta y re-lee todo el contexto | Script filtra y solo despierta con batch consolidado |
| Acuses y “sigo trabajando” | Script no envía nada si no hay delta |
| Polling de inbox | Evento push |

**Resultado esperado:** reducción de 70–90 % de wake-ups vacíos en el canal de soporte.

---

## 7. Checklist de implementación

1. Crea bot de Telegram (o configura WhatsApp si es obligatorio).
2. Expón un endpoint HTTPS público (Cloudflare Tunnel, ngrok, VPS, serverless).
3. Implementa el receptor + cola + debounce + mute.
4. Conecta el wake-up del agente solo cuando el script lo decide.
5. Prueba con ráfagas de mensajes y con mensajes de ruido.
6. Mide wake-ups antes/después durante 7 días.
7. Si usas WhatsApp, limita el alcance a conversaciones dentro de ventana o templates de bajo costo.

---

## 8. Notas de integración con Grok Bot / agentes existentes

- El script puede llamar a un endpoint interno o escribir en una cola/archivo que el agente ya observa.
- Preferible: el script envía un único mensaje consolidado al agente (por email interno, webhook propio o tool call).
- Mantén el contexto del agente corto; el script puede pasar solo el batch + un resumen de estado de 5 líneas.

---

**Generado:** 29 de noviembre de 2026  
**Objetivo:** respuestas rápidas de soporte con el mínimo de tokens posible, reemplazando rutinas por scripts event-driven.
