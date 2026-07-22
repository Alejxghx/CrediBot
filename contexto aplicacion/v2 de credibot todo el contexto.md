# CrediBot v2 — Todo el contexto

**Documento consolidado del proyecto completo**  
**Versión:** 1.0  
**Fecha:** julio 2026  
**Estado:** Activo — en desarrollo de v2

---

## 1. Qué es CrediBot

Bot conversacional por **WhatsApp** para **precalificación de crédito**. Orientado a usuarios ecuatorianos, guía al usuario paso a paso: verificación de identidad, consulta de historial crediticio, cálculo de capacidad de pago y resultado final (`preaprobado`, `observado`, `no_cumple`). Deriva a asesor humano cuando aplica.

---

## 2. Estado actual (v1 completada)

La Fase 1 (backend FastAPI + Supabase) y la Fase 2 (panel Streamlit) están **completadas** (29/29 tareas en `tareas.md`).

### Stack v1 (completado)

| Componente | Tecnología |
|---|---|
| Backend | Python + FastAPI |
| Base de datos | Supabase (PostgreSQL) |
| WhatsApp | Twilio Console (Sandbox) |
| Despliegue | Render |
| Panel admin | Streamlit |

### Lo que ya funciona en v1

1. FastAPI con `/health`, simulador local y webhook WhatsApp
2. Máquina de estados: `START → MENU → ASK_NAME → ASK_AMOUNT → ASK_TERM → ASK_INCOME → CONFIRM_DATA → SHOW_RESULT → FINISHED`
3. Regla de negocio simple: `cuota = monto/plazo`, `capacidad = ingreso * 0.30`
4. Supabase con tablas: `users`, `conversations`, `messages`, `credit_requests`, `handoff_cases`
5. Repositorios: usuarios, conversaciones, mensajes, crédito, handoff
6. Servicios: validación, reglas de negocio, plantillas de mensajes, motor conversacional
7. Webhook WhatsApp vía Twilio + envío de respuestas
8. Flujo de derivación humana
9. Endpoints admin: listar solicitudes, casos derivados, historial por teléfono
10. Pruebas unitarias (17 tests con pytest)
11. Panel Streamlit: dashboard, solicitudes, casos derivados, usuarios, login con contraseña
12. Despliegue en Render (`Procfile`, `render.yaml`)

### Repositorio

| Dato | Valor |
|---|---|
| GitHub | https://github.com/Erickelrojo-22/CrediBot-Uleam |
| Rama principal | `main` (story mapping) |
| Rama de desarrollo | `develop` (todo el código) |

---

## 3. Problemas identificados por el ingeniero

El ingeniero revisó la v1 y determinó que se deben corregir/implementar las siguientes mejoras:

### 3.1 El bot muere cuando se le describe una razón al chatbot

**Problema crítico:** cuando el usuario escribe algo que el bot no espera (una razón, explicación, o texto libre fuera del flujo), el sistema falla o se bloquea. La máquina de estados rígida no maneja entradas fuera de contexto. Esto debe corregirse con un agente IA que pueda comprender y responder a cualquier mensaje del usuario sin romper el flujo.

### 3.2 Falta escalar el bot

La v1 funciona como demo técnica pero no está lista para producción real. Falta:
- Motor de IA conversacional (no solo respuestas rígidas)
- Verificación de identidad real (cédula + historial crediticio)
- Tools conectadas a base de datos
- RAG para responder preguntas sobre políticas de crédito
- CI/CD automatizado
- Manejo robusto de errores

### 3.3 Usar Kapso en lugar de Twilio

**Decisión del ingeniero:** migrar de Twilio Console a **Kapso** como proveedor de WhatsApp. Kapso ofrece una API más simple y directa para integración con chatbots.

### 3.4 Usar framework Agno para el agente de IA

**Decisión del ingeniero:** utilizar **Agno** (framework para construir agentes de IA) en lugar de construir el orquestador manualmente. Agno proporciona herramientas predefinidas para:
- Gestión de tools/function calling
- Memoria de conversación
- Orquestación de agente
- Integración con modelos de IA

