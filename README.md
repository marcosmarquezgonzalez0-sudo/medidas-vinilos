# Medidas vinilos

Herramienta web para medir portátiles y crear la plantilla de corte de sus vinilos (SVG y DXF).

1. Busca el modelo: pone el ancho y el fondo.
2. Sube una foto hecha desde arriba y marca las esquinas de la base.
3. Repasa teclado, bisagra y touchpad en milímetros.
4. Descarga el archivo para el plotter. Corta antes una prueba en papel.

## Archivos

- `index.html`: la herramienta completa, con la foto de ejemplo incluida.
- `src.html`: el mismo código sin la foto (`__PHOTO__` marca su sitio), más cómodo para editar.

## Dónde funciona

La detección con IA, la búsqueda en internet y los botones de descarga solo funcionan dentro de Claude.
Si abres `index.html` en un navegador, marca las zonas a mano y usa «Copiar SVG».

## Datos

La lista `DB` de `src.html` tiene 60 modelos. La letra final indica la fuente: `o` fabricante, `t` web de terceros, `c` CAD oficial.
Solo Framework Laptop 13 y 13 Pro llevan medidas de teclado y touchpad, leídas de https://github.com/FrameworkComputer/Framework-Laptop-13.
