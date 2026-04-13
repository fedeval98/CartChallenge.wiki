# Endpoints de la API

La API expone endpoints para crear y administrar carritos de compra, consultar sus productos y procesar pedidos.  
Todos los endpoints protegidos requieren autenticación mediante Basic Auth.

## Autenticación

Cada request debe enviarse con Basic Auth usando el email y password de un cliente registrado.

```json
{
  "usuario": "fede@mail.com",
  "contraseña": "1234"
}
{
  "usuario": "ana@mail.com",
  "contraseña": "1234"
}
{
  "usuario": "admin@mail.com",
  "contraseña": "1234"
}
```

---

## 1. Crear carrito
POST /api/cart/createcart

```json
{
  "clientId": 1
}
```

Respuesta:
201 Created

Errores esperados:
- 400 Bad Request → clientId faltante
- 403 Forbidden → intento de crear carrito para otro usuario
- 404 Not Found → cliente no encontrado
- 409 Conflict → ya existe carrito activo

Reglas de negocio:
- clientId obligatorio
- un cliente solo puede crear su propio carrito
- solo un carrito activo por usuario

---

## 2. Agregar producto
POST /api/cart/addproduct

```json
{
  "cartCode": "CART-AB12CD34",
  "productCode": "PROD-XY98ZT76",
  "quantity": 2
}
```

Respuesta:
200 OK

Errores esperados:
- 400 Bad Request → quantity inválida
- 403 Forbidden → carrito no pertenece al usuario
- 404 Not Found → carrito o producto no existe
- 409 Conflict → carrito no activo o supera stock

Reglas de negocio:
- quantity > 0
- solo dueño puede modificar carrito
- carrito debe estar ACTIVE
- acumula cantidad si el producto ya existe
- no superar stock disponible

---

## 3. Eliminar producto
DELETE /api/cart/deleteproductfrom/{cartCode}/products/{productCode}

Respuesta:
200 OK

Errores esperados:
- 403 Forbidden → carrito no pertenece al usuario
- 404 Not Found → carrito, producto o relación inexistente
- 409 Conflict → carrito no activo

Reglas de negocio:
- solo dueño puede eliminar
- carrito debe estar ACTIVE
- producto debe estar en el carrito

---

## 4. Listar productos
GET /api/cart/{cartCode}/products

Respuesta:
200 OK

Errores esperados:
- 403 Forbidden → carrito no pertenece al usuario
- 404 Not Found → carrito no existe

Reglas de negocio:
- solo dueño puede consultar
- devuelve detalle completo del carrito

---

## 5. Procesar orden
POST /api/cart/processorder/{cartCode}

Respuesta:
202 Accepted

Body:
Estamos procesando su orden

Errores esperados:
- 400 Bad Request → carrito vacío
- 403 Forbidden → carrito no pertenece al usuario
- 404 Not Found → carrito no existe

Reglas de negocio:
- solo dueño puede procesar
- carrito no puede estar vacío
- procesamiento asíncrono

---

## 6. Listar carritos
GET /api/cart/mycarts

Respuesta:
200 OK

Errores esperados:
- 404 Not Found → cliente no existe

Reglas de negocio:
- devuelve carritos del usuario autenticado
- no permite acceder a otros usuarios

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