### 3.5 Pulir el dashboard y agregar funcionalidades

El panel Streamlit necesita mejoras:
- **Seguimiento de conversaciones:** cuando el bot determina que no puede contestar y deriva a humano, el asesor debe poder ver la conversación completa en el dashboard y continuar desde ahí.
- **Hablar desde el dashboard:** el asesor debe poder responder directamente al usuario desde el panel administrativo, enviando mensajes por WhatsApp a través de Kapso.

---

## 4. Arquitectura v2 (propuesta)

```text
                         ┌──────────────────┐
                         │   WhatsApp API    │
                         │     (Kapso)       │
                         └────────┬─────────┘
                                  │ webhook
                                  ▼
┌──────────────┐        ┌──────────────────┐        ┌─────────────────┐
│   GitHub     │─CI/CD─►│  Cloud Run /     │◄──────►│   Supabase      │
│   Actions    │        │  ECS / Azure CA  │        │  (PostgreSQL)   │
└──────────────┘        └────────┬─────────┘        └────────┬────────┘
                                 │                            │
                                 │         ┌──────────────────┘
                                 ▼         ▼
                        ┌──────────────────┐
                        │  Agente CrediBot  │
                        │  (FastAPI + Agno) │
                        ├──────────────────┤
                        │ • Agno Agent      │
                        │ • State manager   │
                        │ • Tools (Kapso,   │
                        │   Supabase, RAG)  │
                        │ • RAG retriever   │
                        └────────┬─────────┘
                                 │
                    ┌────────────┼────────────┐
                    ▼            ▼            ▼
           ┌────────────┐ ┌────────────┐ ┌────────────┐
           │  OpenAI    │ │  pgvector  │ │  Streamlit │
           │  API (GPT) │ │  / RAG DB  │ │  Dashboard │
           └────────────┘ └────────────┘ └────────────┘
```

### 4.1 Capas del backend v2

| Capa | Responsabilidad |
|---|---|
| `api/` | Webhooks Kapso, simulador, admin, health |
| `agent/` | Orquestación con Agno, prompts, memoria |
| `tools/` | Funciones invocables por el agente |
| `rag/` | Ingesta de documentos, embeddings, búsqueda semántica |
| `domain/` | Reglas de negocio crediticio (elegibilidad, montos) |
| `repositories/` | Acceso a Supabase |
| `providers/` | Kapso (WhatsApp), OpenAI (IA) |

### 4.2 Stack tecnológico v2

| Componente | Tecnología v2 | Notas |
|---|---|---|
| Backend API | Python 3.12 + FastAPI | Mantenido de v1 |
| Agente IA | **Agno** | Nuevo framework |
| Base de datos | Supabase (PostgreSQL) | Mantenido de v1 |
| Sesión activa | **Redis** | Nuevo — Upstash/Memorystore |
| Vector store (RAG) | pgvector en Supabase | Nuevo |
| IA conversacional | OpenAI API (GPT + function calling) | Nuevo |
| Embeddings | text-embedding-3-small | Nuevo |
| WhatsApp | **Kapso** (reemplaza a Twilio) | Migración |
| Panel admin | Streamlit (mejorado) | Mantenido + nuevas funcionalidades |
| CI/CD | GitHub Actions | Nuevo |
| Cloud deploy | Google Cloud Run | Nuevo |
| Contenedor | Docker | Nuevo |
| Tests | pytest + httpx | Mantenido de v1 |
| Lint | ruff | Nuevo |

---

## 5. Flujo conversacional v2

### 5.1 Enfoque híbrido (aprobado por profesor)

- **Máquina de estados** controla el paso del flujo (modelado obligatorio)
- **Agente Agno + GPT** genera respuestas naturales e invoca tools
- El LLM no reemplaza las reglas de negocio ni decide elegibilidad/montos

