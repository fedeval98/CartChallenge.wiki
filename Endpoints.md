# 📡 Endpoints de la API

La API expone endpoints para la gestión de carritos de compra,
manipulación de productos y procesamiento de órdenes.
Todos los endpoints protegidos requieren autenticación mediante Basic
Authentication.

------------------------------------------------------------------------

## 🔐 Autenticación

Cada request debe incluir credenciales válidas utilizando Basic Auth
(email + password de un cliente registrado).

## 👤 Usuarios de prueba

``` json
{ 
"usuario":"fede@mail.com", 
"contraseña":"1234"
},
{ 
"usuario": "ana@mail.com", 
"contraseña": "1234" 
},
{ 
"usuario": "admin@mail.com", 
"contraseña": "1234" 
}
```
------------------------------------------------------------------------

## 🛒 1. Crear carrito

POST /api/cart/createcart

Request: 
``` json
{ "clientId": 1 }
```
Respuesta: 201 Created

Errores posibles: - 400 Bad Request → clientId faltante
- 403 Forbidden → intento de crear carrito para otro usuario
- 404 Not Found → cliente no encontrado
- 409 Conflict → ya existe carrito activo

Reglas: - clientId obligatorio
- Un cliente solo puede crear su propio carrito
- Solo un carrito activo por usuario

------------------------------------------------------------------------

## ➕ 2. Agregar producto

POST /api/cart/addproduct

Request: 
``` json

{ 
"cartCode": "CART-AB12CD34", 
"productCode": "PROD-XY98ZT76",
"quantity": 2 
}

```

Respuesta: 200 OK

Errores: - 400 Bad Request → quantity inválida
- 403 Forbidden → carrito no pertenece al usuario
- 404 Not Found → carrito o producto inexistente
- 409 Conflict → carrito no activo o supera stock

Reglas: - quantity > 0
- solo dueño puede modificar carrito
- carrito ACTIVE
- acumula cantidad si existe
- no superar stock

------------------------------------------------------------------------

## ❌ 3. Eliminar producto

DELETE /api/cart/deleteproductfrom/{cartCode}/products/{productCode}

Respuesta: 200 OK

Errores: - 403 Forbidden
- 404 Not Found
- 409 Conflict

------------------------------------------------------------------------

## 📋 4. Listar productos

GET /api/cart/{cartCode}/products

Respuesta: 200 OK

------------------------------------------------------------------------

## ⚙️ 5. Procesar orden

POST /api/cart/processorder/{cartCode}

Respuesta: 202 Accepted

Estamos procesando su orden

------------------------------------------------------------------------

## 📦 6. Listar carritos

GET /api/cart/mycarts

Respuesta: 200 OK

------------------------------------------------------------------------

## 🔄 Flujo general

1.  Crear carrito
2.  Agregar productos
3.  Consultar carrito
4.  Procesar orden
5.  Listar carritos



---

## Diagrama
<img width="250" height="300" alt="Cliente Carrito Management-2026-04-12-185310" src="https://github.com/user-attachments/assets/e21af50d-9045-4cf7-a1f9-4064d7dde91f" />

