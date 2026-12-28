# My Time’s Up!

Juego de cartas estilo Time’s Up personalizable, multiidioma (ES, EN, FR, DE) y listo para publicar en GitHub Pages o Netlify Drop.

## Archivos incluidos
- `index.html`: aplicación completa con selector de idiomas (`ES`, `EN`, `FR`, `DE`), sección de instrucciones, diseño móvil adaptable, baraja 3D, botones con relieve, sorteo con moneda, 3 rondas, cronómetro de 30 s y Web Audio API.
- `manifest.webmanifest`: manifiesto PWA para instalar en iPhone y Android.
- `sw.js`: Service Worker para caché y uso sin conexión tras la primera carga en HTTPS.
- `icons/icon.svg`: icono vectorial de la app.

## Publicación
1. Descomprime el ZIP y sube los archivos dejando `index.html` en la raíz del repositorio de GitHub (o arrastra la carpeta/ZIP en Netlify Drop).
2. En GitHub, activa **Settings → Pages → Branch: main / (root)**.
3. Abre la URL HTTPS en iPhone o Android y usa **Añadir a pantalla de inicio**.