### 5.2 Flujo de negocio

```text
INICIO → BIENVENIDA → CONSENTIMIENTO → CÉDULA → VERIFICACIÓN IDENTIDAD
→ (No elegible → HANDOFF) → PRECALIFICACIÓN → CÁLCULO → RESULTADO → CONFIRMAR → FIN
```

### 5.3 Estados de conversación

| Estado | Responsable | Descripción |
|---|---|---|
| `START` | Backend | Inicio de conversación |
| `MENU` | Backend | Mostrar opciones |
| `CONSENTIMIENTO` | Backend | Aceptar tratamiento de datos |
| `ASK_CEDULA` | Backend | Solicitar cédula (10 dígitos Ecuador) |
| `VERIFY_IDENTITY` | Backend | Consultar perfil crediticio + verificar identidad |
| `NOT_ELIGIBLE` | Backend | No elegible → explicar + ofrecer asesor |
| `ASK_INCOME` | Backend | Solicitar ingreso mensual |
| `ASK_TERM` | Backend | Solicitar plazo deseado |
| `CALCULATE` | Backend | Calcular monto máximo |
| `SHOW_RESULT` | Backend | Presentar resultado |
| `CONFIRM` | Backend | Confirmar solicitud |
| `HANDOFF` | Backend | Derivar a asesor humano |
| `FINISHED` | Backend | Cierre de conversación |

### 5.4 Manejo de mensajes fuera de contexto (FIX CRÍTICO)

Cuando el usuario escribe algo que no corresponde al estado actual (una razón, explicación, o texto libre):
1. El agente Agno detecta que es una respuesta fuera de turno
2. Responde de forma natural y breve reconociendo el mensaje
3. **Vuelve a pedir el dato del estado actual** sin romper el flujo
4. Si el usuario pide explícitamente hablar con humano → HANDOFF

---

## 6. Reglas de negocio (Ecuador — escala 1–999)

### 6.1 Categorización del score

| Categoría | Rango | TEA anual | Multiplicador ingreso |
|---|---|---|---|
| Excelente | 750–999 | 14.5% | hasta 6x |
| Aceptable | 550–749 | 16.0% | hasta 4x |
| Regular | 349–549 | 16.5% | hasta 1.5x |
| Alto Riesgo | < 349 | N/A | $0 (no elegible) |

### 6.2 Elegibilidad

```text
SI score < 349 (alto_riesgo)     → NO_ELEGIBLE
SI mora_activa > 30 días         → NO_ELEGIBLE (derivar a asesor)
SI lista_negra                   → NO_ELEGIBLE
SI sin_historial                 → tratar como REGULAR (observado, monto conservador)
SI score >= 349                  → elegible para precalificación
```

### 6.3 Capacidad de pago y resultado

```text
capacidad = ingreso_neto * 0.35 - cuotas_actuales
cuota = monto * [r * (1+r)^n] / [(1+r)^n - 1]    (r = tasa_mensual)
```

| Condición | Resultado |
|---|---|
| categoría == alto_riesgo | `no_cumple` |
| categoría == regular | `observado` (derivar recomendado) |
| cuota <= capacidad Y categoría excelente/aceptable | `preaprobado` |
| cuota <= capacidad × 1.15 | `observado` |
| cuota > capacidad × 1.15 | `no_cumple` |

---

## 7. Base de datos

### 7.1 Tablas existentes (v1 — se mantienen)

- `users` — usuarios por teléfono
- `conversations` — estado de conversación por usuario
- `messages` — historial de mensajes
- `credit_requests` — solicitudes de crédito
- `handoff_cases` — casos derivados a asesor

### 7.2 Nuevas tablas (v2)

