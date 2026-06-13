# Design System — pablongo dev

**Versión:** 1.0
**Ubicación original:** `/usr/local/lib/hermes-agent/design.md`
**Última actualización:** 13 junio 2026

## Paleta de colores

| Color | Hex | Uso |
|-------|-----|-----|
| 🟦 Azul Principal | `#1A3B5C` | Fondos pesados, textos gigantes |
| 🟦 Azul Eléctrico | `#2563EB` | Detalles tech |
| 🟧 Naranja Highlight | `#FF6B35` | Palabra clave del copy, subrayados, cajas superpuestas |
| 🟩 Verde Terminal | `#059669` / `#4ADE80` | Líneas de cuadrícula, viñetas, etiquetas |
| 🦴 Hueso/Crema | `#F4F1EA` | Fondo principal estilo editorial |
| ⬛ Negro Tinta | `#1C1C1C` | Textos secundarios |

## Tipografía

- **Display 1** (Serif): Playfair Display / Zilla Slab — UPPERCASE, hiper-gigante
- **Display 2** (Sans brutalista): Archivo Black / Oswald — pesado, frases cortas
- **Cuerpo:** Inter / Helvetica — tamaño pequeño, interlineado amplio
- **Acento Tech:** JetBrains Mono — firmas, fechas, snippets

## Efectos obligatorios

- Ruido fílmico 10-15% en toda imagen
- Halftone en recortes de fotos

## Variantes gráficas

### A: Collage Brutalista (tips, carruseles, opiniones, código)
- Fondo: #1A3B5C o #F4F1EA
- Cuadrículas visibles, texto asimétrico
- Caja naranja (#FF6B35) con texto en negativo
- Imágenes recortadas superpuestas
- Título máx 6-8 palabras, una en naranja

### B: Editorial Cinemático (storytelling, reflexiones, portadas)
- Foto 70% o fondo #F4F1EA
- Una palabra MASIVA en Serif
- Textos minúsculos en esquinas (JetBrains Mono o Inter italic)
- Filtro azul/verde oscuro + ruido fílmico

## Componentes UI

- **Etiqueta categoría:** Rectángulo #059669 con texto crema en JetBrains Mono. Ej: `[ DEV.TIP ]`
- **Firma:** `PABLONGO.DEV © 202X` en JetBrains Mono (esquina inferior o lateral 90°)

## Reglas de automatización

- Title máx 40 caracteres. Si excede, split en líneas sin reducir fuente
- Palabra highlight siempre en #FF6B35
- Si hay `[recorte]`, quitar fondo, cuadrante inferior derecho
- El texto puede romper márgenes (estilo brutalista) en Variante A
- Texto gigante anclado al Top en Variante B, textos pequeños al Bottom (padding 10%)
