# 🧪 Pruebas — VitalMind AI

## 📋 Descripción

El módulo de Pruebas forma parte de la plataforma VitalMind AI, una aplicación inteligente de salud integral orientada al monitoreo preventivo y personalizado del bienestar de los usuarios mediante tecnologías modernas e Inteligencia Artificial.

Este módulo tiene como finalidad validar el correcto funcionamiento de los diferentes componentes de la plataforma, garantizando la calidad, estabilidad y confiabilidad de las funcionalidades implementadas. A través de pruebas funcionales, de integración y de validación de requisitos, se asegura que cada módulo cumpla con los estándares definidos antes de su despliegue en producción.

Las pruebas permiten identificar errores, verificar comportamientos esperados y garantizar una experiencia segura y eficiente para los usuarios de VitalMind AI.

---

## 🎯 Objetivo del módulo

Diseñar y ejecutar un conjunto de pruebas que permitan verificar el correcto funcionamiento de los módulos de VitalMind AI, asegurando que las funcionalidades relacionadas con la gestión de usuarios, monitoreo de salud, notificaciones, citas médicas y recomendaciones de inteligencia artificial operen de manera eficiente, segura y conforme a los requisitos establecidos.

---

## 📐 Alcance

El módulo contempla las siguientes actividades:

* Pruebas funcionales de cada módulo.
* Validación de reglas de negocio.
* Verificación de integraciones entre servicios.
* Pruebas de interfaz de usuario.
* Registro y seguimiento de incidencias.
* Validación de resultados esperados.
* Elaboración de reportes de pruebas.

---

## ⚙️ Casos de prueba principales

### 👤 Gestión de usuarios

Validación de funcionalidades relacionadas con el acceso y administración de usuarios.

**Casos evaluados:**

| ID     | Caso de prueba             | Resultado esperado                        |
| ------ | -------------------------- | ----------------------------------------- |
| CP-001 | Registro de usuario        | Usuario registrado correctamente          |
| CP-002 | Inicio de sesión           | Acceso exitoso al sistema                 |
| CP-003 | Recuperación de contraseña | Envío correcto del enlace de recuperación |
| CP-004 | Actualización de perfil    | Información actualizada exitosamente      |

---

### 🔔 Módulo de notificaciones

Validación del envío y gestión de notificaciones.

**Casos evaluados:**

| ID     | Caso de prueba              | Resultado esperado                            |
| ------ | --------------------------- | --------------------------------------------- |
| CP-005 | Recordatorio de medicación  | Notificación enviada en el horario programado |
| CP-006 | Alerta de bienestar         | Visualización correcta de la alerta           |
| CP-007 | Marcado como leído          | Cambio de estado exitoso                      |
| CP-008 | Eliminación de notificación | Notificación eliminada del historial          |

---

### 📅 Gestión de citas médicas

Verificación de la programación y seguimiento de citas.

**Casos evaluados:**

| ID     | Caso de prueba       | Resultado esperado                       |
| ------ | -------------------- | ---------------------------------------- |
| CP-009 | Crear cita médica    | Registro exitoso de la cita              |
| CP-010 | Modificar cita       | Actualización correcta de la información |
| CP-011 | Cancelar cita        | Eliminación o cancelación exitosa        |
| CP-012 | Recordatorio de cita | Notificación enviada correctamente       |

---

### 🤖 Recomendaciones de IA

Pruebas relacionadas con la generación de recomendaciones inteligentes.

**Casos evaluados:**

| ID     | Caso de prueba                   | Resultado esperado                         |
| ------ | -------------------------------- | ------------------------------------------ |
| CP-013 | Generación de recomendación      | Recomendación generada correctamente       |
| CP-014 | Detección de riesgo              | Alerta emitida ante patrones identificados |
| CP-015 | Actualización de recomendaciones | Información actualizada según nuevos datos |

---

## 📂 Gestión de incidencias

Durante la ejecución de pruebas se registran los errores detectados para su posterior corrección.

**Información registrada:**

| Campo         | Descripción                     |
| ------------- | ------------------------------- |
| ID Incidencia | Identificador único             |
| Descripción   | Detalle del error encontrado    |
| Severidad     | Baja, Media, Alta o Crítica     |
| Estado        | Abierta, En progreso o Resuelta |
| Responsable   | Desarrollador asignado          |

---

## 🛠️ Tecnología utilizada

| Tecnología        | Función en el módulo                  |
| ----------------- | ------------------------------------- |
| Jest              | Pruebas unitarias del backend         |
| Supertest         | Validación de endpoints API           |
| Postman           | Pruebas manuales de servicios REST    |
| Cypress           | Automatización de pruebas funcionales |
| MongoDB           | Datos de prueba y validación          |
| Node.js + Express | Backend evaluado                      |
| Vue 3             | Interfaz evaluada durante las pruebas |

---

## 📊 Métricas de calidad

El módulo permite medir indicadores de calidad como:

* Porcentaje de casos de prueba aprobados.
* Número de incidencias detectadas.
* Cobertura de pruebas.
* Tiempo promedio de resolución de errores.
* Estabilidad de los módulos integrados.

---

## 👤 Responsable

** Citlalli Pérez Dionicio**