```sql
-- Perfil crediticio simulado (escala Ecuador 1–999)
CREATE TABLE credit_profiles (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    cedula VARCHAR(10) NOT NULL UNIQUE,
    full_name TEXT NOT NULL,
    credit_score INTEGER NOT NULL CHECK (credit_score BETWEEN 1 AND 999),
    score_category TEXT NOT NULL CHECK (
        score_category IN ('excelente', 'aceptable', 'regular', 'alto_riesgo')
    ),
    active_credits INTEGER DEFAULT 0,
    total_debt NUMERIC(12,2) DEFAULT 0,
    has_delinquency BOOLEAN DEFAULT FALSE,
    delinquency_days INTEGER DEFAULT 0,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Historial de eventos crediticios
CREATE TABLE credit_history_events (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    credit_profile_id UUID REFERENCES credit_profiles(id),
    event_type TEXT NOT NULL,
    description TEXT,
    event_date DATE,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Auditoría de tools invocadas por el agente
CREATE TABLE tool_audit_logs (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    conversation_id UUID REFERENCES conversations(id),
    tool_name TEXT NOT NULL,
    input_payload JSONB,
    output_payload JSONB,
    latency_ms INTEGER,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- RAG: documentos y chunks
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE rag_documents (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    title TEXT NOT NULL,
    source_path TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE rag_chunks (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    document_id UUID REFERENCES rag_documents(id),
    content TEXT NOT NULL,
    embedding VECTOR(1536),
    metadata JSONB,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Extensiones a users existente
ALTER TABLE users ADD COLUMN IF NOT EXISTS cedula VARCHAR(10) UNIQUE;
ALTER TABLE users ADD COLUMN IF NOT EXISTS consent_given BOOLEAN DEFAULT FALSE;
ALTER TABLE users ADD COLUMN IF NOT EXISTS consent_at TIMESTAMPTZ;
```

### 7.3 Datos de prueba (seed)

Cargar 20–50 perfiles crediticios ficticios con cédulas válidas (módulo 10), cubriendo las 4 categorías Ecuador.

---

## 8. Tools del agente

| Tool | Descripción |
|---|---|
| `validar_cedula` | Formato + dígito verificador |
| `consultar_perfil_crediticio` | Historial + score por cédula |
| `verificar_identidad` | Cruza cédula con nombre declarado |
| `calcular_monto_maximo` | Calcula techo de crédito y cuota |
| `registrar_solicitud` | Guarda solicitud en BD |
| `registrar_mensaje` | Persiste turno de conversación |
| `derivar_a_asesor` | Crea caso de handoff |
| `obtener_politica_credito` | RAG: consulta documentos de política |

---

## 9. Endpoints

| Método | Ruta | Uso |
|---|---|---|
| `GET` | `/health` | Verificar servidor |
| `POST` | `/simulate/message` | Probar bot sin WhatsApp |
| `GET` | `/webhook/whatsapp` | Estado del webhook |
| `POST` | `/webhook/whatsapp` | Recibir mensajes de Kapso |
| `GET` | `/admin/requests` | Listar solicitudes de crédito |
| `GET` | `/admin/handoff` | Casos pendientes de asesor |
| `GET` | `/admin/conversations/{phone}` | Historial por teléfono |

---

## 10. Panel administrativo Streamlit (v2)

### 10.1 Funcionalidades actuales (v1 completadas)

- Dashboard general con métricas
- Vista de solicitudes con filtros
- Vista de casos derivados
- Vista de usuarios
- Login con contraseña
- Exportación CSV

### 10.2 Nuevas funcionalidades v2

#### Seguimiento de conversaciones

Cuando el bot deriva a humano (HANDOFF), el asesor puede:
1. Ver la conversación completa en el dashboard
2. Ver el historial de mensajes (entrantes y salientes)
3. Ver el contexto de por qué se derivó (razón del handoff)
4. Ver el perfil crediticio del usuario (si se consultó)

#### Hablar desde el dashboard

El asesor puede:
1. Seleccionar una conversación derivada
2. Escribir un mensaje desde el panel
3. El mensaje se envía al usuario por WhatsApp a través de Kapso
4. La respuesta queda registrada en Supabase
5. El asesor puede tomar el control de la conversación

