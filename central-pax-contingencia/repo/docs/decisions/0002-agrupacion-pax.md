# 0002 — Algoritmo de agrupación de pax para traslados de regreso

## Contexto
Los regresos al aeropuerto ocurren mayormente de madrugada. Hoy la agrupación de pax por hotel y horario se hace manualmente en una hoja de cálculo, buscando optimizar la cantidad de vehículos necesarios.

## Regla de negocio confirmada
- La agrupación **no es por proximidad geográfica general**, sino por ventana de tolerancia horaria **dentro del mismo hotel exacto** (no aplica entre hoteles distintos, aunque estén cerca).
- Ventana de tolerancia: 20 minutos.
- Hora consolidada del grupo: **punto medio del rango** (mínimo y máximo de horas requeridas dentro del grupo).

## Algoritmo (clustering secuencial de una pasada)

```
para cada hotel (bucket independiente):
    ordenar solicitudes por hora requerida ascendente
    grupo_actual = []
    para cada solicitud r (en orden):
        si grupo_actual está vacío:
            agregar r a grupo_actual
        si no:
            min_hora = hora mínima del grupo_actual
            si (r.hora - min_hora) <= 20 minutos:
                agregar r a grupo_actual
            si no:
                cerrar grupo_actual
                grupo_actual = [r]
    cerrar el último grupo_actual

para cada grupo cerrado:
    hora_consolidada = punto_medio(min, max) redondeado al múltiplo de 5 hacia abajo
    vehículo = f(total_pax_grupo, total_equipaje_grupo)  # ver matriz de capacidad
```

## Caso límite conocido
El algoritmo ancla en el primer elemento que abre la ventana (greedy, una sola pasada). Esto puede dejar fuera de un grupo a una solicitud que está cerca de la última del grupo pero lejos de la primera (ej. 06:50, 07:05, 07:15 → el grupo cierra en [06:50, 07:05] y 07:15 queda solo, aunque esté a 10 min de 07:05). Es un comportamiento aceptado por ser simple y predecible, no es el óptimo global de minimización de vehículos.

## Pendiente de definir
- Qué pasa si un grupo dentro de la ventana supera la capacidad del vehículo más grande disponible (¿se divide automático o se escala a humano?).
- Si la "hora requerida" ya incluye buffer de seguridad (traslado + check-in) o se calcula aparte del punto medio.
