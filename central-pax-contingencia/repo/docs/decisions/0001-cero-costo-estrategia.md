# 0001 — Estrategia de cero costo

## Contexto
La premisa del proyecto es no pagar por plataformas o software de terceros (SaaS, BSPs, chatbot builders). Sí se acepta costo de infraestructura propia (VPS, GPU rentada), entendiendo que estos no son "aplicaciones de terceros" sino infraestructura base.

## Restricciones identificadas que NO se pueden eliminar con desarrollo propio
- WhatsApp Cloud API: es la única puerta oficial de Meta para automatizar WhatsApp a escala. No cobra licencia, pero cobra por conversación fuera de la ventana de servicio de 24h con mensajes de plantilla.
- Llamadas de WhatsApp: requieren un BSP autorizado por Meta (Twilio, Infobip, etc.) — no existe alternativa de código propio. Por esto se excluyeron del alcance actual.
- Llamadas por línea tradicional: requieren troncal SIP de un operador telefónico — costo por minuto inevitable.

## Decisión
- Integración directa con WhatsApp Cloud API (sin BSP intermediario), aprovechando que en este caso de uso el pax siempre escribe primero, lo cual abre una ventana de servicio gratuita de 24h para respuestas no-plantilla.
- Todo el resto del stack (backend, orquestación, base de datos, modelo de IA, STT, TTS) se auto-hospeda con componentes open source, sin licencias.
- Se excluyen del alcance actual los canales de llamada (WhatsApp Calling y línea directa), documentados como fase futura cuando haya presupuesto.

## Riesgo a gestionar activamente
La ventana de servicio de 24h se cuenta desde el último mensaje del pax. Si la confirmación final de un traslado (tras la agrupación de madrugada) tarda más de 24h desde el último mensaje del pax, se rompería la gratuidad. Mitigación: el sistema debe generar una interacción de seguimiento antes de que la ventana se cierre, si la confirmación aún no está lista.
