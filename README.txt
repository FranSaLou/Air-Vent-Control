AIR VENT TRACK v1.1.0 - by Fran SaLou
=====================================

CONTENIDO DEL PAQUETE:
- index.html          -> App completa (100% offline-first, HTML/CSS/JS puro)
- manifest.json       -> Manifiesto PWA (v1.1.0, iconos any/maskable)
- service-worker.js   -> Network-first en HTML/manifest + cache-first en assets
- icon-192.png        -> Icono Android / PWA 192x192 (usar tus PNG actuales)
- icon-512.png        -> Icono Splash / Store 512x512 (usar tus PNG actuales)
- favicon.png         -> Icono de pestaña 64x64 (usar tu PNG actual)

NOVEDADES v1.1.0:
- Nuevo input de contrapresión P2 (presión delante del scraper) en la misma unidad y referencia que P1.
- Nuevo KPI dedicado de Diferencial ΔP (P1 - P2) con alertas de estado (sin empuje, riesgo de stall, avance activo).
- El cálculo de orificio de venteo ahora descarga correctamente desde P2 hacia Patm (no desde P1).
- Gráfico Canvas dinámico actualizado con 4 curvas: Velocidad (m/s), P1, P2 y ΔP, simulando volúmenes delantero y trasero.
- Evolución P2 (ΔP2/t) en lugar de caída simple de P1.
- Versión sincronizada a v1.1.0 en HTML, manifest y service worker.
