AIR VENT TRACK v1.0.2 - by Fran SaLou
=====================================

CONTENIDO DEL PAQUETE:
- index.html          -> App completa (100% offline-first, HTML/CSS/JS puro)
- manifest.json       -> Manifiesto PWA (v1.0.2, iconos any/maskable)
- service-worker.js   -> Network-first en HTML/manifest + cache-first en assets
- icon-192.png        -> Icono Android / PWA 192x192
- icon-512.png        -> Icono Splash / Store 512x512
- favicon.png         -> Icono de pestaña 64x64

CORRECCIONES v1.0.2:
- Corregido el SyntaxError por salto de línea sin escapar en lastSummary.join("\n") que congelaba el script.
- Botón 🔄 Actualizar más seguro (desregistra SW, limpia cachés y recarga sin bucles).
