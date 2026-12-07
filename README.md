# Agente Sigilo · Liz Games

El juego completo está en `public/index.html`.

- Cada cambio que se sube a esta rama (`main`) Cloudflare lo publica solo en
  https://agente-sigilo.lizgonzalez141.workers.dev/
- La app de Android (`com.lizgames.agentesigilo`, desde la versión 1.2) descarga
  el juego de esa dirección cada vez que se abre. Si no hay internet usa la última
  copia guardada. Por eso **las mejoras del juego no necesitan subir una versión nueva a Play Store**.
- Solo hace falta subir una versión nueva a Play Console si cambia algo de Android
  (anuncios, ícono, permisos).

Importante: la app espera que el juego tenga un `<canvas>` y use `AndroidBridge`;
si no, ignora la descarga y sigue usando la copia anterior.
