AIR VENT TRACK v1.0.6 - by Fran SaLou
=====================================

CONTENIDO DEL PAQUETE:
- index.html          -> App completa (100% offline-first, HTML/CSS/JS puro)
- manifest.json       -> Manifiesto PWA (v1.0.6, iconos any/maskable)
- service-worker.js   -> Network-first en HTML/manifest + cache-first en assets
- icon-192.png        -> Icono Android / PWA 192x192
- icon-512.png        -> Icono Splash / Store 512x512
- favicon.png         -> Icono de pestaña 64x64

DEPURACIÓN v1.0.6:
- Listener directo 'change' en cada <select> de válvula dentro de renderValves() (además de delegación).
- Normalización segura de clave de diámetro en calc() contra VALVE_SIZES_MM.
- Versión sincronizada a v1.0.6 en HTML, manifest y service worker.
