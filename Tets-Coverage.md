# 🧪 Cobertura de Tests

## 📌 Descripción General

Este proyecto incluye tests unitarios enfocados principalmente en validar la lógica de negocio, la transformación de datos y la configuración de seguridad.

La cobertura fue medida utilizando herramientas como IntelliJ Coverage / JaCoCo, con el objetivo de no solo alcanzar un buen porcentaje, sino asegurar que las partes críticas del sistema estén correctamente testeadas.

[Link a la web de cobertura](https://fedeval98.github.io/CartChallengeReportTest/)

---

## 📊 Resultados de Cobertura

- **Cobertura de líneas:** ~89%
- **Cobertura de ramas (branch):** ~82%

### 📦 Cobertura por capa

| Capa           | Cobertura | Observaciones |
|---------------|----------|--------------|
| Servicios      | ~95%     | Lógica de negocio completamente testeada |
| Controladores  | Baja     | No priorizada en tests unitarios |
| Mappers        | ~96%     | Transformación de datos correctamente validada |
| Seguridad      | 100%     | Configuración y autenticación testeadas |
| Modelos        | 100%     | Estructuras de datos simples |
| Excepciones    | 100%     | Totalmente cubiertas |
| Utils          | 100%     | Totalmente cubiertas |

---

## 🧠 Estrategia de Testing

La estrategia de testing se centró en:

- Validar las reglas de negocio en la capa de servicios
- Verificar la correcta transformación de datos mediante mappers
- Validar la configuración de seguridad y autenticación
- Cubrir casos normales y casos borde (edge cases)
- Verificar el manejo de errores:
  - Falta de stock
  - Accesos no autorizados
  - Carritos vacíos

Los controladores no fueron testeados en profundidad ya que:
- Funcionan principalmente como capa de transporte
- En entornos reales suelen cubrirse mediante tests de integración

---

## ⚙️ Decisiones de Diseño

- Se priorizó la **calidad de los tests sobre el porcentaje de cobertura**
- Se enfocó la cobertura en:
  - Lógica de negocio (services)
  - Transformación de datos (mappers)
  - Seguridad (configuración y autenticación)
- Se decidió no sobre-testear capas simples como DTOs o controladores

---

## 🔍 Escenarios Cubiertos

Entre los casos testeados se incluyen:

- Creación de carritos con usuarios válidos e inválidos
- Agregado y eliminación de productos
- Procesamiento de órdenes con:
  - Stock suficiente
  - Stock insuficiente
- Validaciones de autorización y acceso
- Manejo de errores y estados inválidos
- Transformación de entidades a DTOs mediante mappers
- Configuración de autenticación y seguridad

---

## 📸 Captura de Cobertura

<img width="1909" height="512" alt="image" src="https://github.com/user-attachments/assets/82e71d26-e91f-4ea8-824b-dfe45be3c2a7" />
---

## 🏁 Conclusión

La cobertura de tests fue implementada con foco en la confiabilidad del sistema, priorizando la validación de la lógica crítica, la seguridad y la correcta transformación de datos.

Más allá del porcentaje alcanzado, el objetivo principal fue asegurar que el comportamiento del sistema sea correcto en distintos escenarios reales.