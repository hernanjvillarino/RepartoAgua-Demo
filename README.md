# RepartoAgua-Demo

Demo interactiva de la plataforma de reparto para distribuidoras de agua y soda (Pilar, zona norte).
Todo está en un solo archivo: `index.html`. Se abre en el navegador y no necesita servidor.

- Arranca en **Hacer un pedido**: el cliente elige bidones de 20 o 12 L, packs y cajones de soda, la dirección, la franja, si es solo esta vez o un abono semanal y cómo paga. El pedido entra al panel central (Pedidos › Mañana), donde se programan los recorridos del día siguiente.
- Después, **Ver el reparto en vivo**: una vista a la vez entre panel central, app del cliente (con "Pedir más" y saldo de envases) y app del chofer. Arranca a ×30 y se puede acelerar.
- Pensada también para el celular: el reparto en vivo no traba el desplazamiento y los mapas no capturan el dedo (se usan los botones + y − o el pellizco).
- Panel central con módulos navegables: operación en vivo, pedidos, clientes, flota y recorridos, envases, reportes y ajustes.
- Mapa real (fondo de Esri World Street Map sobre datos de OpenStreetMap, Leaflet embebido). Las direcciones se ajustan a calles reales de Del Viso y Pilar
  y los recorridos siguen las calles con el servicio público de OSRM. Si ese servicio no responde, la demo sigue funcionando con trazos rectos.

Los nombres de clientes, pedidos y montos son ficticios.
