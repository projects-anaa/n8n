# Agente dental (n8n)

Asistente de IA para una clínica dental, implementado como workflow de **n8n** y expuesto por **Telegram**. Atiende consultas sobre tratamientos y políticas, y gestiona citas (agendar, cancelar y reagendar) contra Google Calendar y Google Sheets.

## Capacidades

- Catálogo de tratamientos (costo, duración, especificaciones) vía Google Sheets
- Consulta de políticas de la clínica con RAG (Pinecone), por apartados
- Agendar cita nueva con validación de disponibilidad
- Cancelar cita existente
- Reagendar (liberar horario anterior y crear el nuevo)
- Memoria de conversación por chat de Telegram

## Stack

| Pieza | Uso |
| --- | --- |
| n8n | Orquestación del agente y subflujos |
| Telegram | Canal de entrada/salida |
| Google Gemini | Modelo del agente y embeddings |
| Google Sheets | Catálogo de servicios y registro de citas |
| Google Calendar | Disponibilidad y eventos de cita |
| Google Drive | Documento de políticas para indexar |
| Pinecone | Vector store de políticas (RAG) |

## Documentación

- [Arquitectura](docs/arquitectura.md) — componentes, integraciones y diagrama de flujo
- [Flujos y reglas](docs/flujos-y-reglas.md) — intenciones, reglas de negocio y subflujos

## Arranque local

En el directorio del proyecto (con Docker disponible):

```bash
docker compose up -d
```

La UI de n8n queda en [http://localhost:5678](http://localhost:5678). La zona horaria del contenedor es `America/Mexico_City`.

Credenciales necesarias en n8n (configurar en la UI, no versionar secretos):

- Telegram API
- Google Gemini (PaLM) API
- Google Sheets OAuth2
- Google Calendar OAuth2
- Google Drive OAuth2
- Pinecone API

## Workflows en el repositorio

| Archivo | Rol |
| --- | --- |
| `n8n/clinica_dental` | Copia versionada del workflow (versión anterior: vector store en memoria) |
| `agente_dental_detallado.json` | Export actual del agente (fuente de esta documentación; puede existir solo en disco local) |

Importa el JSON en n8n o trabaja sobre el workflow montado en `./n8n` según tu flujo de trabajo.
