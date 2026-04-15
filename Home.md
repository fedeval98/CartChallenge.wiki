# 🛒 Cart Challenge API

Documentación del proyecto **Cart Challenge API**, una API REST desarrollada con Spring Boot para la gestión de carritos de compra y procesamiento de pedidos de forma asíncrona.

---

## 📌 Descripción

Cart Challenge API es una solución backend que simula el flujo completo de un sistema de compras, permitiendo a usuarios autenticados interactuar con carritos y generar órdenes.

El sistema permite:

- Crear y administrar carritos de compra
- Agregar y eliminar productos
- Consultar el contenido de un carrito en tiempo real
- Procesar pedidos de forma asíncrona, desacoplando la operación del usuario

El enfoque principal del proyecto está en aplicar buenas prácticas de desarrollo backend, incluyendo separación de responsabilidades, diseño limpio y manejo eficiente de procesos.

---

## 🧭 Navegación de la documentación

La documentación está organizada en secciones que cubren tanto el uso de la API como sus decisiones técnicas internas:

- 📡 **[Endpoints](https://github.com/fedeval98/CartChallenge/wiki/Endpoints)**  
  Describe todos los endpoints disponibles, incluyendo métodos HTTP, parámetros, ejemplos de request/response y comportamiento esperado.

- 🗂️ **[Modelo de datos](https://github.com/fedeval98/CartChallenge/wiki/Modelo-de-datos)**  
  Explica las entidades principales del sistema (clientes, carritos, productos, órdenes) y cómo se relacionan entre sí dentro de la base de datos.

- 📊 **[Observabilidad y pruebas de estrés](https://github.com/fedeval98/CartChallenge/wiki/Observabilidad-y-pruebas-de-estr%C3%A9s)**  
  Detalla cómo se monitorea el sistema, qué métricas se analizan y qué estrategias se utilizaron para validar su comportamiento bajo carga.

- 🔄 **[Proceso de desarrollo](https://github.com/fedeval98/CartChallenge/wiki/Proceso-de-desarrollo)**  
  Describe las decisiones técnicas tomadas, la organización del trabajo y las prácticas aplicadas durante el desarrollo del proyecto.

- 🧪 **[Tests Coverage](https://github.com/fedeval98/CartChallenge/wiki/Tets-Coverage)**  
  Explica la estrategia de testing implementada, incluyendo tests unitarios y análisis de cobertura usando la herramientas de test coverage que incluye IntelliJ.

---

## 🏗️ Estructura del proyecto

El proyecto está organizado en capas bien definidas, lo que permite mantener un código desacoplado, mantenible y fácil de escalar:

- `controllers` → expone la API y gestiona la comunicación HTTP
- `services` → contiene la lógica de negocio del sistema
- `repositories` → maneja el acceso a datos mediante JPA
- `models` → representa las entidades persistentes
- `dtos` → define los contratos de entrada y salida de la API
- `mappers` → transforma entidades en DTOs y viceversa
- `exceptions` → centraliza el manejo de errores
- `configs.security` → configura autenticación y seguridad
- `utils` → funciones auxiliares reutilizables

Esta separación permite aplicar principios como **Single Responsibility** y facilita el testing y mantenimiento del sistema.

---

## 🔐 Seguridad

La API está protegida mediante **Basic Authentication**, asegurando que solo usuarios autenticados puedan acceder a los recursos.

La configuración de seguridad se encuentra desacoplada en la capa de configuración, permitiendo escalar fácilmente hacia mecanismos más robustos como JWT o OAuth en el futuro.

---

## 🚀 ¿Por dónde empezar?

Si es tu primera vez en el proyecto, se recomienda seguir este recorrido:

1. 🗂️ Modelo de datos → entender la base del sistema  
2. 📡 Endpoints → ver cómo interactuar con la API  
3. 🔄 Proceso de desarrollo → comprender decisiones técnicas  
4. 📊 Observabilidad → analizar rendimiento y comportamiento  
5. 🧪 Testing → validar calidad del código  