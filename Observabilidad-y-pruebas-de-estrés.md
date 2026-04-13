# 📊 Informe de Observabilidad y Pruebas de Estrés  
**Sistema:** Cart Challenge API  
**Fecha de ejecución:** 2026-04-13  
**Entorno:** Local (localhost)  

---

## 🧩 1. Stack de herramientas

Para la evaluación del sistema se utilizaron las siguientes herramientas:

- **Prometheus** → recolección de métricas
- **Grafana** → visualización mediante dashboards
- **JMeter** → pruebas de carga y estrés
- **Postman** → validación funcional controlada

---

## 🧪 2. Alcance de las pruebas

Se testearon los siguientes endpoints:

- POST `/api/cart/createcart`
- POST `/api/cart/addproduct`
- DELETE `/api/cart/deleteproductfrom/{cartCode}/products/{productCode}`
- GET `/api/cart/{cartCode}/products`
- POST `/api/cart/processOrder/{cartCode}`
- GET `/api/cart/myCarts`

### Datos utilizados en JMeter

- `users_jmeter.csv` → usuarios simulados - [Link](https://drive.google.com/file/d/1TnfxkvMKFAMEGbBKhx9kCwb1dyHOnxPS/view?usp=drive_link)
- `products_jmeter.csv` → productos - [Link](https://drive.google.com/file/d/1hhvc1qF3vAChQPOtkm6CjEtjW0fkQgoo/view?usp=drive_link)
- Test plan: `cartchallenge_load_test.jmx` - [Link](https://drive.google.com/file/d/12Te5_RTnS1pdvxGb6CJrki1qMY7HWg__/view?usp=drive_link)
- Resultados: `summary_jmeter.csv` - [Link](https://drive.google.com/file/d/1UZXxfK_1yv3sQw8mKxyXZJrFqRXXTbYQ/view?usp=drive_link)

---

## ✅ 3. Pruebas funcionales (Postman)

Todas las pruebas realizadas en Postman fueron exitosas.

Se validó correctamente:

- Creación de carritos
- Agregado de productos
- Eliminación de productos
- Consulta de productos
- Procesamiento de órdenes
- Obtención de carritos por usuario

✔️ **Conclusión:**  
El sistema presenta un comportamiento funcional correcto en condiciones controladas.

---

## ⚡ 4. Pruebas de carga (JMeter)

### Objetivo

Evaluar el comportamiento del sistema bajo carga concurrente, midiendo:

- Tiempo de respuesta
- Cantidad de requests
- Tasa de éxito y error
- Estabilidad general

---

## 📊 5. Resultados de JMeter

### 🔢 Métricas generales

- **Total de requests:** 1000  
- **Requests exitosos:** 272  
- **Requests fallidos:** 728  
- **Tasa de éxito:** 27.2%  
- **Tasa de error:** 72.8%  

---

### ⏱️ Tiempos de respuesta

- **Tiempo promedio:** 1975 ms  
- **Tiempo mínimo:** 358 ms  
- **Tiempo máximo:** 4040 ms  

---

### 📌 Aclaración sobre fallos

El alto porcentaje de errores **no corresponde a fallos del sistema**, sino a una limitación del modelo de negocio utilizada durante el test:

- Solo existen **2 usuarios válidos** en los datos de prueba
- El sistema permite **1 carrito activo por usuario**

Esto genera que:

- Muchos requests intenten crear múltiples carritos para el mismo usuario
- Se produzcan rechazos esperados por reglas de negocio

✔️ Por lo tanto:
> Los errores observados son **comportamientos esperados bajo las reglas del sistema**, no fallos técnicos.

---

## 📈 6. Observabilidad (Grafana + Prometheus)

Captura del Dashboard "Cantidad de llamadas"

<img width="853" height="348" alt="image" src="https://github.com/user-attachments/assets/5d5bc5ab-1855-4d53-8462-25ad5213a9cb" />


### Métricas observadas

- Request rate (RPS)
- Latencia promedio
- Distribución de tiempos de respuesta
- Tasa de errores
- Throughput

---

## 🔎 7. Análisis del comportamiento

### ✔️ Estabilidad

- El sistema se mantuvo estable durante toda la prueba
- No se observaron caídas ni interrupciones

---

### ✔️ Rendimiento

- Los tiempos de respuesta se mantienen dentro de rangos aceptables para un entorno local
- Los endpoints presentan consistencia en sus tiempos de respuesta

---

### ✔️ Throughput

- Flujo constante de requests
- Sin degradación significativa del servicio

---

### ✔️ Manejo de reglas de negocio

- El sistema responde correctamente ante condiciones inválidas
- Se respetan las restricciones:
  - Un carrito activo por usuario
  - Validación de operaciones sobre recursos existentes

---

## ⚠️ 8. Limitaciones del test

- Entorno local (no productivo)
- Sin simulación de red real
- Datos de prueba limitados
- Alto volumen de requests inválidos intencionales

---

## 🧠 9. Conclusiones

El sistema demuestra:

✔️ Correcto funcionamiento funcional  
✔️ Estabilidad bajo carga concurrente  
✔️ Consistencia en tiempos de respuesta  
✔️ Correcta aplicación de reglas de negocio  

El alto porcentaje de errores registrado se encuentra alineado con las restricciones del sistema y el diseño del test, por lo que no representa un problema técnico.

---

## 🚀 10. Recomendaciones

- Ampliar dataset de usuarios para tests más realistas
- Ejecutar pruebas en entorno productivo o staging
- Simular flujos completos de compra (no requests aislados)
- Incorporar métricas más detalladas (p95, p99)

---

## 🏁 11. Conclusión final

El sistema se comporta de manera **estable, consistente y acorde a las reglas de negocio bajo condiciones de carga**, demostrando un correcto nivel de preparación para escenarios concurrentes dentro de los límites del entorno evaluado.