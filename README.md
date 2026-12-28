# My Time’s Up!

Juego de cartas estilo **Time’s Up** personalizable, autocontenido y listo para publicar en **GitHub Pages** o **Netlify Drop** [cite: 1].

## Archivos incluidos
- `index.html`: aplicación completa con diseño de baraja 3D, botones con relieve, sorteo con moneda, 3 rondas, cronómetro de 30 s y Web Audio API.
- `manifest.webmanifest`: manifiesto PWA para instalar en iPhone y Android.
- `sw.js`: Service Worker para caché y uso sin conexión tras la primera carga en HTTPS.
- `icons/icon.svg`: icono vectorial de la app.

## Cómo subir a GitHub Pages
1. Crea un repositorio nuevo en GitHub (por ejemplo `my-times-up`).
2. Sube todos los archivos de este ZIP dejando `index.html` en la raíz del repositorio.
3. Ve a **Settings → Pages → Build and deployment**.
4. Selecciona **Deploy from a branch**, elige `main` y carpeta `/ (root)`, y guarda.
5. Abre la URL HTTPS generada en Safari (iPhone) o Chrome (Android) y pulsa **Añadir a pantalla de inicio**.
