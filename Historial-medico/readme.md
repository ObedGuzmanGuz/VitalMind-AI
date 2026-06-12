# 🩺 Historial Médico — VitalMind AI

## 📋 Descripción

El módulo de **Historial Médico** pertenece a la plataforma **VitalMind AI** y centraliza el registro, almacenamiento y consulta del historial clínico del usuario.

Este módulo guarda antecedentes médicos, alergias, medicación actual y pasada, diagnósticos, resultados de laboratorio e informes clínicos, notas de profesionales y otros datos relevantes para el seguimiento longitudinal de la salud.

El Historial Médico se integra con los demás módulos de la plataforma para alimentar análisis, recomendaciones de la IA y alertas médicas, manteniendo privacidad y trazabilidad de los cambios.

---

## 🎯 Objetivo del módulo

Proveer un repositorio seguro y consultable del historial clínico que facilite la toma de decisiones, el seguimiento médico y la interoperabilidad entre sistemas sanitarios, mejorando continuidad y calidad en la atención.

---

## 📐 Alcance

El módulo contempla las siguientes funcionalidades:

- Registro de antecedentes personales y familiares.
- Gestión de alergias e intolerancias.
- Historial de medicación (actual y pasada).
- Registro de diagnósticos y problemas de salud.
- Almacenamiento de resultados de laboratorio e imágenes adjuntas.
- Notas y consultas de profesionales de la salud.
- Línea temporal cronológica del historial clínico.
- Control de acceso, consentimiento y auditoría de cambios.

---

## ⚙️ Funcionalidades principales

### 📑 Registro y consulta

Permite crear, editar y consultar entradas del historial médico con metadatos (fecha, profesional, fuente).

Campos típicos:

| Campo | Descripción |
|---|---|
| Tipo de registro | Diagnóstico / Medicación / Laboratorio / Nota |
| Fecha | Fecha del evento o registro |
| Profesional | Autor del registro |
| Detalle | Descripción o resultados |
| Adjuntos | Informes, imágenes, PDFs |

---

### 🔍 Búsqueda y línea temporal

Vista cronológica y filtros por tipo, período y profesional para facilitar la revisión clínica.

---

### 🔐 Privacidad y auditoría

Control de acceso por roles, registro de consentimientos y auditoría de cambios para cumplir con políticas de seguridad y privacidad.

---

### 🔁 Interoperabilidad

Soporte para estándares (por ejemplo FHIR) y exportación/importación de registros para integración con otros sistemas de salud.

---

## 🛠️ Tecnología utilizada

| Tecnología | Función en el módulo |
|---|---|
| Node.js + Express | API y lógica del servidor |
| MongoDB | Almacenamiento de registros clínicos y versiones |
| Vue 3 | Interfaz de usuario para consulta y edición |
| FHIR / HL7 | Soporte de interoperabilidad clínica |
| TLS + Encriptación en reposo | Protección de datos sensibles |
| RBAC / JWT | Control de acceso y autenticación |

---

## 👤 Responsable

**Yazmin Gutierrez Hernandez**
Módulo: **Historial Médico**
Proyecto: **VitalMind AI**
