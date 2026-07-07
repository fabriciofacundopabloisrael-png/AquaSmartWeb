# AquaSmart — Sitio web

Landing page de AquaSmart: presenta el proyecto y ofrece la descarga
directa de la app Android (`.apk`).

Este repositorio es **solo el sitio web**. El código de la app Android
vive en otro repositorio: [AquaSmart-App](https://github.com/fabriciofacundopabloisrael-png/AquaSmart-App).

## Estructura

```
index.html
style.css
script.js
descargas/
 └─ AquaSmart.apk      <- la app, servida directo desde este repo
```

El botón "Descargar APK" de la página usa una ruta relativa
(`descargas/AquaSmart.apk`), así que **el archivo tiene que estar
exactamente en esa carpeta, con ese nombre exacto**, al mismo nivel que
`index.html`.

## Cómo publicarlo (GitHub Pages)

1. Sube este contenido a un repositorio nuevo (o a la raíz del que ya
   tengas para el sitio).
2. En GitHub: **Settings → Pages → Build and deployment → Source:
   Deploy from a branch**, elige la rama `main` y la carpeta `/ (root)`.
3. Guarda. GitHub te da la URL pública, algo como:
   ```
   https://fabriciofacundopabloisrael-png.github.io/NOMBRE-DEL-REPO/
   ```
4. Entra a esa URL (no a la vista de archivos de github.com) y prueba el
   botón "Descargar APK" — ahí sí debería funcionar.

## Actualizar el APK más adelante

Cuando compiles una versión nueva, solo reemplaza el archivo
`descargas/AquaSmart.apk` por el nuevo y haz commit. No hace falta tocar
`index.html`.

## Nota sobre el manual en PDF

El botón de "Manual PDF" está comentado en `index.html` porque ese
archivo (`descargas/Manual_AquaSmart.pdf`) todavía no existe. Cuando lo
tengas, súbelo a `descargas/` y descomenta ese bloque.
