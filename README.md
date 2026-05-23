# 🤖 Chocolatech HR AI Agent

Asistente inteligente de Recursos Humanos construido con automatización mediante n8n, integración con Telegram, memoria conversacional persistente y capacidades de IA usando Cohere.

---

# 🚀 Descripción del Proyecto

Chocolatech HR AI Agent es un sistema conversacional diseñado para automatizar procesos de atención y soporte interno de RRHH utilizando tecnologías modernas de automatización e inteligencia artificial.

El agente interactúa mediante Telegram y es capaz de:

- responder consultas de RRHH
- mantener memoria conversacional
- consultar registros empresariales
- utilizar una base de conocimiento semántica
- generar respuestas inteligentes mediante IA

La arquitectura integra múltiples servicios cloud y bases de datos separadas para distintos propósitos funcionales.

---

# 🛠️ Tecnologías Utilizadas

| Tecnología | Uso |
|---|---|
| ⚙️ n8n | Automatización y orquestación de workflows |
| 💬 Telegram Bot API | Canal conversacional |
| 🧠 Cohere | Modelo conversacional IA |
| 🗄️ PostgreSQL | Memoria conversacional |
| 🗃️ MySQL | Consulta de registros RRHH |
| ☁️ Railway | Infraestructura cloud |
| 🔎 Embeddings | Recuperación semántica |
| 🔄 Workflows | Automatización de procesos |

---

# 🏗️ Arquitectura General

```text
Telegram Trigger
    ↓
Agente Inteligente RRHH
    ├── Motor Conversacional Cohere
    ├── Memoria Conversacional RRHH
    │        └── PostgreSQL (Railway)
    │
    ├── Consulta de Registros RRHH
    │        └── MySQL (Railway)
    │
    └── Base de Conocimiento RRHH
             └── Motor de Embeddings RRHH
    ↓
Enviar Mensaje Telegram
```

---

# ✨ Características Principales

- 🤖 Agente IA conversacional
- 💬 Integración completa con Telegram
- 🧠 Memoria conversacional persistente
- 🗄️ Integración PostgreSQL
- 🗃️ Consulta de registros MySQL
- 📚 Base de conocimiento semántica
- ⚙️ Automatización mediante n8n
- ☁️ Despliegue cloud con Railway
- 🔎 Recuperación inteligente de información
- 🧩 Arquitectura modular y escalable

---

# 📂 Estructura del Proyecto

```text
chocolatech-hr-ai-agent-Clase03/
│
├── README.md
├── .gitignore
├── .env.example
│
├── workflows/
│   └── hr-ai-agent-workflow.json
│
└── screenshots/
    └── workflow-n8n.png
```

---

# ⚙️ Variables de Entorno

Crear un archivo `.env` utilizando como referencia `.env.example`.

Ejemplo:

```env
TELEGRAM_BOT_TOKEN=YOUR_TELEGRAM_TOKEN
COHERE_API_KEY=YOUR_COHERE_API_KEY

# PostgreSQL Memory
POSTGRES_HOST=
POSTGRES_PORT=
POSTGRES_DB=
POSTGRES_USER=
POSTGRES_PASSWORD=

# MySQL HR Database
MYSQL_HOST=
MYSQL_PORT=
MYSQL_DATABASE=
MYSQL_USER=
MYSQL_PASSWORD=
```

---

# ☁️ Infraestructura Cloud

El proyecto utiliza Railway para:

- despliegue de bases de datos
- administración de variables de entorno
- infraestructura cloud
- conectividad externa para n8n

La arquitectura separa:

- PostgreSQL para memoria conversacional
- MySQL para registros empresariales RRHH

---

# 📸 Capturas del Proyecto

## 🔄 Workflow n8n

![Workflow n8n](screenshots/hr-ai-agent-workflow.png)

---

## 💬 Interacción en Telegram

![Interacción Telegram](screenshots/Interaccion-Telegram.png)

---

# 📚 Workflow Exportado

El workflow principal de n8n se encuentra en:

```text
workflows/hr-ai-agent-workflow.json
```

---

# 🚀 Posibles Mejoras Futuras

- múltiples agentes IA
- dashboards administrativos
- autenticación de usuarios
- integración con APIs empresariales
- RAG avanzado
- bases vectoriales dedicadas
- analytics conversacional
- soporte multiusuario
- gestión documental RRHH

---

# 🎯 Objetivo

Demostrar la implementación de un agente IA moderno utilizando:

- automatización
- memoria conversacional
- recuperación semántica
- arquitectura cloud
- integración conversacional empresarial
- múltiples motores de base de datos

---

# 👨‍💻 Autor

Proyecto desarrollado como práctica de automatización e integración de agentes IA utilizando tecnologías modernas de workflow orchestration, conversational AI y arquitectura cloud.