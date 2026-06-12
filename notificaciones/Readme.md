# 🔔 Notificaciones — VitalMind AI

## 📋 Descripción

El módulo de **Notificaciones** pertenece a la plataforma **VitalMind AI**, una aplicación inteligente de salud integral orientada al monitoreo preventivo y personalizado del bienestar de los usuarios mediante el uso de tecnologías modernas e Inteligencia Artificial.

Este módulo se encarga de gestionar y entregar recordatorios, alertas y avisos relevantes al usuario en tiempo real, asegurando que reciba información oportuna relacionada con su salud, medicación, citas médicas y metas de bienestar.

Las notificaciones están diseñadas para integrarse con los demás módulos de la plataforma, permitiendo que eventos como nuevas recomendaciones de IA, alertas de riesgo detectadas y recordatorios personalizados lleguen al usuario de forma inmediata y confiable.

---

## 🎯 Objetivo del módulo

Desarrollar una funcionalidad que permita al usuario recibir y gestionar notificaciones en tiempo real relacionadas con su medicación, citas médicas, metas de bienestar y alertas de riesgo generadas por el sistema de inteligencia artificial de VitalMind AI, fomentando una cultura de prevención y seguimiento continuo de la salud.

---

## 📐 Alcance

El módulo contempla las siguientes funcionalidades:

- Envío de recordatorios de medicación.
- Recordatorios de citas médicas programadas.
- Notificaciones sobre metas de bienestar.
- Alertas de riesgo detectadas por el motor de IA.
- Centro de notificaciones con historial de avisos.
- Marcado de notificaciones como leídas o eliminadas.

---

## ⚙️ Funcionalidades principales

### 🔔 Recordatorios de medicación

El sistema enviará alertas automáticas para recordar al usuario la toma de sus medicamentos según los horarios registrados en su perfil de salud.

Datos asociados:

| Campo | Descripción |
|---|---|
| Medicamento | Nombre del medicamento a recordar |
| Dosis | Cantidad indicada por toma |
| Frecuencia | Cada cuánto tiempo debe tomarse |
| Hora programada | Horario de la notificación |
| Estado | Tomado / Pendiente / Omitido |

---



### 🏃 Notificaciones de metas de bienestar

Envía avisos relacionados con el seguimiento de hábitos y objetivos de salud del usuario.

Incluye:

- Recordatorios de hidratación.
- Alertas de actividad física.
- Aviso de metas de sueño no alcanzadas.
- Mensajes motivacionales personalizados.

---

### ⚠️ Alertas de riesgo

El módulo recibirá alertas generadas automáticamente por el motor de IA al detectar patrones anómalos en el estado de salud del usuario.

Tipos de alerta:

- Síntomas recurrentes o de alta intensidad.
- Patrones de riesgo identificados en el historial médico.
- Combinaciones de hábitos que representan un factor de riesgo.

---

### 📂 Centro de notificaciones

Panel donde el usuario puede consultar el historial completo de notificaciones recibidas.

Funciones disponibles:

- Visualizar todas las notificaciones.
- Filtrar por tipo (medicación, citas, bienestar, alertas).
- Marcar notificaciones como leídas.
- Eliminar notificaciones individuales o en lote.

---

## 🛠️ Tecnología utilizada

| Tecnología | Función en el módulo |
|---|---|
| Socket.io | Comunicación en tiempo real para envío y recepción de notificaciones |
| Node.js + Express | Lógica del servidor para programación y despacho de notificaciones |
| MongoDB | Almacenamiento del historial y estado de cada notificación |
| Vue 3 (AlertsModule) | Interfaz del centro de notificaciones en el frontend |
| Observer Pattern | Comunicación reactiva entre componentes sin acoplamiento directo |

---

## 👤 Responsable

**Jenni Bautista Barrios**
Módulo: **Notificaciones**
Proyecto: **VitalMind AI**
