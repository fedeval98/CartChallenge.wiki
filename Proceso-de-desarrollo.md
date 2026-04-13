# 🧠 Proceso de Desarrollo del Proyecto

## 📌 Inicio del trabajo

El desarrollo del sistema siguió un enfoque estructurado y progresivo, comenzando por la planificación y avanzando hacia la implementación técnica.

---

## 1. Planificación inicial

Se creó un documento en [Notion](https://www.notion.so/33d35e6adeed80c09629f623208b0d99?v=33d35e6adeed80f39236000c8fb6b6d4) donde se definieron:

- Prioridades de desarrollo
- Orden de implementación de funcionalidades
- Separación de tareas por etapas

Esto permitió mantener una visión clara del avance del proyecto y organizar el trabajo de forma incremental.

---

## 2. Diseño de la base de datos

Se realizó un [**diagrama entidad-relación (ERD)**](https://github.com/fedeval98/CartChallenge/wiki/Modelo-de-datos) para modelar el sistema, contemplando:

- Entidades principales (Client, Cart, Product, CartItem)
- Relaciones entre entidades
- Restricciones de negocio (ej: un carrito activo por usuario)

Este diseño sirvió como base para toda la lógica posterior del sistema.

---

## 3. Inicialización del proyecto

Se utilizó **Spring Initializr** para generar la estructura base del proyecto, incluyendo:

- Dependencias necesarias (Spring Web, JPA, Security, etc.)
- Configuración inicial del proyecto
- Estructura estándar de paquetes

Esto permitió comenzar con una base sólida y alineada a buenas prácticas.

---

## 4. Modelado de entidades

Se implementaron las entidades del dominio en base al diagrama ER:

- Definición de relaciones (OneToMany, ManyToOne)
- Uso de anotaciones JPA
- Configuración de claves primarias y foráneas

Se priorizó un diseño limpio y extensible.

---

## 5. Diseño de DTOs

Se crearon DTOs para separar la lógica interna del modelo de datos expuesto:

- Requests (entrada de datos)
- Responses (salida hacia el cliente)

Se tuvo en cuenta una arquitectura escalable que permita:

- Evitar exposición directa de entidades
- Facilitar cambios futuros sin romper contratos

---

## 6. Implementación de servicios

Se desarrolló la capa de servicios (`Service`), encargada de:

- Aplicar reglas de negocio
- Validar operaciones
- Coordinar acceso a repositorios

Se siguió una estructura desacoplada mediante interfaces e implementaciones.

---

## 7. Persistencia de datos

Se implementaron repositorios utilizando Spring Data JPA:

- Consultas básicas (CRUD)
- Métodos personalizados (ej: búsqueda por código, validaciones de estado)

---

## 8. Desarrollo de endpoints

Se construyeron los controladores REST:

- Definición de endpoints
- Manejo de requests/responses
- Integración con la capa de servicios

---

## 9. Manejo de excepciones

Se implementó un sistema de excepciones personalizado:

- Excepciones específicas (BadRequest, NotFound, Forbidden, Conflict)
- Manejador global (`@ControllerAdvice`)
- Respuestas HTTP consistentes

---

## 10. Seguridad

Se incorporó autenticación mediante **Spring Security con Basic Auth**:

- Validación de usuarios
- Protección de endpoints
- Restricción de acceso por propietario de recursos

---

## 11. Procesamiento asíncrono

Se implementó un servicio asíncrono para el procesamiento de órdenes:

- Uso de `@Async`
- Simulación de procesamiento no bloqueante
- Mejora de experiencia del usuario (respuesta inmediata)

---

## 12. Testing

Se realizaron pruebas utilizando:

- **Postman** → pruebas funcionales
- **JMeter** → pruebas de carga
- **JUnit + Mockito** → pruebas unitarias

---

## 13. Observabilidad

Se integraron herramientas para monitoreo:

- **Prometheus** → recolección de métricas
- **Grafana** → dashboards de visualización

---

## 14. Control de versiones (GitHub)

Se utilizó GitHub para el control de versiones y seguimiento del progreso del proyecto:

- Se realizaron commits incrementales a medida que se completaban tareas definidas en Notion
- Cada avance funcional validado se registraba con un commit correspondiente

### Estrategia de ramas

- **dev** → rama de desarrollo activo
  - Contiene nuevas funcionalidades en proceso
  - Puede incluir cambios aún no testeados completamente

- **main** → rama estable
  - Contiene código validado y probado

### Flujo de trabajo

1. Desarrollo de funcionalidades en `dev`
2. Testing completo de los cambios implementados
3. Merge de `dev` hacia `main` una vez validados

✔️ Este enfoque permitió:
- Evitar roturas de código en la rama principal
- Mantener una versión estable del sistema
- Llevar trazabilidad del progreso del proyecto

## 🏁 Conclusión

El desarrollo siguió una metodología progresiva, partiendo desde el diseño conceptual hasta la implementación completa del sistema, asegurando:

- Escalabilidad
- Separación de responsabilidades
- Buenas prácticas de desarrollo
- Preparación para entornos productivos
