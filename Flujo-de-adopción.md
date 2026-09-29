# Flujo de adopción

La adopción pasa por 5 pasos; la entrega **no** cierra el proceso, abre un periodo de prueba.

```mermaid
flowchart LR
    A["1. Cuestionario<br/>nace la SOLICITUD<br/>y se calcula el match"] --> B["2. Interés y visita<br/>por WhatsApp<br/>(fuera del sistema)"]
    B --> C["3. Formalización<br/>el staff asocia la mascota<br/>estado ACTIVO · 15 días"]
    C --> D["4. Entrega<br/>periodo de prueba<br/>3 meses · regla 3-3-3"]
    D --> E["5. Confirmación<br/>el staff revisa<br/>los checkpoints"]
    C -. "vence o se cancela" .-> X["Cerrada<br/>(nunca se reactiva)"]
    D -. "fracasa" .-> X
```

1. **Cuestionario y match.** El adoptante responde sobre su vivienda, su tiempo disponible, su experiencia y si tiene niños u otras mascotas. Ahí nace la solicitud en estado `SOLICITUD` y el sistema calcula su compatibilidad con cada mascota.
2. **Interés y visita.** Ocurren por WhatsApp y **no se registran**: varias personas pueden interesarse por la misma mascota.
3. **Formalización.** Cuando la persona confirma, el staff toma esa misma solicitud, le asocia la mascota y la pasa a `ACTIVO`. Hay 15 días para concretarla.
4. **Entrega y prueba.** Durante 3 meses el adoptante responde checkpoints a los 3 días, 3 semanas y 3 meses. Cada uno se califica con un **semáforo** (verde, amarillo o rojo).
5. **Confirmación.** El staff cierra la adopción a mano tras revisar los checkpoints.

> Una solicitud cerrada nunca se reactiva: si venció o se canceló, se empieza de cero.

## Cómo se calcula la compatibilidad

| Criterio | Peso | Se cruza con |
| --- | --- | --- |
| Tiempo disponible del adoptante | 40 % | Nivel de energía de la mascota |
| Experiencia previa | 35 % | — |
| Tipo de vivienda | 25 % | Tamaño de la mascota |

Antes de puntuar se aplican **filtros excluyentes**: especie buscada, niños en el hogar y otras mascotas. El umbral para recomendar una mascota es 60 % y se configura sin tocar el código.
