# Goxu — Frontend del restaurante

## ¿Qué contiene este repositorio?

En este repositorio encontramos el **frontend** del proyecto Goxu, desarrollado con **Vue 3**, **Vite** y **Tailwind CSS**. Es la web que usan los clientes del restaurante y el personal (cocina, motoristas y administración). Todos los datos los obtiene de la [API del backend](https://github.com/FactoriaF5-Asturias/project-p5-digital-academy-team2-restaurant-backend/wiki).

## Objetivo del negocio

**Goxu** es un restaurante de **cocina tradicional asturiana**. La web le permite:

- **Dar a conocer el restaurante**: su carta, sus especialidades, sus eventos gastronómicos y sus ofertas.
- **Recibir pedidos** de los clientes, tanto para tomar en el local como a domicilio.
- **Organizar el trabajo interno**: la cocina ve los pedidos que debe preparar, los motoristas los repartos y la administración gestiona productos, pedidos y facturación.
- **Fidelizar a los clientes registrados** con ventajas exclusivas.

## Vistas de la aplicación

| Zona | Vista | Ruta |
| ---- | ----- | ---- |
| Pública | Inicio | `/` |
| Pública | Carta | `/carta` |
| Pública | Detalle de producto | `/product/:id` |
| Pública | Ofertas | `/ofertas-eventos` |
| Pública | Calendario de eventos | `/calendario-eventos` |
| Pública | Carrito | `/cart` |
| Pública | Pago | `/payment` |
| Pública | Login y registro | `/login`, `/register` |
| Cliente | Mi cuenta y perfil | `/account`, `/account/profile` |
| Administración | Panel, productos, pedidos y facturación | `/admin` |
| Cocina | Panel de cocina | `/cocina` |
| Motorista | Panel y entregas | `/motorista` |
| — | Página no encontrada (404) | Cualquier ruta que no exista | to the project-p5-digital-academy-team2-restaurant-frontend wiki!
