# PROMT — Instrucciones para implementar CrediBot v2

**Este documento contiene las instrucciones exactas que Codex debe seguir para implementar las mejoras de CrediBot v2. Cada sección es una tarea independiente y accionable.**

---

## Estado de implementación

| # | Tarea | Estado |
|---|---|---|
| 1 | Migrar de Twilio a Kapso | ✅ Hecho |
| 2 | Implementar agente IA con Agno | ✅ Hecho |
| 3 | Corregir crash con mensajes fuera de contexto | ✅ Hecho |
| 4 | Implementar tools del agente | ✅ Hecho |
| 5 | Implementar RAG para políticas de crédito | ✅ Hecho |
| 6 | Crear seed de perfiles crediticios | ✅ Hecho |
| 7 | Mejorar el dashboard Streamlit | ✅ Hecho |
| 8 | CI/CD con GitHub Actions | ✅ Hecho |
| 9 | Diagramas Mermaid | ✅ Hecho |
| 10 | Documentación y README | ✅ Hecho |
| 11 | Manejar mensajes no-texto (imágenes, audio) | ✅ Hecho |

**Fecha:** julio 2026

---

## Contexto general

CrediBot es un bot conversacional por WhatsApp para precalificación de créditos en Ecuador. La v1 ya está completa (FastAPI + Supabase + Twilio + Streamlit). Ahora debemos migrar a v2 con las siguientes correcciones y mejoras:

- **Kapso** en lugar de Twilio para WhatsApp
- **Agno** como framework para el agente de IA
- **Corregir el crash** cuando el usuario describe una razón al chatbot
- **Mejorar el dashboard** para seguir conversaciones y hablar desde el panel

Lee el archivo `contexto aplicacion/v2 de credibot todo el contexto.md` para entender todo el contexto del proyecto.

---

## TAREA 1: Migrar de Twilio a Kapso — ✅ HECHO

### Objetivo
Reemplazar la integración con Twilio Console por Kapso como proveedor de WhatsApp.

### Qué se hizo

1. **Eliminar dependencias de Twilio:**
   - Eliminado `twilio` de `requirements.txt`
   - Eliminadas todas las referencias a Twilio en el código
   - Eliminadas variables de entorno: `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_WHATSAPP_FROM`, `TWILIO_VALIDATE_SIGNATURE`

2. **Crear proveedor Kapso:**
   - Creado archivo `app/providers/whatsapp/kapso.py`
   - Implementada función `send_text_message(to_phone, message)` usando la API de Kapso
   - Implementada función `extract_kapso_messages()` para parsear payloads de Kapso

3. **Actualizar webhook:**
   - Modificado `app/api/routes_webhook.py` para recibir payloads de Kapso en lugar de Twilio
   - Adaptado el parsing del mensaje entrante al formato de Kapso
   - Mantenido el endpoint GET para verificación del webhook

4. **Actualizar configuración:**
   - Agregadas variables de entorno: `KAPSO_API_KEY`, `KAPSO_PHONE_NUMBER_ID`, `KAPSO_WEBHOOK_SECRET`
   - Actualizado `.env.example`
   - Actualizado `app/core/config.py` para leer las nuevas variables

5. **Documentar:**
   - Creado `docs/kapso_setup.md` con instrucciones de configuración

---

## TAREA 2: Implementar agente IA con Agno — ✅ HECHO

### Objetivo
Reemplazar la máquina de estados rígida por un agente conversacional usando el framework Agno.

### Qué se hizo

1. **Instalar Agno:**
   - Agregado `agno>=2.0,<3` a `requirements.txt`

2. **Crear agente principal:**
   - Creado archivo `app/agent/credibot_agent.py`
   - Agente usando Agno con:
     - Modelo: OpenAI GPT (configurable)
     - System prompt: rol de asistente crediticio de CrediBot
     - Tools: lista segura de herramientas
     - Importación diferida para que el webhook siga si Agno no está instalado

3. **Crear system prompt:**
   - Creado archivo `app/agent/prompts.py`
   - System prompt incluye:
     - Nombre del bot: CrediBot
     - Propósito: precalificación de crédito en Ecuador
     - Reglas: no inventar datos, usar tools para consultas, mantener tono formal-amigable
     - Instrucciones para manejar mensajes fuera de contexto
     - Siempre ofrecer opción de hablar con asesor

4. **Crear gestor de estado:**
   - Creado archivo `app/agent/state_manager.py`
   - `EXPECTED_INPUTS`: mapeo de estado → dato esperado
   - `expected_input_for_state()`: describe qué dato se espera en cada estado
   - `is_free_text_out_of_context()`: distingue explicación humana de dato mal formado

5. **Crear memoria de conversación:**
   - Creado archivo `app/agent/conversation_memory.py`
   - `recent_conversation_memory()`: obtiene últimos 8 mensajes de Supabase
   - Formato: "Cliente: ... / CrediBot: ..."
   - Fuente de verdad: Supabase (no caché)

