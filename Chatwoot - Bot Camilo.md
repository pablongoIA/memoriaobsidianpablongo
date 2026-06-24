---
tags: [klipo, camilo, chatwoot, n8n, bot, servicio-cliente, pendiente]
aliases: [Bot Camilo, Chatwoot Camilo, Bot Atención Inmobiliaria]
created: 2026-06-17
---

# Chatwoot Camilo — Bot de Servicio al Cliente Inmobiliario

**Tags:** `#camilo` `#chatwoot` `#n8n` `#bot` `#servicio-cliente` `#tickets`

Bot multicanal para el servicio al cliente de Camilo (gestión inmobiliaria). Usa **Chatwoot** como plataforma de atención + **n8n** como backend de generación de tickets y respuestas automatizadas.

## 🏗 Arquitectura Propuesta

```
Cliente (WhatsApp/Web/Email)
  → Chatwoot (bandeja unificada)
    → n8n Webhook (recibe mensaje)
      → AI Agent (genera respuesta / clasifica / crea ticket)
        → Chatwoot API (responde + crea ticket)
```

## 📋 Requerimientos

### Funcionalidades
- **Bandeja unificada:** WhatsApp + Web + Email en un solo lugar (Chatwoot)
- **Generación de tickets:** Cada consulta → ticket automático en n8n
- **Respuestas automatizadas:** Para preguntas frecuentes (horarios, propiedades, etc.)
- **Escalamiento a humano:** Cuando el bot no puede resolver
- **Historial de conversaciones:** Por cliente/propiedad

### Stack
| Componente | Rol | Estado |
|------------|-----|--------|
| **Chatwoot** | Plataforma de atención multicanal | ❌ Por instalar/configurar |
| **n8n** | Backend + AI Agent | ✅ Ya instalado ([[n8n - Automatización Klipo]]) |
| **Telegram/WhatsApp API** | Canales de entrada | ❌ Por configurar |
| **DeepSeek API** | Modelo conversacional | ✅ Ya configurado ([[Fernanda Bot - Lead Capture Klipo]]) |

## 🔧 Plan de Implementación

### Fase 1: Setup Chatwoot
- [ ] Instalar Chatwoot (self-hosted o cloud)
- [ ] Configurar inbox de WhatsApp
- [ ] Configurar inbox de Web
- [ ] Conectar webhook de Chatwoot → n8n

### Fase 2: Workflow n8n "Camilo Agent"
- [ ] Telegram Trigger para captación
- [ ] Webhook de Chatwoot para atención
- [ ] AI Agent con system prompt específico para inmobiliaria
- [ ] Nodo de creación de tickets (Chatwoot API)
- [ ] Memoria por conversación
- [ ] Fallback y escalamiento a humano

### Fase 3: Token de Atención
- [ ] Crear token de API en n8n para Chatwoot
- [ ] Configurar autenticación entre servicios

## Conexiones
- [[Camilo - Representante Legal OTEC]] — Cliente inmobiliario
- [[n8n - Automatización Klipo]] — Infraestructura backend
- [[Fernanda Bot - Lead Capture Klipo]] — Referencia de implementación
- [[Romina - COO Klipo]] — Orquestadora de agentes

---

*Documentado el 17 de junio de 2026. Pendiente de implementar.*
