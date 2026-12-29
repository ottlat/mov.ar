# Movistar Argentina EPG

Fuente exclusiva: Movistar TV Argentina (API de contenido de Telefónica, región `ar`, catálogo `29`, locale `es-AR`).

## Archivos publicados

- `epg.xml`
- `epg.xml.gz`
- `validation.json`

## Actualización

GitHub Actions ejecuta la extracción automáticamente cada 3 horas y publica los archivos en la rama `gh-pages`.

## Identificadores

Los canales se identifican con el prefijo `movistar.ar.` y un identificador normalizado derivado del nombre del canal.

Este repositorio es independiente. No modifica `mov.pe`, `mov.co`, `mov.cl` ni otros proyectos.
