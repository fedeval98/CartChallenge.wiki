## Modelo de datos

El sistema se compone de clientes, carritos, productos, categorías y órdenes.

- Un cliente puede tener múltiples carritos y múltiples órdenes, pero solo un carrito activo por vez.
- Un carrito contiene muchos ítems, y cada ítem referencia un producto.
- Cada producto pertenece a una categoría.
- Una orden contiene múltiples ítems de orden, y cada uno referencia un producto.
- La categoría define el porcentaje de descuento aplicado al producto al momento de procesar la compra.

<img width="720" height="930" alt="Order Management Ecosystem-2026-04-12-190227" src="https://github.com/user-attachments/assets/181366b0-b915-4050-8c82-5f872cd170d4" />