---

## 11. Variables de entorno

```env
APP_NAME=CrediBot
APP_ENV=development
APP_DEBUG=true

SUPABASE_URL=https://your-project.supabase.co
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key

# Kapso (reemplaza Twilio)
KAPSO_API_KEY=your-kapso-api-key
KAPSO_PHONE_NUMBER=your-kapso-phone-number

# OpenAI
OPENAI_API_KEY=your-openai-api-key

# Redis
REDIS_URL=redis://default:password@host:port

# Dashboard
ADMIN_DASHBOARD_PASSWORD=your-admin-password

DEFAULT_COUNTRY_CODE=593
```

---

## 12. Estructura del proyecto v2

```text
CrediBot-Uleam/
├── .github/
│   └── workflows/
│       ├── ci.yml
│       └── deploy.yml
├── contexto aplicacion/
│   ├── contexto.md
│   ├── creditbot_requisitos_y_arquitectura_v2.md
│   └── v2 de credibot todo el contexto.md
├── creditbot/
│   ├── app/
│   │   ├── main.py
│   │   ├── api/
│   │   ├── agent/           # Agno agent
│   │   ├── tools/           # Tools invocables
│   │   ├── rag/             # RAG retriever
│   │   ├── domain/          # Reglas de negocio
│   │   ├── providers/       # Kapso, OpenAI
│   │   ├── repositories/
│   │   ├── schemas/
│   │   ├── core/
│   │   └── tests/
│   ├── dashboard/           # Streamlit
│   ├── supabase/
│   ├── infra/
│   │   ├── Dockerfile
│   │   └── cloudrun.yaml
│   ├── docs/
│   ├── requirements.txt
│   └── .env.example
├── tareas.md
└── README.md
```

---

## 13. CI/CD

| Rama | Entorno | Despliegue |
|---|---|---|
| `develop` | Staging | Automático al pasar CI |
| `main` | Producción / demo | Automático con aprobación |

Pipeline: Build → Test (pytest) → Lint (ruff) → Push image → Deploy Cloud Run → Smoke test

---

## 14. Presupuesto OpenAI

**Techo: ~$10 USD** (demo académica)
- Usar modelo económico disponible
- Limitar historial enviado al LLM
- Cachear respuestas RAG frecuentes
- Probar mayormente con `/simulate/message`
- No usar LLM para cálculos (eso lo hace `domain/credit_rules.py`)

---

## 15. Próximos pasos (orden de implementación)

1. **Migrar de Twilio a Kapso** — cambiar proveedor WhatsApp
2. **Implementar agente con Agno** — reemplazar máquina de estados rígida
3. **Corregir crash con mensajes fuera de contexto** — agente maneja texto libre
4. **Implementar tools** — cédula, perfil crediticio, cálculo, handoff
5. **Implementar RAG** — políticas de crédito
6. **Crear seed de perfiles crediticios** — 20-50 perfiles ficticios
7. **Mejorar dashboard** — seguimiento de conversaciones + hablar desde panel
8. **CI/CD con GitHub Actions** — build + test + deploy
9. **Desplegar en Google Cloud Run** — contenedor Docker
10. **Diagramas Mermaid** — contexto, contenedores, máquina de estados
11. **Documentación final** — README con declaración de IA

---

## 16. Decisiones cerradas

| Tema | Decisión |
|---|---|
| WhatsApp | **Kapso** (reemplaza Twilio) |
| Framework agente IA | **Agno** |
| Modelo IA | OpenAI GPT (API key del equipo) |
| Base de datos | Supabase (PostgreSQL) |
| Sesión activa | Redis (Upstash/Memorystore) |
| Panel admin | Streamlit (mejorado) |
| CI/CD | GitHub Actions |
| Deploy | Google Cloud Run |
| Score crediticio | Escala Ecuador 1–999 |
| Datos | Solo ficticios (política del curso) |
| Presupuesto OpenAI | ~$10 USD |
