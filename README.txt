AIR VENT TRACK v1.0.0 - by Fran SaLou
=====================================

CONTENIDO DEL PAQUETE:
- index.html          -> App completa (100% offline-first, HTML/CSS/JS puro)
- manifest.json       -> Manifiesto PWA (nombre, v1.0.0, tema, iconos)
- service-worker.js   -> Caché offline automático (cache-first)
- icon-192.png        -> Icono Android / PWA 192x192
- icon-512.png        -> Icono Splash / Store 512x512
- favicon.png         -> Icono de pestaña 64x64

CÓMO SUBIRLA A GITHUB PAGES E INSTALARLA COMO APP:
1. Subí todos los archivos de esta carpeta a la raíz de un repositorio en GitHub.
2. En Settings -> Pages, elegí Branch: "main" y Folder: "/ (root)" y guardá.
3. Abrí la URL que te genera GitHub Pages en Chrome (Android) o Safari (iOS).
4. Tocá "Instalar App" (o menú ⋮ -> "Agregar a pantalla principal").
5. Abrila una vez con señal para que el Service Worker guarde todo en caché.
   Desde ese momento funciona 100% offline en campo.
