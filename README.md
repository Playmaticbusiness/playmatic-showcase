<table align="center"><tr><td bgcolor="#0d1117" align="center">
  <img src="playmatic-logo.png" alt="Playmatic" width="300">
</td></tr></table>


<p align="center">
  Asistente de IA para restaurantes: atiende mensajes y reservas por Instagram
  para que ningún cliente se quede sin respuesta.
</p>

<p align="center">
  <a href="https://playmatic.es">playmatic.es</a> ·
  Málaga, Costa del Sol ·
  Proyecto en fase de validación
</p>

<p align="center">
  <img src="https://img.shields.io/badge/FastAPI-Python%203.12-009688" alt="FastAPI">
  <img src="https://img.shields.io/badge/Next.js-15-000000" alt="Next.js">
  <img src="https://img.shields.io/badge/PostgreSQL-pgvector-336791" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Gemini-AI-8E75B2" alt="Gemini">
  <img src="https://img.shields.io/badge/Instagram-Meta%20API-E4405F" alt="Instagram">
</p>

---

## Qué es

Playmatic conecta la cuenta de Instagram de un restaurante con un agente de IA
que responde a los clientes, consulta la disponibilidad real de mesas y crea
reservas, derivando la conversación a una persona cuando hace falta. El
restaurante gestiona todo desde un panel web: reservas, conversaciones, mesas,
menú, horarios y analíticas.

Está pensado para restaurantes independientes que reciben reservas por
Instagram fuera de horario o en pleno servicio, cuando nadie puede estar
pendiente del móvil.

## Cómo funciona

1. Un cliente escribe al Instagram del restaurante preguntando por una mesa.
2. El agente responde con la información real del local (menú, horarios,
   alérgenos) y comprueba la disponibilidad de mesas en ese momento.
3. Si hay sitio, crea la reserva y aparece al instante en el panel del
   restaurante. Si la conversación se complica, la deriva a una persona.

## Funcionalidades

- **Agente conversacional por Instagram** con webhook propio de Meta:
  verificación de firma, deduplicación de eventos y procesado asíncrono.
- **Reservas reales**: disponibilidad por sala y mesa, ventana temporal
  validada, creación atómica con idempotencia ante reintentos y pausa de
  emergencia por restaurante.
- **Conocimiento del restaurante (RAG)**: menú, alérgenos, horarios y normas
  indexados con embeddings para responder con datos del propio local.
- **Panel multi-tenant** para restaurantes y consola de administración:
  reservas, conversaciones con traspaso a humano, plano de mesas, menú
  editable, ajustes del bot y analíticas con exportación CSV.
- **Tiempo real** en el panel mediante Server-Sent Events.
- **Renovación automática** de los tokens de Instagram de larga duración.

## Arquitectura

```mermaid
flowchart LR
    IG[Instagram / Meta] -->|webhook firmado| API[FastAPI]
    API -->|encola| R[(Redis)]
    R --> W[Worker ARQ]
    W -->|agente + RAG| LLM[Gemini]
    W --> DB[(PostgreSQL + pgvector)]
    API --> DB
    PANEL[Panel Next.js] -->|proxy BFF, cookies httpOnly| API
    API -->|SSE| PANEL
```

| Pieza | Tecnología |
|---|---|
| Backend | Python 3.12, FastAPI, SQLAlchemy async, Alembic |
| Base de datos | PostgreSQL 16 con pgvector |
| Cola y caché | Redis 7, worker ARQ |
| IA | Google Gemini (agente y embeddings) |
| Panel | Next.js 15, React 19, Tailwind CSS |
| Despliegue | Docker Compose y Caddy en VPS |
| Web pública | HTML/CSS/JS estática |

## Seguridad

- Webhook de Meta con verificación de firma *fail-closed*: sin firma válida,
  no se procesa el evento.
- Credenciales de cada restaurante (tokens y app secrets) cifradas en reposo
  con Fernet.
- Sesión del panel en cookies `httpOnly` mediante proxy BFF same-origin;
  ningún token en `localStorage` ni en la URL.
- Rate limiting en login y en mensajes entrantes del webhook.
- Secretos solo por variables de entorno; el repositorio no contiene valores
  reales.

Detalle y canal de reporte en [SECURITY.md](SECURITY.md).

## Estado

Playmatic está en fase de validación: el producto funciona de extremo a
extremo en entorno de pruebas y busca restaurantes piloto en Málaga y la
Costa del Sol. WhatsApp está previsto como segunda fase.

## ¿Tienes un restaurante?

Estamos buscando restaurantes piloto en Málaga y la Costa del Sol para probar
Playmatic en condiciones reales. Escríbenos a
[contacto@playmatic.es](mailto:contacto@playmatic.es).

## Autor

**Emilio Blanco Soto** — Founder & Lead Developer
[contacto@playmatic.es](mailto:contacto@playmatic.es) · [playmatic.es](https://playmatic.es)

## Licencia

Este repositorio es solo de presentación del proyecto. El código es
propietario y no se concede licencia de uso, copia ni distribución.
