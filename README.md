# Guía Agnóstica de Optimización de Tokens para Sistemas Multi-Agente

Principios universales para multiplicar el trabajo útil con el mismo presupuesto de tokens, aplicables a Grok Bot, OpenAI Assistants, LangGraph, CrewAI, AutoGen o cualquier stack de agentes persistentes.

## Contenido

- [GUIA.md](./GUIA.md) — Guía completa

## Objetivo

Reducir el gasto no productivo (re-lecturas de contexto, polling vacío, comunicación ruidosa) para liberar capacidad y hacer **3-5× más trabajo útil** con el mismo pool de tokens.

## Modelo de consumo

```
Uso ≈ Wake-ups × Tamaño de contexto × Pasos por turno × Fan-out
```

## Cómo usar

1. Mide tu consumo actual.
2. Aplica la checklist de la guía.
3. Re-mide a los 7 días.

Contribuciones y ajustes bienvenidos.
