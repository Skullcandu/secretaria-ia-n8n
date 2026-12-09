# Mini-Lab: Asistente Ejecutivo IA con n8n, Gemini y Tailscale Funnel

Agente autónomo self-hosted desplegado en Docker para la gestión ejecutiva de correo electrónico (Gmail) y agenda (Google Calendar) mediante comandos en lenguaje natural desde Telegram, expuesto de forma segura a internet sin abrir puertos en el router local.

## Arquitectura y Flujo de Datos

```mermaid
flowchart LR
    A[Telegram Bot API] -->|HTTPS Webhook| B[Tailscale Funnel]
    B -->|Reverse Proxy :5678| C[n8n en Docker]
    D[Cron 08:00 AM] --> C
    C --> E{Filtro Chat ID}
    E -->|Autorizado| F[Agente IA - Gemini]
    F <--> G[Memoria Ventana 12]
    F <--> H[Gmail: Lectura / Borradores]
    F <--> I[Google Calendar: Consulta / Eventos]
    F --> J[Respuesta Telegram HTML]
```

## Controles de Seguridad Aplicados

| Capa | Control implementado | Objetivo |
| :--- | :--- | :--- |
| **Red y Perímetro** | **Tailscale Funnel (TLS)** | Exposición pública con certificado HTTPS gestionado sin configurar *Port Forwarding* ni exponer la IP residencial. |
| **Autenticación** | **Allowlist por `chat.id`** | Descarta inmediatamente cualquier mensaje entrante en Telegram que no provenga del ID numérico del propietario. |
| **Mínimo Privilegio** | **Gmail solo Borradores** | La herramienta de escritura opera exclusivamente sobre el recurso `Draft`, impidiendo el envío autónomo de correos. |
| **Human-in-the-Loop** | **Confirmación en Agenda** | El agente consulta disponibilidad pero exige confirmación explícita antes de crear o modificar eventos en Google Calendar. |
| **Prompt Injection** | **Aislamiento de contexto** | Regla de sistema que instruye tratar el cuerpo de los correos entrantes únicamente como datos pasivos e ignorar comandos embebidos. |

## Stack Tecnológico

* **Orquestación:** n8n (Self-Hosted vía Docker Compose)
* **Modelo LLM:** Google Gemini (Function Calling / Tool Use + Memoria conversacional)
* **Túnel e Ingreso:** Tailscale Funnel (`443` -> `127.0.0.1:5678`)
* **Integraciones:** Telegram Bot API, Gmail API (OAuth 2.0), Google Calendar API (OAuth 2.0)

## Despliegue Rápido

1. **Clonar el repositorio y preparar variables de entorno:**
   ```bash
   git clone [https://github.com/Skullcandu/secretario-ia-n8n.git](https://github.com/Skullcandu/secretario-ia-n8n.git)
   cd secretario-ia-n8n
   cp .env.example .env
   ```

2. **Levantar el contenedor de n8n:**
   ```bash
   docker compose up -d
   ```

3. **Exponer el puerto local mediante Tailscale Funnel:**
   ```bash
   tailscale funnel --bg 5678
   ```

4. **Importar el flujo y vincular credenciales:**
   * Acceder a la URL HTTPS asignada por Tailscale.
   * Importar `workflows/secretario-workflow.json`.
   * Configurar las credenciales de **Telegram**, **Google Gemini**, **Gmail OAuth2** y **Google Calendar OAuth2**, y reemplazar `TU_TELEGRAM_CHAT_ID` en los nodos correspondientes.

## Funcionalidades Principales

* **Briefing Matutino Automático (08:00 AM):** Cruza los eventos del día con correos relevantes de las últimas 24 horas y envía un resumen ejecutivo a Telegram.
* **Triaje Inteligente de Bandeja:** Aplica operadores nativos de búsqueda (`category:primary`, exclusión de remitentes `noreply` y alertas masivas) para destacar únicamente comunicaciones directas de selección o trámites reales.
* **Redacción Asistida:** Genera borradores contextuales en Gmail listos para revisión manual antes del envío.