6. **Integrar con el motor conversacional existente:**
   - Modificado `app/services/conversation_service.py`
   - Agno se usa para texto libre; OpenAI redacta respuestas base
   - La lógica de reglas de negocio se mantiene en `domain/credit_rules.py`

---

## TAREA 3: Corregir crash con mensajes fuera de contexto — ✅ HECHO

### Objetivo
Que el bot no muera cuando el usuario escribe algo inesperado (una razón, explicación, o texto libre).

### Qué se hizo

1. **Manejar excepciones en el webhook:**
   - Envolver el procesamiento de mensajes en try/except
   - Registrar errores en logs pero no crashear
   - Responder con un mensaje amigable si hay error interno

2. **Entrenar al agente para mensajes fuera de contexto:**
   - En el system prompt, instruir al agente para que:
     - Reconozca mensajes que no corresponden al estado actual
     - Responda de forma natural y breve
     - Vuelva a pedir el dato del estado actual
     - No revele información interna del sistema

3. **Implementar fallback:**
   - Si el agente no puede procesar un mensaje, usar un fallback seguro
   - El fallback debe: reconocer el mensaje, ofrecer ayuda, y volver al flujo
   - Si el usuario insiste en hablar con humano → derivar a asesor

4. **Validación robusta de entradas:**
   - Validar que el mensaje no esté vacío
   - Validar que el teléfono sea válido
   - Manejar payloads malformados de Kapso
   - Rate limiting para evitar abuso

---

## TAREA 4: Implementar tools del agente — ✅ HECHO

### Objetivo
Crear todas las tools que el agente Agno puede invocar.

### Qué se hizo

1. **Tool `validar_cedula`:**
   - En `app/domain/cedula_validator.py`
   - Validar formato (10 dígitos)
   - Validar dígito verificador (módulo 10)

2. **Tool `consultar_perfil_crediticio`:**
   - En `app/tools/credit_tools.py`
   - Consultar `credit_profiles` en Supabase por cédula
   - Registrar en `tool_audit_logs`

3. **Tool `calcular_monto_maximo`:**
   - En `app/tools/credit_tools.py`
   - Calcular capacidad estimada

4. **Tool `registrar_solicitud`:**
   - En `app/tools/credit_tools.py`
   - Indica que el registro es del flujo validado

5. **Tool `derivar_a_asesor`:**
   - En `app/tools/credit_tools.py`
   - Indica que la derivación requiere petición explícita

6. **Tool `obtener_politica_credito`:**
   - En `app/tools/credit_tools.py`
   - Usa `rag_service.build_policy_answer()` para buscar políticas

7. **Registro de tools:**
   - `tools_for_agent(safe_only)`: lista de tools para Agno
   - safe_only omite `consultar_perfil_crediticio` para texto libre

---

## TAREA 5: Implementar RAG para políticas de crédito — ✅ HECHO

### Objetivo
Que el agente pueda responder preguntas sobre políticas de crédito usando RAG.

### Qué se hizo

1. **Crear módulo RAG:**
   - Creado `app/rag/__init__.py`
   - Creado `app/rag/ingest.py`: ingestión de documentos Markdown
   - Creado `app/rag/retriever.py`: retriever con similarity search

2. **Implementar RAG básico:**
   - `app/services/rag_service.py`: RAG con coincidencia léxica
   - `search_policies(query)`: busca secciones relevantes
   - `build_policy_answer(query)`: construye respuesta con chunks

3. **Integrar con el agente:**
   - La tool `obtener_politica_credito` usa `rag_service`
   - Cuando el usuario pregunta sobre políticas, el agente invoca la tool
   - Los chunks recuperados se incluyen en el contexto

---

## TAREA 6: Crear seed de perfiles crediticios — ✅ HECHO

### Objetivo
Poblar la base de datos con perfiles ficticios para pruebas y demo.

### Qué se hizo

1. **Crear script de seed:**
   - Creado `supabase/seed_credit_profiles.sql`
   - 50+ perfiles con cédulas válidas (módulo 10)
   - Cubren las 4 categorías:
     - Excelente (750-999)
     - Aceptable (550-749)
     - Regular (349-549)
     - Alto Riesgo (< 349)
   - Algunos con mora activa
   - Al menos 1 en lista negra

2. **Crear eventos de historial:**
   - Poblado `credit_history_events` con eventos variados

3. **Documentar cédulas de prueba:**
   - Incluido en el mismo script SQL

---

## TAREA 7: Mejorar el dashboard Streamlit — ✅ HECHO

### Objetivo
Agregar funcionalidades de seguimiento de conversaciones y respuesta desde el panel.

### Qué se hizo

1. **Nueva página: Seguimiento de conversaciones:**
   - Creado `dashboard/pages/6_Conversaciones.py`
   - Mostrar conversaciones activas y derivadas
   - Historial completo de mensajes con burbujas de chat
   - Estado actual del flujo
   - Razón de derivación (si aplica)
   - Perfil crediticio consultado (si aplica)

2. **Nueva página: Responder desde el dashboard:**
   - Modificado `dashboard/pages/3_Casos_Derivados.py`
   - Formulario de respuesta con campo de texto
   - Botón "Enviar por WhatsApp"
   - Confirmación de envío
   - Auto-refresh de la conversación

