# 🤖 AI Calendar Agent | Agente de Calendario con IA

> **Telegram voice bot that automatically schedules events in Google Calendar using AI**
> **Bot de voz por Telegram que agenda eventos automáticamente en Google Calendar usando IA**

---

## 🇬🇧 English

### What does it do?

A conversational AI agent that receives voice messages via Telegram, transcribes them with Whisper, interprets them with Llama 3.3, and automatically manages your Google Calendar.

**Features:**
- 🎙️ Schedule events by voice — "Meeting with the team next Monday at 10am for 2 hours"
- 📆 Query your agenda — "What do I have today / this week / this month?"
- ⚠️ Conflict detection — alerts you if the time slot is already taken
- ☀️ Daily morning summary — automatic agenda for the next day sent at 8am
- 🛡️ Error handling — notifies you via Telegram if something fails

### Architecture

```
Telegram (voice) → n8n → Groq Whisper (transcription) → Llama 3.3 (interpretation) → Google Calendar
```

### Tech Stack

| Component | Technology | Cost |
|---|---|---|
| Messaging | Telegram Bot API | Free |
| Orchestrator | n8n (self-hosted) | Free |
| Infrastructure | Railway | Free tier ($5/mo) |
| Database | PostgreSQL | Free (included) |
| Transcription | Groq Whisper Large V3 | Free |
| LLM | Llama 3.3 70B (Groq) | Free |
| Calendar | Google Calendar API | Free |

### Prerequisites

