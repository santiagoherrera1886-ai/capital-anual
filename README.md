# Capital Performance Atlas

Tablero de rendimiento de campañas de Constructora Capital (Bogotá y Medellín), en un solo archivo HTML.

## Archivos
- `index.html`: el tablero.
- `data.json`, `col.json`, `marca.json`: datos de campañas, geografía y marca.
- `proyectos.json`, `proj/`: logo y foto por iniciativa, tomados de constructoracapital.com.
- `logos/`: logos de plataformas.

## Uso
Los datos se cargan con `fetch`, así que no abre con doble clic. Desde esta carpeta:

    python -m http.server 8000

y abre http://localhost:8000
