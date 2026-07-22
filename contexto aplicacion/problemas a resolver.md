# Problemas a resolver — CrediBot v2

**Fecha:** julio 2026  
**Estado:** ✅ Todos resueltos

---

## Resumen

| # | Problema | Estado |
|---|---|---|
| 1 | Kapso en lugar de Twilio | ✅ Hecho |
| 2 | Crash con mensajes fuera de contexto | ✅ Hecho |
| 3 | Framework Agno | ✅ Hecho |
| 4 | Dashboard: seguir conversaciones | ✅ Hecho |
| 5 | Dashboard: hablar desde el panel | ✅ Hecho |
| 6 | Bot no responde a imágenes y audio | ✅ Hecho |

---

## 1. ✅ Kapso en lugar de Twilio — HECHO

**Qué se hizo:**
- `requirements.txt`: eliminada dependencia `twilio`
- `app/providers/whatsapp/kapso.py`: proveedor Kapso con `send_text_message` y `extract_kapso_messages`
- `app/api/routes_webhook.py`: webhook configurado para payloads de Kapso (`X-Webhook-Signature`, `X-Webhook-Event`)
- `app/core/config.py`: variables `kapso_*` (sin variables `twilio_*`)
- `app/services/whatsapp_service.py`: fachada que delega a Kapso

**No requiere acción adicional.**

---

## 2. ✅ Crash con mensajes fuera de contexto — HECHO

### Solución implementada

El bot ahora **entiende texto libre** y responde de forma natural sin romper el flujo:

**Detección de texto libre** (`app/agent/state_manager.py`):
- `is_free_text_out_of_context(state, text)`: detecta si el usuario escribió una explicación (>=8 caracteres con letras) en un estado que espera un dato numérico

**Manejo sin derivar** (`app/services/conversation_service.py:229-248`):
- `_handle_invalid_input()`: si detecta texto libre, **no cuenta como fallo de validación**
- Resetea el contador de fallos para no derivar prematuramente
- Responde con `contextual_retry_message` que pide el dato pendiente

**Respuesta natural con Agno** (`app/agent/credibot_agent.py`):
- `render_free_text_retry()`: usa Agno para generar una respuesta empática que reconoce lo que el usuario dijo y vuelve a pedir el dato
- Recibe el historial reciente de la conversación para mantener contexto
- Usa tools seguros (sin `consultar_perfil_crediticio`) para no revelar datos

### Ejemplo corregido

```text
Estado actual: ASK_AMOUNT (el bot pide el monto)
Usuario: "Necesito un préstamo para mi negocio que tiene problemas económicas"
Bot: [detecta texto libre → no cuenta como fallo → Agno responde]
Bot: "Entiendo que necesitas el préstamo para tu negocio. 
      Para continuar, ¿cuál es el monto que deseas solicitar? (en dólares)"
```

### Archivos clave

| Archivo | Función |
|---|---|
| `app/agent/state_manager.py:19-24` | `is_free_text_out_of_context()` — detecta texto libre |
| `app/services/conversation_service.py:229-248` | `_handle_invalid_input()` — maneja sin derivar |
| `app/agent/credibot_agent.py:17-59` | `render_free_text_retry()` — respuesta natural con Agno |
| `app/agent/conversation_memory.py` | Historial reciente para contexto del agente |

---

## 3. ✅ Framework Agno — HECHO

### Qué se implementó

**Dependencia** (`requirements.txt`):
```
agno>=2.0,<3
```

**Agente principal** (`app/agent/credibot_agent.py`):
- Usa `agno.agent.Agent` con `OpenAIResponses`
- Model: OpenAI GPT (configurable via `settings.openai_model`)
- Instructions: system prompt de CrediBot
- Tools: lista segura de herramientas
- Markdown: deshabilitado (respuestas para WhatsApp)
- Importación diferida para que el webhook siga si Agno no está instalado

**System prompt** (`app/agent/prompts.py`):
- Rol: asistente de precalificación de crédito por WhatsApp de ULEAM
- Reglas: no inventar datos, no revelar información innecesaria, responder breve
- Instrucción: reconocer contexto del usuario y volver a pedir el dato pendiente

