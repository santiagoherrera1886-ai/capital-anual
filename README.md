# Capital Performance Atlas

Tablero de rendimiento de campañas de Constructora Capital (Bogotá y Medellín), en un solo archivo HTML.

## Archivos
- `index.html`: el tablero.
- `data.json`, `col.json`, `marca.json`: datos de campañas, geografía y marca.
- `proyectos.json`, `proj/`: logo y foto por iniciativa, tomados de constructoracapital.com.
- `logos/`: logos de plataformas.
- `proxy.ts`: acceso con usuario y contraseña (variables de entorno en Vercel).

## Diseño
- Identidad del brand book de Constructora Capital: azul Capital `#00839C`, azul profundo `#032B44`, azules `#0468AF` / `#0480C9`, grises `#666666` / `#898989` / `#D6D6D6`; tipografía Montserrat; logo oficial del manual.
- Los estilos de `index.html` están organizados por secciones numeradas (tokens, encabezado, panel lateral, filtros, portada, indicadores, tarjetas, tablas, vistas, editor y responsive). Para cambiar un componente, edita su sección; no agregues reglas de reemplazo al final.
- La retícula del tablero tiene 20 columnas: el editor sigue trabajando en doceavos y los traduce, de modo que 8 + 4 equivale a 65 % / 35 %.
- Responsive probado a 1920, 1672, 1440, 1024 y 390 px.

## Uso
Los datos se cargan con `fetch`, así que no abre con doble clic. Desde esta carpeta:

    python -m http.server 8000

y abre http://localhost:8000
