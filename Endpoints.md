# Endpoints de la API

La API expone endpoints para crear y administrar carritos de compra, consultar sus productos y procesar pedidos.  
Todos los endpoints protegidos requieren autenticación mediante Basic Auth.

## Autenticación

Cada request debe enviarse con Basic Auth usando el email y password de un cliente registrado.

```
{
usuario:fede@mail.com
contraseña: 1234
}
{
usuario:ana@mail.com
contraseña: 1234
}
{
usuario:admin@mail.com
contraseña: 1234
}
```

---

## 1. Crear carrito
POST /api/cart/createCart

```Body:
{
  "clientId": 1
}
```

Respuesta:
201 Created

---

## 2. Agregar producto
POST /api/cart/addProduct

```Body:
{
  "cartCode": "CART-AB12CD34",
  "productCode": "PROD-XY98ZT76",
  "quantity": 2
}
```

Respuesta:
200 OK

---

## 3. Eliminar producto
DELETE /api/cart/deleteProductFrom/{cartCode}/products/{productCode}

Respuesta:
200 OK

---

## 4. Listar productos
GET /api/cart/{cartCode}/products

Respuesta:
200 OK

---

## 5. Procesar orden
POST /api/cart/processOrder/{cartCode}

Respuesta:
202 Accepted
```Body:
Estamos procesando su orden
```

---

## 6. Listar carritos
GET /api/cart/myCarts

Respuesta:
200 OK

---

## Flujo general

1. Crear carrito
2. Agregar productos
3. Consultar carrito
4. Procesar orden
5. Listar carritos

---

## Diagrama
<img width="250" height="300" alt="Cliente Carrito Management-2026-04-12-185310" src="https://github.com/user-attachments/assets/e21af50d-9045-4cf7-a1f9-4064d7dde91f" />