**Gestor de estado** (`app/agent/state_manager.py`):
- `EXPECTED_INPUTS`: mapeo de estado → dato esperado
- `expected_input_for_state()`: describe qué dato se espera en cada estado
- `is_free_text_out_of_context()`: distingue explicación humana de dato mal formado

**Memoria de conversación** (`app/agent/conversation_memory.py`):
- `recent_conversation_memory()`: obtiene últimos 8 mensajes de Supabase
- Formato: "Cliente: ... / CrediBot: ..."
- Fuente de verdad: Supabase (no caché)

**Tools** (`app/tools/credit_tools.py`):
- `validar_cedula()` — valida formato y dígito verificador
- `consultar_perfil_crediticio()` — consulta buró simulado
- `calcular_monto_maximo()` — calcula capacidad estimada
- `registrar_solicitud()` — indica que el registro es del flujo validado
- `derivar_a_asesor()` — indica que la derivación requiere petición explícita
- `obtener_politica_credito()` — RAG desde documentos Markdown
- `tools_for_agent(safe_only)`: lista de tools para Agno (safe_only omite perfil crediticio)
- Todas las tools registran auditoría en `tool_audit_logs`

**Agente de redacción** (`app/agent/openai_agent.py`):
- Se mantiene como fallback para respuestas base
- `render_reply()`: reescribe respuestas con OpenAI (sin Agno)
- Se usa para estados normales; Agno se usa para texto libre

### Arquitectura resultante

```
Mensaje usuario
      │
      ▼
┌─────────────────┐
│ state_manager   │  ← máquina de estados (controla el paso)
└────────┬────────┘
         ▼
┌─────────────────┐
│ intent_service  │  ← detecta: handoff, RAG, reinicio, texto libre
└────────┬────────┘
         ▼
┌─────────────────┐
│ Agno Agent      │  ← genera respuesta natural (texto libre)
│ + tools         │    OpenAI redacta (estados normales)
└────────┬────────┘
         ▼
   Respuesta → WhatsApp
```

---

## 4. ✅ Dashboard: seguir conversaciones — HECHO

### Qué se implementó

**Página nueva** (`dashboard/pages/6_Conversaciones.py`):

1. **Lista de conversaciones:**
   - Métricas: total, activas, con derivación
   - Búsqueda por nombre, teléfono, estado o motivo
   - Selectbox para elegir conversación

2. **Al seleccionar una conversación:**
   - **Historial de mensajes** con burbujas de chat (HTML/CSS):
     - "Cliente" para mensajes entrantes
     - "CrediBot" para respuestas del bot
     - "Asesor" para respuestas manuales del dashboard
   - Timestamps en cada mensaje
   - **Estado y contexto** a la derecha:
     - Cliente, teléfono, estado actual, activa/no activa
     - Última actualización
     - Derivación: status, motivo, resumen
     - Solicitud de crédito: monto, plazo, ingreso, resultado

3. **Servicios** (`dashboard/services/supabase_dashboard.py`):
   - `obtener_conversaciones()`: lista todas las conversaciones
   - `obtener_mensajes_conversacion(id)`: historial de mensajes
   - `obtener_casos_de_conversaciones()`: casos de handoff

---

## 5. ✅ Dashboard: hablar desde el panel — HECHO

### Qué se implementado

**Formulario de respuesta** (`dashboard/pages/3_Casos_Derivados.py:188-222`):
- `enviar_respuesta_humana()` desde `supabase_dashboard.py`
- Campo de texto: "Mensaje al cliente"
- Botón: "Enviar por WhatsApp"
- Confirmación de envío exitoso
- Auto-refresh de la conversación

**Conversación en vivo** (`dashboard/pages/3_Casos_Derivados.py:447-458`):
- Toggle "Actualizar en vivo" con refresh cada 5 segundos
- Muestra mensajes del bot + mensajes del asesor
- Indicador visual de quién habló (CrediBot vs Asesor vs Cliente)