- Telegram account + bot created via [@BotFather](https://t.me/BotFather)
- [Groq](https://console.groq.com) account (free API key)
- [Google Cloud](https://console.cloud.google.com) project with Calendar API enabled
- [Railway](https://railway.app) account with n8n deployed

### Installation

#### 1. Deploy n8n on Railway
1. Go to [railway.app](https://railway.app) and create an account
2. Search for the "n8n" template → select **n8n [Jun '26]** by shinyduo's Projects
3. Deploy — Railway will set up n8n + PostgreSQL automatically
4. Access your n8n instance at the generated URL

#### 2. Get your API credentials

**Telegram Bot Token:**
1. Open Telegram → search [@BotFather](https://t.me/BotFather)
2. Send `/newbot` → follow the steps
3. Copy the bot token

**Telegram Chat ID:**
1. Open Telegram → search [@userinfobot](https://t.me/userinfobot)
2. Send any message → copy your ID

**Groq API Key:**
1. Go to [console.groq.com](https://console.groq.com)
2. Create account → API Keys → Create Key

**Google Calendar OAuth:**
1. Go to [console.cloud.google.com](https://console.cloud.google.com)
2. Create a project → enable **Google Calendar API**
3. Configure OAuth consent screen (External)
4. Create OAuth 2.0 credentials (Web application)
5. Add redirect URI: `https://YOUR-N8N-URL/rest/oauth2-credential/callback`
6. Add your email as a test user
7. Save Client ID and Client Secret

#### 3. Import workflows into n8n
1. Open your n8n instance
2. Click **+** (new workflow) → **Import from file**
3. Import each JSON file:
   - `agente_calendario_principal.json` — main agent
   - `resumen_diario.json` — daily morning summary
   - `error_handler.json` — error notifications

#### 4. Replace placeholders
In each workflow, replace these values with your own:

| Placeholder | Where to find it |
|---|---|
| `TU_TELEGRAM_BOT_TOKEN` | @BotFather on Telegram |
| `TU_GROQ_API_KEY` | console.groq.com |
| `TU_CHAT_ID` | @userinfobot on Telegram |

#### 5. Connect Google Calendar
1. Open the **"Crear evento en Google Calendar"** node
2. Click **Set up credential**
3. Enter your Client ID and Client Secret
4. Authorize with your Google account

#### 6. Publish and test
1. Click **Publish** on each workflow
2. Send a voice message to your bot: *"Meeting with the team next Friday at 3pm"*
3. Check if the event appears in your Google Calendar

### How to use it

| Action | Example voice message |
|---|---|
| Schedule event | "Dentist appointment Tuesday at 5pm for 1 hour" |
| Query today | "What do I have today?" |
| Query week | "What do I have this week?" |
| Query month | "What do I have this month?" |
| Unknown command | "Hello" → bot shows help message |

### Repository structure

```
├── workflows/
│   ├── agente_calendario_principal.json
│   ├── resumen_diario.json
│   └── error_handler.json
├── docs/
│   └── Agente_Calendario_Documentacion.docx
└── README.md
```

---

## 🇦🇷 Español

### ¿Qué hace?

Un agente de IA conversacional que recibe mensajes de voz por Telegram, los transcribe con Whisper, los interpreta con Llama 3.3 y gestiona automáticamente tu Google Calendar.

**Funcionalidades:**
- 🎙️ Agendar eventos por voz — "Reunión con el equipo el lunes a las 10, 2 horas"
- 📆 Consultar agenda — "¿Qué tengo hoy / esta semana / este mes?"
- ⚠️ Detección de conflictos — te avisa si el horario ya está ocupado
- ☀️ Resumen matutino automático — agenda del día siguiente enviada a las 8am
- 🛡️ Manejo de errores — te notifica por Telegram si algo falla

### Arquitectura

```
Telegram (voz) → n8n → Groq Whisper (transcripción) → Llama 3.3 (interpretación) → Google Calendar
```

### Stack tecnológico

| Componente | Tecnología | Costo |
|---|---|---|
| Canal de mensajes | Telegram Bot API | Gratis |
| Orquestador | n8n (self-hosted) | Gratis |
| Infraestructura | Railway | Tier gratis ($5/mes) |
| Base de datos | PostgreSQL | Gratis (incluido) |
| Transcripción | Groq Whisper Large V3 | Gratis |
| LLM | Llama 3.3 70B (Groq) | Gratis |
| Calendario | Google Calendar API | Gratis |

### Requisitos previos

- Cuenta de Telegram + bot creado con [@BotFather](https://t.me/BotFather)
- Cuenta en [Groq](https://console.groq.com) (API key gratuita)
- Proyecto en [Google Cloud](https://console.cloud.google.com) con Calendar API habilitada
- Cuenta en [Railway](https://railway.app) con n8n deployado

### Instalación

#### 1. Deployar n8n en Railway
1. Ir a [railway.app](https://railway.app) y crear una cuenta
2. Buscar el template "n8n" → seleccionar **n8n [Jun '26]** de shinyduo's Projects
3. Hacer deploy — Railway configura n8n + PostgreSQL automáticamente
4. Acceder a tu instancia de n8n por la URL generada

#### 2. Obtener las credenciales

**Bot Token de Telegram:**
1. Abrir Telegram → buscar [@BotFather](https://t.me/BotFather)
2. Mandar `/newbot` → seguir los pasos
3. Copiar el token del bot

**Chat ID de Telegram:**
1. Abrir Telegram → buscar [@userinfobot](https://t.me/userinfobot)
2. Mandar cualquier mensaje → copiar tu ID

**Groq API Key:**
1. Ir a [console.groq.com](https://console.groq.com)
2. Crear cuenta → API Keys → Create Key

**Google Calendar OAuth:**
1. Ir a [console.cloud.google.com](https://console.cloud.google.com)
2. Crear proyecto → habilitar **Google Calendar API**
3. Configurar Pantalla de consentimiento OAuth (Externa)
4. Crear credenciales OAuth 2.0 (Aplicación web)
5. Agregar URI de redirect: `https://TU-URL-N8N/rest/oauth2-credential/callback`
6. Agregar tu email como usuario de prueba
7. Guardar Client ID y Client Secret

#### 3. Importar los workflows en n8n
1. Abrir tu instancia de n8n
2. Click en **+** (nuevo workflow) → **Import from file**
3. Importar cada archivo JSON:
   - `agente_calendario_principal.json` — agente principal
   - `resumen_diario.json` — resumen matutino automático
   - `error_handler.json` — notificaciones de error

#### 4. Reemplazar los placeholders
En cada workflow, reemplazá estos valores con los tuyos:

| Placeholder | Dónde conseguirlo |
|---|---|
| `TU_TELEGRAM_BOT_TOKEN` | @BotFather en Telegram |
| `TU_GROQ_API_KEY` | console.groq.com |
| `TU_CHAT_ID` | @userinfobot en Telegram |

#### 5. Conectar Google Calendar
1. Abrir el nodo **"Crear evento en Google Calendar"**
2. Click en **Set up credential**
3. Ingresar Client ID y Client Secret
4. Autorizar con tu cuenta de Google

#### 6. Publicar y probar
1. Click en **Publish** en cada workflow
2. Mandar un audio al bot: *"Reunión con el equipo el viernes a las 3 de la tarde"*
3. Verificar que el evento aparezca en Google Calendar

### Cómo usarlo

| Acción | Ejemplo de mensaje de voz |
|---|---|
| Agendar evento | "Turno médico el martes a las 5, 1 hora" |
| Consultar hoy | "¿Qué tengo hoy?" |
| Consultar semana | "¿Qué tengo esta semana?" |
| Consultar mes | "¿Qué tengo este mes?" |
| Comando desconocido | "Hola" → el bot muestra ayuda |

### Estructura del repositorio

```
├── workflows/
│   ├── agente_calendario_principal.json
│   ├── resumen_diario.json
│   └── error_handler.json
├── docs/
│   └── Agente_Calendario_Documentacion.docx
└── README.md
```

---

## License | Licencia

MIT License — feel free to use, modify and distribute.
MIT License — libre para usar, modificar y distribuir.

---

*Built with n8n, Groq, Telegram and Google Calendar API*
*Construido con n8n, Groq, Telegram y Google Calendar API*