3. **Servicio de Kapso para dashboard:**
   - `dashboard/services/supabase_dashboard.py`
   - `enviar_respuesta_humana()`: envía mensaje por WhatsApp
   - `obtener_conversaciones()`: lista conversaciones
   - `obtener_mensajes_conversacion()`: historial de mensajes

4. **Actualizar navegación:**
   - Páginas actualizadas en el menú de Streamlit

---

## TAREA 8: CI/CD con GitHub Actions — ✅ HECHO

### Objetivo
Configurar pipeline automatizado de build, test y deploy.

### Qué se hizo

1. **Crear workflow de CI:**
   - Creado `.github/workflows/ci.yml`
   - Trigger: push a `develop` o `main`, PR a `develop` o `main`
   - Steps: checkout, setup Python 3.12, install deps, lint (ruff), test (pytest)

2. **Crear workflow de deploy:**
   - Creado `.github/workflows/deploy.yml`
   - Trigger: push a `main` (producción) o `develop` (staging)
   - Steps: checkout, build Docker image, push a Artifact Registry, deploy a Cloud Run

3. **Crear Dockerfile:**
   - Creado `creditbot/Dockerfile`
   - Base: python:3.12-slim
   - Install deps, copy app, expose port, run uvicorn

---

## TAREA 9: Diagramas Mermaid — ✅ HECHO

### Objetivo
Crear diagramas de arquitectura y flujo para la entrega académica.

### Qué se hizo

1. **Diagrama de contexto (C4 nivel 1):**
   - Creado `creditbot/docs/diagramas/contexto.mmd`
   - Muestra CrediBot como sistema central
   - Muestra actores: usuario WhatsApp, asesor humano, Supabase, Kapso, OpenAI

2. **Diagrama de contenedores (C4 nivel 2):**
   - Creado `creditbot/docs/diagramas/contenedores.mmd`
   - Muestra: FastAPI, Agno Agent, Supabase, Redis, Kapso, OpenAI, Streamlit

3. **Máquina de estados:**
   - Creado `creditbot/docs/diagramas/flujo_estados.mmd`
   - Estados del flujo de precalificación
   - Transiciones con condiciones

4. **Diagrama de flujo de datos:**
   - Creado `creditbot/docs/diagramas/flujo_datos.mmd`
   - Flujo de un mensaje: WhatsApp → Kapso → FastAPI → Agno → Tools → Supabase → respuesta

---

## TAREA 10: Documentación y README — ✅ HECHO

### Objetivo
Actualizar la documentación del proyecto para v2.

### Qué se hizo

1. **Actualizar README principal:**
   - Descripción actualizada de CrediBot v2
   - Stack tecnológico actualizado (Kapso, Agno, Redis, Cloud Run)
   - Instrucciones de instalación actualizadas
   - Variables de entorno documentadas
   - Cómo ejecutar localmente
   - Cómo ejecutar pruebas
   - Cómo desplegar
   - Declaración de uso de IA (obligatorio)

2. **Documentar endpoints:**
   - Actualizado `creditbot/docs/endpoints.md`

3. **Documentar flujo conversacional:**
   - Actualizado `creditbot/docs/flujo_conversacional.md`

4. **Documentar configuración de Kapso:**
   - Creado `creditbot/docs/kapso_setup.md`

5. **Documentar despliegue:**
   - Actualizado `creditbot/docs/despliegue.md` para Cloud Run

---

## TAREA 11: Manejar mensajes no-texto (imágenes, audio) — ✅ HECHO

### Objetivo
Que el bot responda siempre, sin importar el tipo de mensaje que reciba.

### Qué se hizo

1. **Detectar mensajes no-texto:**
   - Modificado `app/providers/whatsapp/kapso.py:77-95`
   - `extract_kapso_messages()` detecta el tipo de mensaje
   - Si `message_type != "text"`, retorna un dict con `reply` en lugar de `message`
   - Responde: "Por favor, envíame tu mensaje como texto. Puedo entenderte mejor cuando escribes."

2. **Procesar mensajes no-texto en webhook:**
   - Modificado `app/api/routes_webhook.py:86-90`
   - Si el mensaje tiene `reply` (no-texto), lo envía directamente
   - Llama a `restart_after_non_text()` para reiniciar la conversación después de 3 segundos

3. **Reinicio de conversación:**
   - Implementado en `app/services/conversation_service.py`
   - `restart_after_non_text(phone)`: programa un reinicio de la conversación
   - Después de responder al usuario, el bot vuelve al menú principal

---

## Convenciones de código

- **Commits:** `feat:`, `fix:`, `chore:`, `docs:`, `test:`, `refactor:`
- **Rama de trabajo:** `develop`
- **No commitear:** `.env`, claves secretas, tokens
- **Tests:** ejecutar `pytest` antes de cada commit
- **Lint:** ejecutar `ruff check` antes de cada commit
- **Idioma:** español ecuatoriano en prompts y mensajes
