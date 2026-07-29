# 🚀 Proyecto 03 - API REST con n8n

![n8n](https://img.shields.io/badge/n8n-Automatización-FF6D5A?style=for-the-badge&logo=n8n)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![REST API](https://img.shields.io/badge/REST-API-blue?style=for-the-badge)
![Estado](https://img.shields.io/badge/Estado-Completado-success?style=for-the-badge)

---

## 📌 Descripción

Este proyecto consiste en una automatización desarrollada en **n8n** que expone un **Webhook**, consume una **API REST** pública y devuelve la información de un usuario utilizando su **username** como parámetro de búsqueda.

La automatización demuestra cómo integrar servicios externos, procesar datos mediante JavaScript y responder solicitudes HTTP utilizando n8n.

---

# 🎯 Objetivos

- Crear un Webhook en n8n.
- Consumir una API REST.
- Procesar información utilizando JavaScript.
- Buscar usuarios mediante el parámetro `username`.
- Devolver una respuesta JSON al cliente.

---

# 🏗️ Arquitectura del Workflow

```
Webhook
    │
    ▼
Edit Fields
    │
    ▼
HTTP Request
    │
    ▼
Buscar Usuario
    │
    ▼
Respond to Webhook
```

---

# ⚙️ Tecnologías utilizadas

- n8n
- JavaScript
- REST API
- JSONPlaceholder
- HTTP Webhooks

---

# 🌐 API utilizada

https://jsonplaceholder.typicode.com/users

---

# 🚀 Endpoint

### Método

```http
GET
```

### URL

```text
http://localhost:5678/webhook/usuario?username=Bret
```

---

# ✅ Ejemplo de respuesta

```json
{
  "id": 1,
  "name": "Leanne Graham",
  "username": "Bret",
  "email": "Sincere@april.biz",
  "phone": "1-770-736-8031 x56442",
  "website": "hildegard.org"
}
```

---

# 📂 Estructura del proyecto

```
n8n-api-user-search
│
├── README.md
├── workflow.json
├── screenshots
│   ├── workflow.png
│   ├── execution.png
│   └── response.png
└── LICENSE
```

---

# 📥 Instalación

1. Clonar el repositorio.

```bash
git clone https://github.com/hugohdev-13/n8n-api-user-search.git
```

2. Abrir n8n.

3. Importar el archivo:

```
workflow.json
```

4. Activar el Workflow.

5. Ejecutar la siguiente petición:

```
GET http://localhost:5678/webhook/usuario?username=Bret
```

---

# 📸 Evidencias

## Workflow

> Agregar captura del flujo completo.

---

## Ejecución exitosa

> Agregar captura con todos los nodos en verde.

---

## Respuesta del Webhook

> Agregar captura del JSON devuelto.

---

# 💡 Aprendizajes

Durante este proyecto se reforzaron los siguientes conocimientos:

- Creación de Webhooks.
- Integración con APIs REST.
- Manipulación de datos con JavaScript.
- Uso del nodo HTTP Request.
- Respuesta mediante Respond to Webhook.
- Depuración de Workflows en n8n.

---

# 👨‍💻 Autor

**Héctor Hugo Hernández**

- GitHub: https://github.com/hugohdev-13

---

# ⭐ Próximos proyectos

Este repositorio forma parte de mi portafolio de automatización con **n8n**.

Próximos proyectos:

- 📧 Integración con Gmail.
- 🤖 Automatizaciones con OpenAI.
- 📊 Google Sheets.
- 💬 Slack.
- 🗄️ Bases de datos SQL.
- 📁 Google Drive.
- 🐍 Integración con Python.
