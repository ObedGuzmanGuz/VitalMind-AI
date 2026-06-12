# 🤖 Chatbot de Apoyo e IA — VitalMind AI

## 📋 Descripción

El módulo de **Chatbot de Apoyo e IA** pertenece a la plataforma **VitalMind AI**, una aplicación inteligente de salud integral orientada al monitoreo preventivo y personalizado del bienestar de los usuarios mediante el uso de tecnologías modernas e Inteligencia Artificial.

Este módulo actúa como la interfaz interactiva principal entre el usuario y el motor de IA. Permite a los usuarios resolver dudas en tiempo real, recibir recomendaciones orientativas de salud, apoyo emocional y consejos de bienestar general de manera accesible, segura y conversacional.

La información procesada en este chat se conecta de manera estratégica con los módulos de historial médico y registro de síntomas para contextualizar las respuestas, y tiene la capacidad de interactuar con el módulo de notificaciones ante la detección de anomalías.

---

## 🎯 Objetivo del módulo

Desarrollar una interfaz de chat inteligente e interactiva que, mediante la integración de una API de Inteligencia Artificial, ofrezca a los usuarios orientación personalizada sobre salud y bienestar, promoviendo la autogestión de hábitos saludables y el soporte emocional preventivo.

---

## 📐 Alcance

El módulo contempla las siguientes funcionalidades:

- Interfaz de usuario conversacional (Chat en tiempo real).
- Procesamiento de lenguaje natural mediante API de IA para recomendaciones orientativas.
- Configuración de directrices de seguridad (Prompts que aclaran que el sistema no reemplaza un diagnóstico médico).
- Almacenamiento e historial de la sesión de chat.
- Preparación de variables de contexto (Síntomas y hábitos) para personalizar las respuestas de la IA.

---

## ⚙️ Funcionalidades principales

### 💬 Interfaz de Chat Interactiva

Panel visual donde el usuario interactúa con el asistente virtual mediante mensajes de texto.

Componentes incluidos:
- Burbujas de chat diferenciadas (Usuario vs. IA).
- Indicador visual de escritura (*Typing indicator*).
- Historial de la conversación activa.

### 🧠 Motor de Orientación Médica y Bienestar

El núcleo del módulo procesa las consultas del usuario y devuelve respuestas optimizadas.

Estructura de datos de los mensajes:

| Campo | Descripción |
|---|---|
| id_mensaje | Identificador único del mensaje |
| rol | Emisor del mensaje (user / assistant / system) |
| contenido | Texto enviado o generado por la IA |
| timestamp | Fecha y hora exacta del mensaje |

### 🛡️ Filtro de Seguridad y Descargos de Responsabilidad

Mensajes automatizados de control para mitigar riesgos legales y de salud.
- Inserción de un *disclaimer* inicial: "Este chatbot ofrece orientación, no un diagnóstico médico".
- Detección de palabras clave de emergencia para sugerir asistencia médica humana inmediata.

---


## 🛠️ Tecnología utilizada

| Tecnología | Función en el módulo |
| --- | --- |
| API de IA (SDK) | Procesamiento de lenguaje natural y generación de respuestas |
| Node.js + Express | Creación de Endpoints (`POST /api/chatbot`) para comunicar el Front y el Back |
| MongoDB | Persistencia y guardado del historial de conversaciones por usuario |
| Vue 3 / Componentes | Interfaz gráfica y reactividad de la ventana del chat en el Frontend |

---

## ⏳ Estado del desarrollo

* [ ] Diseño de la interfaz gráfica del chat (Frontend)
* [ ] Creación de rutas y controladores en el servidor (Backend)
* [ ] Integración y pruebas con la API de IA (Prompts y seguridad)
* [ ] Conexión del historial de chat con la base de datos
* [ ] Integración de contexto de salud (Síntomas/Historial)

---

## 👤 Responsable

Responsable: **Carlos Daniel Garcia Pluma**

Módulo: **Chatbot de Apoyo e IA**

Proyecto: **VitalMind AI**

