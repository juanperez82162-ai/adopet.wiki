# Flujo de adopción

La adopción no termina con la entrega: empieza un **periodo de prueba de 3 meses**.

```mermaid
flowchart LR
    A["1. Solicitud<br/>con o sin cuestionario"] --> B["2. Visita<br/>(por WhatsApp)"]
    B --> C["3. Formalización<br/>15 días"]
    C --> D["4. Entrega<br/>prueba de 3 meses"]
    D --> E["5. Cierre<br/>adopción confirmada"]
```

- **La solicitud nace ligada a una mascota.** El adoptante la pide directo desde el catálogo o responde primero el cuestionario, que le recomienda las mascotas que mejor encajan. Pedirla no reserva la mascota: solo la formalización del staff la compromete.
- **La visita ocurre por WhatsApp** y no se registra en el sistema.
- **Formalización:** el staff pasa la solicitud a trámite activo, con 15 días para concretarla (se pueden extender). Si el plazo se cumple, el sistema la vence solo.
- **Entrega:** abre el periodo de prueba y el sistema agenda los tres seguimientos.
- **Cierre:** cumplidos los 3 meses, el staff confirma la adopción tras revisar los seguimientos, o registra que la mascota volvió al albergue.
- Una solicitud cerrada **nunca se reactiva**: si vence, se cancela o fracasa, se empieza de cero.

## El match

El adoptante elige la especie y el sistema compara su cuestionario con cada mascota adoptable de esa especie.

**Se descarta** la mascota cuando hay niños en el hogar y ella no es compatible con niños, o cuando tiene necesidades especiales que el adoptante no está dispuesto a atender.

**Las demás se puntúan de 0 a 100:**

| El adoptante declara | Se compara con | Peso |
| --- | --- | --- |
| Tipo de vivienda y espacio exterior | Tamaño de la mascota | 35 % |
| Tiempo disponible | Energía de la mascota | 35 % |
| Otras mascotas en el hogar | Compatibilidad de la mascota con otras | 20 % |
| Experiencia previa | Si la mascota es grande o muy activa | 10 % |

Se recomiendan las tres mejores, a partir del **60 %** de compatibilidad. Se comparan **niveles** de los catálogos y no nombres, así que agregar un tipo de vivienda nuevo no obliga a tocar el código.
