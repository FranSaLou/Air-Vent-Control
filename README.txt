AIR VENT TRACK v1.0.1 - by Fran SaLou
=====================================

CONTENIDO DEL PAQUETE:
- index.html          -> App completa (100% offline-first, HTML/CSS/JS puro)
- manifest.json       -> Manifiesto PWA (v1.0.1, iconos any/maskable)
- service-worker.js   -> Network-first en HTML/manifest + cache-first en assets
- icon-192.png        -> Icono Android / PWA 192x192
- icon-512.png        -> Icono Splash / Store 512x512
- favicon.png         -> Icono de pestaña 64x64

NOVEDADES v1.0.1:
- Selector de unidad de llenado / presurización entre minutos (min) y horas (h)
- Presiones base en memoria sin deriva al alternar bar <-> kg/cm²
- Validación de distancia restante vs largo total y aviso de caída de presión
- Botón 🔄 Actualizar para limpiar caché y recargar
- Exportar JSON y borrar escenarios offline

SUBIR A GITHUB PAGES:
1. Descomprimí el ZIP en la raíz de tu repositorio.
2. Settings -> Pages -> Branch: main, Folder: / (root).
3. Abrí la URL, instalá la PWA y cargala una vez con señal para offline.
