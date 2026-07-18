# Arquitectura consolidada

## 1. Flujo operativo actual (previo a automatización)

1. El operador de la aerolínea reporta la contingencia y una hora aproximada de inicio de traslado.
2. Se acepta el servicio por WhatsApp en un número especial, según disponibilidad.
3. El operador formaliza el requerimiento por correo electrónico (esto sella el compromiso con la aerolínea).
4. Coordinación en tiempo real con el personal en el counter del aeropuerto (mismo WhatsApp) para definir puerta y piso de salida real.
5. Se envía un código QR al responsable de la aerolínea, quien lo entrega a los pax.
6. Los pax escanean el QR y escriben por WhatsApp (siempre inician ellos la conversación).
7. Hoy: se identifica la ciudad manualmente, se envía un link de formulario (Google Forms), los datos caen en una hoja de Google.
8. Los regresos (normalmente de madrugada) se agrupan y asignan a vehículo de forma manual, optimizando cantidad de vehículos.

## 2. Arquitectura objetivo (automatizada)

### 2.1 Canales de entrada (fase actual del MVP)

- WhatsApp texto
- WhatsApp notas de voz

**Explícitamente fuera de alcance en esta fase** (documentado como fase futura, cuando haya presupuesto):
- Llamadas por WhatsApp (requiere WhatsApp Business Calling API vía BSP — tiene costo)
- Llamadas por línea telefónica tradicional (requiere troncal SIP — tiene costo)

### 2.2 Zona "siempre activa" — VPS (HostGator o similar, costo fijo bajo)

- **Webhook + n8n**: recibe cada mensaje entrante de la WhatsApp Cloud API (integración directa con Meta, sin BSP intermediario, para evitar costo por mensaje), y orquesta el flujo completo.
- **Base de datos** (PostgreSQL): reservas, pax, hoteles, historial de conversación por número de teléfono.
- **Motor de agrupación**: algoritmo de clustering por ventana de tolerancia horaria (ver decisión 0002).

### 2.3 Zona "bajo demanda" — GPU serverless ($0 en reposo)

- **Modelo de IA** (ej. Qwen3.5-27B o similar, open-weight, Apache 2.0, cuantizado INT4, corre en una sola GPU de 24GB VRAM). Es el "cerebro" del agente: razona, hace function calling contra la base de datos, decide cuándo escalar.
- **Whisper (STT)**: transcribe las notas de voz entrantes.
- **TTS auto-hospedado** (Piper o Coqui TTS): genera la respuesta en audio cuando el pax escribió por nota de voz.

Se despliega en un proveedor de nube GPU especializado (RunPod Serverless, Modal, o similar) con escalado a cero — no en un VPS genérico, que normalmente no ofrece GPU (validado explícitamente con HostGator: no tiene esta opción en ningún plan).

### 2.4 Disparador de activación ("estación de bomberos")

- Disparador principal: el equipo genera el código QR para el aeropuerto → esa misma acción dispara el precalentamiento del endpoint GPU serverless.
- Disparador de respaldo: si un pax escribe sin que hubiera un QR generado por esa vía, su primer mensaje dispara el precalentamiento (con el costo de un arranque en frío más lento solo en ese caso).
- Apagado automático: configurado nativamente en el proveedor serverless tras un período de inactividad (ej. 60 minutos sin mensajes nuevos).

### 2.5 Escalamiento a equipo humano

Se activa cuando:
- El grupo de pax supera un umbral definido (a determinar).
- Hay equipaje o necesidades especiales fuera de lo estándar.
- El agente detecta tono hostil o frustración sostenida, o el pax pide explícitamente hablar con una persona.
- El idioma del pax no está cubierto por el equipo (ver decisión 0003: traducción asistida).

El panel del equipo humano debe mostrar el mensaje original y su traducción al español, y traducir automáticamente la respuesta del equipo de vuelta al idioma del pax.

## 3. Diagramas de referencia

Los diagramas visuales de este diseño (flujo end-to-end, arquitectura multicanal, lógica de activación GPU, y arquitectura consolidada) se generaron durante las sesiones de diseño. Se recomienda re-generarlos o exportarlos como imagen para incluirlos en este repositorio bajo `/docs/diagrams` en una siguiente iteración.

## 4. Pendientes de definición técnica

- Esquema detallado de base de datos (tablas y relaciones).
- Flujo detallado de n8n, nodo por nodo.
- Umbral exacto de "grupo grande" para escalamiento.
- Definición de si la "hora de salida requerida" por pax ya incluye buffer de seguridad o se calcula aparte.
- Regla de sub-división cuando un grupo agrupado por ventana de 20 min supera la capacidad del vehículo más grande disponible.
