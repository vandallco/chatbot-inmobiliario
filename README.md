# Chatbot Inmobiliario — n8n

Sistema de chatbot para agencias inmobiliarias construido en n8n. Atiende consultas por WhatsApp de forma automática usando un AI Agent con GPT-4o, busca propiedades, agenda visitas en Google Calendar, guarda leads en Google Sheets y escala a un agente humano cuando es necesario.

## Arquitectura

Un workflow principal recibe los mensajes de WhatsApp y los pasa a un AI Agent. El agente tiene acceso a 6 sub-workflows como herramientas, cada uno con una responsabilidad específica. La memoria de conversación persiste por sesión (chat_id).

```
WhatsApp (HTTP)
      │
      ▼
WF-01 Chatbot Principal  ←── AI Agent (GPT-4o) + memoria por sesión
      │
      ├──▶ WF-02 Buscar Propiedades    — consulta catálogo en Google Sheets
      ├──▶ WF-03 Guardar Lead           — registra contacto en CRM (Sheets)
      ├──▶ WF-04 Agendar Visita         — crea evento en Google Calendar
      ├──▶ WF-05 Derivar a Humano       — notifica al agente por Telegram
      ├──▶ WF-06 Registrar Analytics    — escribe evento en hoja de analytics
      └──▶ WF-07 Responder FAQ          — respuestas predefinidas a preguntas frecuentes

WF-09 Recordatorio de Visitas          — cron job que envía recordatorio 2-3hs antes
```

## Workflows incluidos

| Archivo | Descripción |
|---------|-------------|
| `WPP Chatbot - Workflow Principal (funcional).json` | Webhook WhatsApp → AI Agent con memoria |
| `[Tool] Buscar Propiedades (funcional).json` | Búsqueda en catálogo de propiedades |
| `[Tool] Guardar Lead (funcional).json` | Alta de lead en CRM |
| `[Tool] Agendar Visita (funcional).json` | Agendamiento en Google Calendar |
| `[Tool] Derivar a Humano (funcional).json` | Escalado a agente humano |
| `[Tool] Registrar Evento Analytics (funcional).json` | Logging de interacciones |
| `[Tool] Responder FAQ (funcional).json` | Respuestas a preguntas frecuentes |
| `WF-09 Recordatorio Visitas (funcional).json` | Recordatorio automático de visitas |

## Stack

| Componente | Tecnología |
|-----------|-----------|
| Orquestación | n8n (self-hosted) |
| IA | OpenAI GPT-4o via n8n AI Agent |
| Canal de entrada | WhatsApp Business (HTTP webhook) |
| CRM + Catálogo | Google Sheets (3 hojas: Catálogo, CRM, Analytics) |
| Agendamiento | Google Calendar |
| Notificaciones | Telegram (escalado a humano) |

## Configuración

1. Importar todos los `.json` en n8n (**Settings → Import workflow**)
2. Configurar credenciales en cada nodo:
   - OpenAI API Key
   - Google Sheets OAuth
   - Google Calendar OAuth
   - Telegram Bot Token
3. En los sub-workflows, reemplazar los placeholders:
   - `REEMPLAZAR_CON_ID_SPREADSHEET_*` → IDs reales de Google Sheets
   - Chat ID del agente en WF-05
4. En WF-01, personalizar el system prompt:
   - `[NOMBRE_AGENCIA]`, `[NOMBRE_BOT]`, `[CIUDAD_PRINCIPAL]`
5. Activar WF-01 para registrar el webhook de WhatsApp

## Diseño multi-tenant

La arquitectura está pensada para ser replicada por cliente. Para desplegar en una nueva agencia: duplicar los 7 workflows principales, actualizar credenciales y placeholders, activar el webhook.

## 🔒 Seguridad

Al automatizar conversaciones reales con datos personales de clientes, el diseño prioriza
el manejo seguro de credenciales y datos:

- **Sin API keys ni tokens hardcodeados** — todas las credenciales (OpenAI, Google, WhatsApp)
  se resuelven vía el **credential store de n8n**, referenciadas por id, nunca escritas en los workflows.
- **Webhook con path UUID no adivinable** — evita el descubrimiento por fuerza bruta del endpoint de entrada.
- **Principio de menor privilegio** — cada sub-workflow (buscar propiedades, guardar lead, agendar…)
  tiene una única responsabilidad y acceso acotado, en lugar de un workflow monolítico con acceso total.
- **Manejo de PII** — los datos de contacto de los leads se procesan por un flujo dedicado hacia el CRM,
  con derivación a un humano cuando corresponde.

> Sección documentada por el autor como parte de su formación en ciberseguridad (perfil SOC / Blue Team).