**Endpoint backend** (`app/api/routes_admin.py:47-65`):
- `POST /admin/handoff/{case_id}/reply`
- Recibe `{ "message": "texto" }`
- Llama a `reply_as_advisor(case_id, message)`
- Envía por WhatsApp vía Kapso
- Registra en Supabase con `source: "dashboard_human"`

**Servicio de handoff** (`app/services/handoff_service.py`):
- `reply_as_advisor(case_id, message)`:
  - Valida que el caso exista y esté abierto
  - Obtiene el teléfono del usuario
  - Envía mensaje por Kapso
  - Registra en `messages` con direction: `outbound` y source: `dashboard_human`
  - Actualiza transcript del caso
  - Actualiza estado del caso a `assigned`

**Configuración del dashboard** (`dashboard/services/supabase_dashboard.py`):
- `obtener_estado_configuracion()`: verifica si Supabase y backend están listos
- `can_reply`: indica si se puede responder desde el panel
- `reply_mode`: "backend_api" o "none"
- Muestra advertencia si falta configuración

### Flujo completo del asesor

```text
1. Asesor ingresa al panel → login
2. Ve métricas en dashboard principal
3. Entra a "Atención Humana" (Casos Derivados)
4. Ve lista de casos pendientes con nombre, teléfono, motivo
5. Selecciona un caso → ve historial de mensajes del bot
6. Escribe respuesta en el campo de texto
7. Hace clic en "Enviar por WhatsApp"
8. El mensaje se envía vía Kapso al usuario
9. El mensaje queda registrado en Supabase
10. Puede cerrar el caso cuando termine
```

---

## 6. ✅ Bot no responde a imágenes y audio — HECHO

### Solución implementada

**Detección de mensajes no-texto** (`app/providers/whatsapp/kapso.py:77-95`):
- `extract_kapso_messages()` ahora detecta el tipo de mensaje
- Si `message_type != "text"`, retorna un dict con `reply` en lugar de `message`
- Responde: "Por favor, envíame tu mensaje como texto. Puedo entenderte mejor cuando escribes."

**Procesamiento en webhook** (`app/api/routes_webhook.py:86-90`):
- Si el mensaje tiene `reply` (no-texto), lo envía directamente
- Llama a `restart_after_non_text()` para reiniciar la conversación después de 3 segundos

**Reinicio de conversación** (`app/services/conversation_service.py`):
- `restart_after_non_text(phone)`: programa un reinicio de la conversación
- Después de responder al usuario, el bot vuelve al menú principal

### Flujo corregido

```text
Usuario envía imagen
Bot: "Por favor, envíame tu mensaje como texto. Puedo entenderte mejor cuando escribes."
[3 segundos después]
Bot: [reinicia conversación → muestra menú principal]
```

### Archivos clave

| Archivo | Función |
|---|---|
| `app/providers/whatsapp/kapso.py:77-95` | Detecta mensajes no-texto y retorna `reply` |
| `app/api/routes_webhook.py:86-90` | Procesa mensajes no-texto y reinicia conversación |
| `app/services/conversation_service.py` | `restart_after_non_text()` — reinicia después de 3s |

---

## Estado final

| # | Problema | Estado | Archivos clave |
|---|---|---|---|
| 1 | Kapso en lugar de Twilio | ✅ | `providers/whatsapp/kapso.py`, `routes_webhook.py` |
| 2 | Crash con mensajes fuera de contexto | ✅ | `agent/state_manager.py`, `agent/credibot_agent.py` |
| 3 | Framework Agno | ✅ | `agent/credibot_agent.py`, `agent/prompts.py`, `tools/credit_tools.py` |
| 4 | Dashboard: seguir conversaciones | ✅ | `dashboard/pages/6_Conversaciones.py` |
| 5 | Dashboard: hablar desde el panel | ✅ | `dashboard/pages/3_Casos_Derivados.py`, `routes_admin.py` |
| 6 | Bot no responde a imágenes y audio | ✅ | `providers/whatsapp/kapso.py`, `routes_webhook.py` |
