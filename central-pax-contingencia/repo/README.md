# Central PAX Contingencia

Sistema autónomo de reserva de traslados de regreso al aeropuerto para pasajeros (pax) derivados por operadores de contingencia de aerolíneas, apoyado por un agente de IA y con escalamiento a equipo humano cuando es necesario.

## Contexto operativo

El servicio se activa cuando un operador de contingencia de una aerolínea reporta una situación (cancelación, overbooking, IRROPS) y solicita apoyo para trasladar pax desde el aeropuerto hacia hoteles/residencias, y posteriormente de regreso al aeropuerto. Operamos en 9 ciudades de Colombia.

Los pax llegan al sistema escaneando un código QR entregado en el counter de la aerolínea, y a partir de ahí interactúan por WhatsApp con un agente de IA que gestiona su reserva de regreso.

## Estructura del repositorio

```
/docs
  architecture.md          → Arquitectura consolidada del sistema
  /decisions               → Registro de decisiones de diseño (ADR)
/n8n-workflows              → Flujos de orquestación exportados (JSON)
/db                          → Esquema de base de datos
```

## Principios de diseño no negociables

1. **Cero costo de licencias/SaaS de terceros.** Se acepta costo de infraestructura propia (VPS, GPU rentada), pero no suscripciones a plataformas de terceros.
2. **El agente siempre es reactivo, nunca de prospección.** Solo gestiona reservas de traslado; nunca contacta pax o clientes en frío.
3. **Multilenguaje.** El agente debe responder en el idioma del pax (mínimo: español, inglés, italiano, francés).
4. **Modalidad de respuesta = modalidad de entrada.** Si el pax escribe texto, se responde texto; si manda audio, se responde audio.
5. **Escalamiento humano con red de seguridad.** Casos complejos, grupos grandes, tono hostil, o idioma no cubierto se transfieren a un humano con todo el contexto de la conversación.

## Estado actual

En fase de diseño de arquitectura. Ver `/docs/architecture.md` para el detalle completo y `/docs/decisions` para el porqué de cada decisión clave.
