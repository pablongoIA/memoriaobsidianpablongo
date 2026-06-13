# Estado del Sistema — Junio 2026

**Última actualización:** 13 junio 2026

## Conectividad

| Herramienta | Estado | Detalle |
|-------------|--------|---------|
| Internet (curl, DNS) | ✅ | Funciona desde servidor Hetzner |
| Browser (agent-browser) | ✅ | Instalado vía npm, symlink en Hermes |
| Búsqueda web | ✅ | Tavily MCP configurado (1,000 créditos/mes gratis) |
| YouTube transcripts | ⚠️ | Cookies guardadas, CDN da 429 por IP cloud |
| Google/DuckDuckGo | ❌ | Captcha desde IP cloud |

## Tavily Search API

- **URL MCP:** `https://mcp.tavily.com/mcp/?tavilyApiKey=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`
- **Tools:** tavily_search, tavily_extract, tavily_crawl, tavily_map, tavily_research
- **Límite:** 1,000 créditos/mes (plan gratis)
- **Config:** `/root/.hermes/profiles/pablongo/config.yaml` sección mcp_servers.tavily

## Sistema de Publicación

- **Skill:** `publicacion-pablongo-dev` (creative/)
- **Design system:** `/usr/local/lib/hermes-agent/design.md`
- **Cronjob:** Recordatorio L/M/V 10:00 AM CEST (job: f1f2ca61be27)
- **Obsidian vault:** `/root/memoriaobsidianpablongo/`
- **Flujo:** Idea → Refino → Aprueba → Bundle (prompts imagen + copy)
- **Tema en curso:** Claude Fable 5 y Mythos 5 prohibidos por gobierno de EE.UU.

## Proyectos activos

- **Sushi:** KDS + impresora pendiente
- **Klipo:** Automatizaciones + GPT publicidad + publicaciones periódicas
- **Camilo:** Programa gestión inmobiliaria (pendiente)
- **n8n:** MCP conectado, pendiente flujo LinkedIn
