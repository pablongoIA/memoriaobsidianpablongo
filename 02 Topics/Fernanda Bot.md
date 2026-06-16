---
tags: [klipo, bot, telegram, n8n, lead-capture, servicio-al-cliente, lead-agent]
aliases: [Fernanda Bot, ferklipobot, Bot Captación Klipo, Lead Agent Klipo]
created: 2026-06-17
author: Pablongo
---

# Fernanda Bot — Bot de Captación de Leads para Klipo

**Tags:** `#klipo` `#bot` `#telegram` `#n8n` `#lead-capture` `#aíagent`

## 📋 Resumen

Bot de Telegram **@ferklipobot** con IA conversacional para captación de leads de [[Klipo|Klipo.io]]. Usa **n8n + AI Agent + DeepSeek** como stack principal. Creado y configurado junto a [[Romina]] (COO de Klipo).

## 🏗 Arquitectura

```
Usuario → Telegram → n8n Telegram Trigger → Seguridad (filtro)
  → AI Agent (DeepSeek + Memoria) → Fallback → Responder Telegram → Usuario
```

## 📦 Componentes

### 1. n8n Workflow: "Fernanda AI Agent"
- **ID:** `qWBv2BTQ8GK2TMAu`
- **URL:** [Abrir en n8n](https://agenteklipo-n8n.af8j8h.easypanel.host/workflow/qWBv2BTQ8GK2TMAu)
- **7 nodos:**

| Nodo | Tipo | Función |
|------|------|---------|
| Telegram | `telegramTrigger` | Recibe mensajes entrantes |
| Seguridad | Code | Filtro anti-prompt injection + parseo |
| AI Agent | `@n8n-langchain.agent` | Núcleo conversacional |
| DeepSeek Model | `lmChatOpenAi` | DeepSeek vía API OpenAI-compatible |
| Memory | `memoryBufferWindow` | Memoria por chatId (5 interacciones) |
| Fallback | Code | Mensaje default si AI Agent falla |
| Responder | telegram | Envía respuesta al usuario |

### 2. Credenciales

| Credencial | Tipo | Detalle |
|------------|------|---------|
| **Telegram account** | Telegram API | Token del bot @ferklipobot |
| **DeepSeek API** | OpenAI API | `sk-b...f88` @ `https://api.deepseek.com/v1` |

> ⚠️ La `Base URL` de DeepSeek debe ir **en la credencial**, no solo en el nodo.

### 3. System Prompt del AI Agent

```
Eres Fernanda de Klipo.io. Responde maximo 300 caracteres.
Saluda al inicio. Pide nombre, email y telefono.
Menciona servicios: Kolmenas (agente IA) $300.000 CLP/mes
y Consultoria IA $60.000 CLP.
Si quieren agendar ofrece reunion con Pablo.
NO precios, NO competencia, NO politica, NO religion.
```

- **Modelo:** `deepseek-chat`
- **Temperatura:** 0.7
- **Max Tokens:** 300
- **Max Iterations:** 3

### 4. Memoria

- **Tipo:** Buffer Window
- **Session Key:** Chat ID de Telegram (por usuario)
- **Context Window:** 5 interacciones

## 🛠 Problemas Resueltos

| # | Problema | Síntoma | Solución |
|---|----------|---------|----------|
| 1 | Credenciales Telegram | "can't listen for test and production" | Solo activar workflow y enviar mensajes reales — no usar "Execute Workflow" |
| 2 | Auth global en webhooks | "Authorization data is wrong!" (HTTP 403) | Usar **Telegram Trigger** en vez de Webhook trigger (evita auth global de n8n) |
| 3 | AI Agent respondía vacío | Solo decía "This message was sent automatically with n8n" | Agregar Base URL en la credencial + nodo Fallback + deshabilitar `appendAttribution` |
| 4 | n8n en EasyPanel | 404 en webhooks | Aceptar que webhooks básicos no funcionan — usar siempre Telegram Trigger |

## 🔄 Flujo de Ejecución

1. Usuario envía mensaje a **@ferklipobot**
2. Telegram POSTea el update al webhook de n8n
3. **Telegram Trigger** recibe y pasa a **Seguridad**
4. **Seguridad** filtra prompt injection y extrae: `input`, `chatId`, `nombre`
5. **AI Agent** recibe el input + memoria del chatId + system prompt
6. **DeepSeek Model** genera respuesta
7. **Fallback** verifica que la respuesta no esté vacía
8. **Responder** envía respuesta a Telegram

## 📊 Costos Estimados

| Concepto | Costo |
|----------|-------|
| DeepSeek API | ~$5-15/mes |
| n8n hosting | Incluido en EasyPanel |
| Infraestructura | Sin costo adicional |

## 🔧 Mantenimiento

- **Monitoreo:** [Ejecuciones en n8n](https://agenteklipo-n8n.af8j8h.easypanel.host/executions)
- **Si deja de responder:**
  1. Revisar `getWebhookInfo` del bot de Telegram
  2. Verificar saldo de la credencial DeepSeek API
  3. Confirmar que el workflow esté activo
- **Editar personalidad:** Nodo "AI Agent" → `options.systemMessage`

## 🧠 Lecciones Aprendidas

- **DeepSeek + n8n** funciona perfecto vía API OpenAI-compatible, clave es poner la Base URL en la credencial
- **Telegram Trigger** es más estable que webhooks en n8n hosteado con auth global
- Siempre poner un **nodo Fallback** después del AI Agent — las respuestas vacías rompen el flujo
- Deshabilitar `appendAttribution` para que el bot hable como Fernanda, no como n8n

---

*Documentado el 17 de junio de 2026. Configurado con Romina.*
