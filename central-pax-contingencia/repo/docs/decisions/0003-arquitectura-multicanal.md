# 0003 — Multicanal, multilenguaje y modalidad de respuesta

## Contexto
Los pax que atiende la operación no son solo hispanohablantes (se confirmó: español, inglés, italiano, francés como los más frecuentes). Además, el equipo humano actual casi no tiene cobertura de otros idiomas.

## Decisiones

### Multilenguaje
- El agente de IA detecta y responde en el idioma del pax de forma nativa, sin lógica de detección separada.
- El idioma detectado se persiste en el estado de la conversación (por número de teléfono).
- **Escalamiento humano**: dado que el equipo casi no habla otros idiomas, el panel de escalamiento debe incluir traducción asistida en ambas direcciones (mensaje del pax traducido al español para el humano; respuesta del humano traducida de vuelta al idioma del pax). Esto es una pieza obligatoria, no opcional, dada la brecha de idiomas confirmada en el equipo.

### Modalidad de respuesta
- Regla: la modalidad de salida = modalidad del último mensaje entrante del pax. Si escribió texto, se responde texto. Si mandó nota de voz, se responde con nota de voz (vía TTS auto-hospedado).
- Esta regla aplica únicamente a los canales en alcance actual (texto y notas de voz de WhatsApp). No aplica a llamadas, que están fuera de alcance por ahora (ver ADR 0001).

### Canales
- En alcance actual: WhatsApp texto, WhatsApp notas de voz.
- Fuera de alcance actual (fase futura, con presupuesto): llamadas por WhatsApp, llamadas por línea telefónica directa.

## Cumplimiento a revisar
La política de IA de Meta (2026) distingue entre bots de propósito general (restringidos) y bots de propósito específico (permitidos). Este agente es exclusivamente transaccional (gestión de reservas de traslado) y nunca se usa para prospección o contacto en frío — esto lo posiciona en la categoría permitida, pero debe revisarse contra la política vigente de Meta antes del lanzamiento.
