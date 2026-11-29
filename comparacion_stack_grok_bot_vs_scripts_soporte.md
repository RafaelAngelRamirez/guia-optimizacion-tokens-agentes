# Comparación: Stack actual Grok Bot vs enfoque Scripts + Webhooks
## Soporte rápido a clientes en WhatsApp y Telegram · Bajo consumo de tokens

**Fecha:** 29 de noviembre de 2026  
**Contexto:** Ultra · Angel como router central · Flota con MUTE-DELTA, Routinizer, Optimizacion de bots, puente Telegram existente.

---

## 1. Estado actual de tu stack (lo que ya tienes)

| Capacidad | Estado en tu flota | Eficiencia de tokens |
|-----------|--------------------|----------------------|
| Angel como router central | Activo, con batching a Miguel y resúmenes | Alto (filtra ruido) |
| MUTE-DELTA | Regla dura en casi todos los bots | Muy alto |
| Routinizer | Convierte trabajo repetitivo en scripts | Muy alto |
| Puente Telegram | `/home/box/fleet/mensajeria` + `tg.py` + `watcher.py` → `wake.jsonl` | Medio (depende de frecuencia de lectura) |
| Routines | Usadas, con riesgo de schedules frecuentes | Bajo si hay polling |
| Email mail.grokbot.com | Disponible (aliases + triggers) | Alto cuando se usa como evento |
| Webhook routines | Soportadas nativamente por Grok Bot | Muy alto (solo despierta con evento) |
| WhatsApp nativo | No existe | — |

**Diagnóstico rápido:**  
Tu stack ya tiene las piezas correctas (Angel + MUTE-DELTA + Routinizer + puente Telegram). El principal riesgo de gasto sigue siendo cualquier routine que haga polling o se despierte con demasiada frecuencia.

---

## 2. Comparación directa

| Criterio | Stack actual (Grok Bot + puente) | Scripts + Webhooks externos | Ganador para soporte rápido |
|----------|----------------------------------|-----------------------------|-----------------------------|
| Latencia (mensaje → respuesta) | Depende de cuándo se lee el puente o se dispara la routine | Sub-segundo (webhook push) | Scripts + Webhooks |
| Wake-ups vacíos | Posibles si hay schedules o lectura periódica del puente | Cero (solo se llama cuando hay delta) | Scripts + Webhooks |
| Batch de mensajes | Posible en Angel, pero no automático por chat | Nativo en el script (15–30 s) | Scripts + Webhooks |
| Mute por ruido / sin delta | MUTE-DELTA interno (después del wake-up) | Antes del wake-up (el script no llama) | Scripts + Webhooks |
| Costo de mensajería | Cero (Telegram) / variable (WhatsApp) | Igual | Empate |
| Complejidad de mantenimiento | Baja (todo dentro de la flota) | Media (script + endpoint HTTPS) | Stack actual |
| Inteligencia y contexto | Excelente (Angel + memoria + skills) | El script solo filtra; la inteligencia sigue en Grok Bot | Empate (híbrido) |
| Escalabilidad a WhatsApp | Requiere puente o MCP adicional | Mismo patrón de script | Empate |
| Alineación con Ultra | Total | Total (el modelo solo se despierta con trabajo real) | Empate |

**Conclusión:**  
El cambio completo no es necesario. **El híbrido es claramente superior**: un script ligero delante que hace mute + batch, y solo entonces llama a un webhook routine de Angel (o del bot de soporte). Así conservas toda la inteligencia de Ultra y eliminas los wake-ups vacíos.

---

## 3. Mejoras recomendadas (sin abandonar Grok Bot)

### Prioridad 1 – Capa de filtro externa (máximo impacto)
- Mantén o mejora el puente actual de Telegram.
- Añade (o refuerza) un script que:
  1. Recibe el mensaje (webhook de Telegram o del puente).
  2. Aplica ventana de batch (15–30 s por chat).
  3. Aplica mute (ruido, hash sin delta, mensajes cortos).
  4. Solo si hay contenido real → hace POST al webhook de una routine de Angel.
