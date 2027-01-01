# Medidas vinilos

Herramienta web para medir portátiles y crear la plantilla de corte de sus vinilos (SVG y DXF).

1. Escribe el modelo y elígelo: sale la plantilla de la base con su ancho y su fondo.
2. Si el modelo viene de un plano oficial, ya está todo comprobado. Si no, mide con calibre el contorno y cada hueco, y corrige los números.
3. Marca cada medida como comprobada en «Corte». Hasta que estén todas no se puede descargar. Si cambias un número, hay que volver a comprobarlo.
4. Descarga el archivo para el plotter. Corta antes una prueba en papel.

## Archivos

- `index.html`: la herramienta completa.
- `src.html`: copia idéntica de `index.html`.

En pantalla, el rojo marca lo que no lleva vinilo y el turquesa (o el color elegido) lo que sí.

## Dónde funciona

La búsqueda de modelos de la lista, la plantilla y las descargas funcionan en cualquier navegador.
La detección con IA y la búsqueda en internet solo funcionan dentro de Claude.

El DXF es formato R2000 y lleva indicados los milímetros. Comprueba aun así el tamaño al importarlo.

## Datos

La lista `DB` de `src.html` tiene 61 modelos. La letra final indica la fuente: `o` fabricante, `t` web de terceros, `c` CAD oficial.
Con medidas exactas: Framework Laptop 12, 13, 13 Pro y 16. Su ancho y su fondo son los de la cara plana donde se pega el vinilo, no los del chasis. El 16 es modular y va en cuatro plantillas, una por módulo.

Medidas leídas de los CAD de Framework Computer Inc (los del 12 y el 16, con licencia [CC BY 4.0](http://creativecommons.org/licenses/by/4.0/)):
[Laptop 12](https://github.com/FrameworkComputer/Framework-Laptop-12), [Laptop 13](https://github.com/FrameworkComputer/Framework-Laptop-13) y [Laptop 16](https://github.com/FrameworkComputer/Framework-Laptop-16).

Antes de descargar hay que contestar si el portátil tiene lector de huella, altavoces, botón de encendido, muesca u otra pieza. Sin contestar todo y comprobar las medidas, no se puede cortar.

Cada hueco se mide por los dos lados (izquierda/derecha y atrás/delante). Si la suma no cuadra con el ancho o el fondo con 0,5 mm de margen, no se puede cortar. Los huecos pueden ser rectángulos, círculos o formas libres con curvas, y el contorno admite un radio por esquina y lados curvos.
