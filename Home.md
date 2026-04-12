# Cart Challenge API

Documentación del proyecto **Cart Challenge API**, una API REST desarrollada con Spring Boot para la gestión de carritos de compra y procesamiento de pedidos de forma asíncrona.

---

## 📌 Descripción

El sistema permite a usuarios autenticados:

- Crear y administrar carritos de compra
- Agregar y eliminar productos
- Consultar el contenido de un carrito
- Procesar pedidos de forma asíncrona

---

## 🏗️ Estructura del proyecto

El proyecto está organizado en paquetes según su responsabilidad:

- `controllers` → expone los endpoints REST
- `services` → contiene la lógica de negocio
- `repositories` → acceso a base de datos
- `models` → entidades del dominio
- `dtos` → objetos de entrada y salida
- `mappers` → conversión entre entidades y DTOs
- `exceptions` → manejo centralizado de errores
- `configs.security` → configuración de seguridad y autenticación
- `utils` → utilidades auxiliares

---

## 🔐 Seguridad

La API utiliza **Basic Authentication** para proteger todos los [endpoints](https://github.com/fedeval98/CartChallenge/wiki/Endpoints).

---

## 🗂️ Modelo de datos

El sistema se compone de clientes, carritos, productos, categorías y órdenes. [Ver modelo de datos](https://github.com/fedeval98/CartChallenge/wiki/Modelo-de-datos)