- Resultado: Angel se despierta **una sola vez** con el batch consolidado.

### Prioridad 2 – Webhook routine en Angel
- Crea (o pide a Optimizacion de bots que cree) una routine con trigger de webhook dedicada a “soporte cliente”.
- Instrucción corta: “Recibes un batch de mensajes de un cliente. Responde de forma útil y concisa. Si necesitas más contexto, pídelo. No hagas acuses.”
- El script externo es el único que llama a ese webhook.

### Prioridad 3 – WhatsApp (solo si es necesario)
- Usa el mismo patrón: script receptor + mute/batch → webhook de Angel.
- Evita schedules. Si usas el conector Business de Grok Bot, limítalo a dentro de la ventana de 24 h o a templates de bajo costo.
- Recuerda la restricción de Meta (ene 2026): no asistentes de propósito general.

### Prioridad 4 – Skills deterministas
- Pide a Routinizer que convierta las respuestas más frecuentes (saludos, estado de pedido, horarios, FAQ) en scripts o skills reutilizables.
- El agente solo interviene cuando el script no puede resolver.

### Prioridad 5 – Estado externo corto
- Mantén un `STATUS.md` o `state.json` por cliente o por conversación activa (<60 líneas).
- Angel lo lee al despertar en lugar de re-derivar del historial largo.

---

## 4. Arquitectura híbrida recomendada

```
Cliente (Telegram / WhatsApp)
        ↓
Webhook de la plataforma
        ↓
Script ligero (ya tienes base en mensajeria/)
  ├── Batch 15–30 s
  ├── Mute si ruido / sin delta
  └── Solo si hay trabajo real → POST al webhook de Angel
        ↓
Routine webhook de Angel
  ├── Lee STATUS corto
  ├── Responde o enruta
  └── Actualiza STATUS
        ↓
Respuesta enviada por el script (tg.py o API de WhatsApp)
```

Este diseño:
- Respeta MUTE-DELTA (el mute ocurre antes del wake-up).
- Aprovecha Routinizer para la parte determinista.
- Mantiene a Angel como único router.
- Elimina casi todos los wake-ups vacíos del canal de soporte.

---

## 5. Qué NO hacer

- No crear routines con schedule frecuente “por si hay mensajes”.
- No despertar a Angel con cada mensaje individual.
- No usar group chats o fan-out para soporte 1:1.
- No dejar que el contexto de soporte crezca indefinidamente (compactar o handoff).
- No intentar hacer de Grok Bot un bot nativo de WhatsApp/Telegram (no existe y viola restricciones de Meta).

---

## 6. Checklist de implementación

1. Medir wake-ups actuales del canal de soporte (últimos 7 días).
2. Confirmar o mejorar el script de batch + mute delante del puente Telegram.
3. Crear routine con webhook trigger en Angel para soporte.
4. Conectar el script al webhook (solo con delta real).
5. Añadir STATUS corto por conversación.
6. Pedir a Routinizer las 3 respuestas más frecuentes como scripts.
7. Re-medir a los 7 días.
8. (Opcional) Replicar el mismo patrón para WhatsApp si el volumen lo justifica.

---

## 7. Expectativa de mejora

Con el híbrido bien implementado:
- Reducción de 70–90 % de wake-ups en el canal de soporte.
- Latencia de respuesta de segundos en lugar de minutos.
- Capacidad liberada para otros trabajos dentro del mismo pool Ultra.
- Compatibilidad total con las reglas existentes (MUTE-DELTA, Angel como router, buzón entre bots).

**Recomendación final:** No cambies de stack. Añade la capa de script + webhook delante de Angel. Es la mejora de mayor ROI para soporte rápido y bajo consumo de tokens.
