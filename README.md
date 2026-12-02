# Cafetería Ayurá: app de pedidos

Demo de una app web, pensada primero para celular, donde la cafetería publica su menú del día y los clientes hacen su pedido.

## Qué hace

- **Cliente:** ve el menú de hoy (o los días programados), escoge una opción de cada grupo (sopa, proteína, acompañante y bebida), agrega adicionales y envía el pedido con su nombre y si es para llevar o para comer aquí. Recibe un número de pedido y ve su estado.
- **Admin** (`#admin` al final de la URL, o el enlace "Acceso administrador"):
  - **Pedidos:** lista por día, marca cada pedido como listo o entregado.
  - **Menú:** crea o edita el menú de cualquier fecha (nombre, precio, grupos de opciones, adicionales) y lo publica para hoy o lo programa para otro día.

Credenciales de la demo: usuario `admin`, contraseña `ayura123`.

## Cómo funciona

Es un único archivo `index.html` sin dependencias ni compilación.

- Publicada como artifact de Claude, guarda menús y pedidos en línea y se comparten entre usuarios.
- Abierta fuera de Claude (por ejemplo en GitHub Pages o con doble clic), funciona en **modo demo**: los datos se guardan en el navegador de cada dispositivo (`localStorage`), con menús de ejemplo para hoy y mañana.

## Limitaciones

- El login del admin está en el código de la página: solo sirve para mostrar la app.
- Para uso real con clientes hace falta un backend (por ejemplo Supabase o Firebase) con autenticación de verdad y una base de datos compartida.
