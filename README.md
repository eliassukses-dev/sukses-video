# SUKSES Institutional Video — Remotion Project

Video institucional 16:9 (1920×1080) para Instagram y uso corporativo.

## Escenas

| # | Escena | Duración | Descripción |
|---|--------|----------|-------------|
| 1 | **Intro / Logo** | ~4.5 s | Logo animado con partículas y scan line |
| 2 | **Tagline** | ~6 s | "Tu aliado en Tecnología & Seguridad" con hexágonos |
| 3 | **Productos** | ~7 s | Cards de Conectividad, Seguridad e Iluminación |
| 4 | **Estadísticas** | ~7 s | Contadores animados + barras de progreso |
| 5 | **Pilares** | ~6 s | 4 valores: Calidad, Envíos, Atención, Precio |
| 6 | **Outro / CTA** | ~4.5 s | Logo + URL + datos de contacto |

**Total: ~31 segundos · 30 fps · 930 frames**

## Setup

```bash
npm install
npm start        # Abre Remotion Studio (preview interactivo)
npm run render   # Renderiza el MP4 final en ./out/
npm run still    # Genera preview de frame 30
```

## Paleta de colores

| Color | Hex | Uso |
|-------|-----|-----|
| Dark Navy | `#070e1a` | Fondo principal |
| Deep Blue | `#0d3b8e` | Elementos UI |
| Blue | `#1a56cc` | Gradientes |
| Sky Blue | `#00a8ff` | Acento primario |
| Cyan | `#00d4ff` | Highlights y glow |
| White | `#ffffff` | Texto principal |

## Transiciones

- Intro → Tagline: **Fade** (20 frames)
- Tagline → Productos: **Slide from left** (spring)
- Productos → Stats: **Wipe top-left** (25 frames)
- Stats → Valores: **Slide from right** (spring)
- Valores → Outro: **Fade** (25 frames)

## Requisitos

- Node.js 18+
- Chrome/Chromium instalado (para renderizado)
- `npm install` en la carpeta del proyecto
