# Seguimiento y alertas

El sistema acompaña la adopción después de la entrega, con la **regla 3-3-3**: revisiones a los **3 días**, **3 semanas** y **3 meses**.

```mermaid
flowchart LR
    E["Entrega"] --> C1["Día 3"]
    C1 --> C2["Semana 3"]
    C2 --> C3["Mes 3"]
    C3 --> F["El staff<br/>cierra la adopción"]
```

## El checkpoint

- El adoptante responde **6 preguntas**, iguales en las tres etapas para ver la trayectoria: adaptación, alimentación, descanso, convivencia, salud y cómo se siente él con la adopción.
- Cada respuesta vale de 1 a 4 puntos. El promedio da el **semáforo**: verde (3 a 4), amarillo (2 a 2.99) o rojo (menos de 2).
- Algunas respuestas son **señales de alarma** (no come, hubo agresividad, problema de salud grave, quiere devolverla) y ponen el semáforo en rojo aunque el promedio sea bueno.
- Si quiere, el adoptante pide que la fundación lo contacte.
- Tiene **7 días** para responder. Pasado ese plazo, el seguimiento queda como no atendido.
- El adoptante **no ve su calificación ni su semáforo**: es evaluación interna del staff.
- Las preguntas, los puntajes y los rangos del semáforo están en la base de datos: ajustarlos no obliga a modificar el programa.

## Alertas automáticas

**Al staff, como equipo** (si alguien marca un aviso como leído, queda leído para todos):

- Un seguimiento resultó en **rojo**.
- Un adoptante **pidió que lo contacten**.
- Un seguimiento **no fue respondido** a tiempo.
- Un trámite **está por vencer** (3 días o menos).
- Se **cumplió el periodo de prueba** y espera confirmación.
- Un adoptante respondió un seguimiento.

**Al adoptante, en su bandeja personal:**

- Su solicitud fue formalizada o cerrada.
- Comenzó su periodo de prueba.
- **Ya puede responder un seguimiento**, con su fecha límite.
- Su adopción fue confirmada.

Los avisos por tiempo los genera una tarea programada que corre **cada hora**, y no repite un aviso que ya existe. El menú muestra un contador rojo con los avisos sin leer.

## Panel del staff

El Inicio del staff muestra, en vivo, las mascotas por estado, los trámites en curso y cuántos vencen pronto, y cuántas adopciones están en rojo, amarillo, verde o sin respuesta. La notificación avisa que algo cambió; el panel muestra cómo está todo ahora. El adoptante no ve estos bloques.
