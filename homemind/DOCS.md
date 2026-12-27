# HomeMind

HomeMind is a self-hosted, natural-language smart home assistant integrated directly with Home Assistant. It lets you query your home, run authorized device actions, review historical patterns, manage scheduled tasks, and interact through both the Web UI (via Home Assistant Ingress) and Telegram.

---

## Key Capabilities

- **Natural-language smart home control & queries:** Ask about room temperatures, open lights, doors, sensors, and energy usage, or control supported devices using everyday phrasing with area- and alias-aware resolution.
- **Temporal analytics & anomaly awareness:** Explore historical state changes, compare metrics across rooms or time periods (e.g., today vs. yesterday), and review detected anomalies and correlations.
- **Scheduled & conditional tasks:** Create one-time, recurring, or condition-based automations using natural language or the visual task editor.
- **Personal memory & home profile:** Remember user preferences, customize device roles and entity-level aliases, and hide noisy entities in HomeMind without disabling them in Home Assistant.
- **Multi-provider AI & optional external knowledge:** Connect cloud or local AI providers (such as Ollama, Gemini, OpenAI, Anthropic, Groq, NVIDIA NIM, OpenRouter, or xAI) with failover and monthly spending limits. Local smart home control and scheduled tasks continue to work even without an AI provider.
- **Telegram & voice support:** Send text or voice messages through an optional Telegram bot, or use the microphone button in the web chat over a secure context (`HTTPS`, `localhost`, or Ingress).
- **Least-privilege Home Assistant App:** Runs inside Home Assistant OS (`aarch64` and `amd64`) with MariaDB, Redis, Reverb, Nginx, queue workers, and scheduler bundled inside a single container with persistent `/data` storage.

### Example Commands

- **Status queries:** *"Are any lights left on?"*, *"What is the temperature in the living room?"*, *"What is the average temperature at home?"*
- **Device control:** *"Turn on the kitchen lights."*, *"Turn off all lights except the bedroom."*
- **History & analytics:** *"Which room was the warmest today?"*, *"Compare today's energy usage with yesterday."*, *"When was the front door last opened?"*
- **Tasks & reminders:** *"Turn on the hallway light tomorrow at 18:30."*, *"Notify me if the balcony door stays open for 10 minutes."*
- **Memory & preferences:** *"Remember that my preferred bedroom temperature is 21°C."*, *"What preferences do you remember?"*
- **External knowledge (when enabled):** *"What is the weather forecast for tomorrow?"*, *"Convert 100 EUR to USD."*

*(HomeMind supports natural language interaction; its built-in web interface labels are currently in Turkish.)*

---

## Initial Setup

1. **Install and start the App:** Click **Install**, then **Start**. On first boot, HomeMind initializes MariaDB, Redis, generates persistent application keys under `/data/homemind/.env`, and runs database migrations automatically.
2. **Retrieve the initial administrator password:**
   - If you left `initial_admin_password` empty in **Configuration**, open the **Log** tab after startup and copy the one-time generated password.
   - The default administrator e-mail is `admin@homemind.local` unless you changed `initial_admin_email` before the first start.
3. **Open the Web UI:** Click **Open Web UI** (or select **HomeMind** from the Home Assistant sidebar).
4. **Change your password:** Sign in and navigate to **Settings → Security** to replace the initial password.

### App Configuration Options

| Option | Default | Description |
| --- | --- | --- |
| `log_level` | `info` | Verbosity for application and container logs (`debug`, `info`, `warning`, `error`). |
| `initial_admin_name` | `HomeMind Yöneticisi` | Display name for the administrator account created on first start. |
| `initial_admin_email` | `admin@homemind.local` | Sign-in e-mail for the initial administrator account (used on first start only). |
| `initial_admin_password` | *(empty)* | Optional password for the initial admin. If empty, a strong random password is generated and logged once. |
| `admin_password_reset_code` | *(empty)* | Lost-password recovery. Set any unused value and restart the App to generate a new password in the **Log** tab. |
| `use_supervisor_home_assistant` | `true` | Automatically connects to Home Assistant using Supervisor credentials (no long-lived token required). |
| `direct_access` | `false` | Optional direct HTTP access on port `8100/tcp` for mobile/external clients. Requires mapping the port under **Network**. Always place behind an HTTPS reverse proxy before exposing externally. |

---

## Home Assistant & AI Provider Configuration

### Home Assistant Connection

- **Automatic (recommended):** Keep `use_supervisor_home_assistant` enabled. HomeMind connects to Home Assistant through the Supervisor API proxy with no manual token required.
- **Manual:** If you disable `use_supervisor_home_assistant`, open **Integrations** in HomeMind and configure your Home Assistant URL and long-lived access token.
- Entities marked as `hidden_by` in Home Assistant are automatically hidden inside HomeMind. You can also manage HomeMind-only visibility and aliases under **Devices & Areas** without modifying Home Assistant itself.

### AI Provider Setup (Optional)

HomeMind works out of the box for local smart home queries, device control, and scheduled tasks without an AI provider. To enable richer natural-language planning, summarization, and multi-intent conversations:

1. Go to **Settings → AI Providers** in HomeMind.
2. Add one or more providers (e.g., local **Ollama**, **Gemini**, **OpenAI**, **Anthropic**, **Groq**, **NVIDIA NIM**, **OpenRouter**, or **xAI**).
3. Enter your API key or local endpoint URL, select your preferred model(s), and run the built-in connection/inference test.
4. *(Recommended)* Configure provider fallback order and a monthly spending limit to control usage.

---

## Privacy & Data Processing

- **Local-first storage:** All application data — MariaDB database, Redis queues/cache, persistent `.env` keys, and uploaded files — is stored locally inside `/data` on your Home Assistant host.
- **Encrypted secrets:** API keys and integration tokens are stored using Laravel encrypted database casts.
- **Closed registration:** Public user registration is disabled. Accounts can only be created by an administrator.
- **Least-privilege container:** The App uses `homeassistant_api` only — no host network, no privileged mode, no `hassio_api`, and no extra mapped host directories.
- **External providers are opt-in:** Prompt text and relevant context are sent to cloud AI providers, web search endpoints, speech providers, or Telegram **only** if you explicitly configure and enable them.
- **Backups:** Configured with `backup: cold` so Home Assistant briefly stops the App during backup for a consistent database snapshot while excluding temporary logs and caches.

---

## Quick Getting-Started Guide

1. **Start HomeMind** and sign in via **Open Web UI** using the initial admin credentials.
2. **Change your password** under **Settings → Security**.
3. **Verify Home Assistant sync** in **Devices & Areas** — confirm your rooms, devices, and entities appear as expected, and hide any noisy entities if needed.
4. **Add an AI provider** (optional) under **Settings → AI Providers** and run a quick inference test.
5. **Send your first message** in the chat, e.g., ask for the temperature in a room or list lights that are currently on.
6. **Check system health** anytime under **Settings → System & Services** to monitor background workers, queues, and external service connectivity.

---

## Support & Updates

- Always create a Home Assistant App backup before upgrading.
- Release notes and version history are available in the **Changelog** tab.
- Repository & issues: [https://github.com/Sercan-Tan/homemind-apps](https://github.com/Sercan-Tan/homemind-apps)
