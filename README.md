# RepartoAgua-Demo

Demo interactiva de la plataforma de reparto para distribuidoras de agua y soda (Pilar, zona norte).
Todo está en un solo archivo: `index.html`. Se abre en el navegador y no necesita servidor.

- Una vista a la vez: panel central, app del cliente (con "Pedir más" y saldo de envases) y app del chofer.
- Panel central con módulos navegables: operación en vivo, pedidos, clientes, flota y recorridos, envases, reportes y ajustes.
- Mapa real (fondo de Esri World Street Map sobre datos de OpenStreetMap, Leaflet embebido). Las direcciones se ajustan a calles reales de Del Viso y Pilar
  y los recorridos siguen las calles con el servicio público de OSRM. Si ese servicio no responde, la demo sigue funcionando con trazos rectos.

Los nombres de clientes, pedidos y montos son ficticios.
