# Modelo de datos

El modelo tiene **27 tablas** (11 operativas y 16 catálogos), revisadas y aprobadas por el docente. Solo hay relaciones **1 a muchos**: ninguna 1 a 1 y ninguna muchos a muchos sin resolver.

```mermaid
erDiagram
    ROLES ||--o{ PERFILES : "agrupa"
    PERFILES ||--o{ USUARIOS : "asignado a"
    PERFILES ||--o{ PERFILES_OPCIONES : "tiene permisos"
    OPCIONES_MENU ||--o{ PERFILES_OPCIONES : "se permite en"
    TIPOS_DOCUMENTO ||--o{ USUARIOS : "identifica"
    CIUDADES ||--o{ USUARIOS : "reside en"

    ESPECIES ||--o{ RAZAS : "agrupa"
    RAZAS ||--o{ MASCOTAS : "es de"
    TAMANIOS ||--o{ MASCOTAS : "mide"
    SEXOS ||--o{ MASCOTAS : "es"
    NIVELES_ENERGIA ||--o{ MASCOTAS : "tiene"
    ESTADOS_MASCOTA ||--o{ MASCOTAS : "está en"
    MASCOTAS ||--o{ FOTOS_MASCOTAS : "tiene"

    USUARIOS ||--o{ SOLICITUDES_ADOPCION : "solicita / gestiona"
    MASCOTAS |o--o{ SOLICITUDES_ADOPCION : "se adopta en"
    TIPOS_VIVIENDA ||--o{ SOLICITUDES_ADOPCION : "vive en"
    TIEMPOS_DISPONIBLES ||--o{ SOLICITUDES_ADOPCION : "dispone de"
    ESTADOS_PROCESO ||--o{ SOLICITUDES_ADOPCION : "está en"

    SOLICITUDES_ADOPCION ||--o{ SEGUIMIENTOS : "se revisa en"
    ETAPAS_SEGUIMIENTO ||--o{ SEGUIMIENTOS : "momento"
    SEMAFOROS |o--o{ SEGUIMIENTOS : "califica"
    SEGUIMIENTOS ||--o{ RESPUESTAS_SEGUIMIENTO : "contiene"
    PREGUNTAS_CHECKPOINT ||--o{ OPCIONES_CHECKPOINT : "ofrece"
    PREGUNTAS_CHECKPOINT ||--o{ RESPUESTAS_SEGUIMIENTO : "se responde en"
    OPCIONES_CHECKPOINT ||--o{ RESPUESTAS_SEGUIMIENTO : "elegida en"

    SOLICITUDES_ADOPCION ||--o{ NOTIFICACIONES : "genera"
    TIPOS_NOTIFICACION ||--o{ NOTIFICACIONES : "clasifica"
    USUARIOS |o--o{ NOTIFICACIONES : "recibe"
```

| Grupo | Tablas |
| --- | --- |
| Acceso y menú (5) | ROLES, PERFILES, OPCIONES_MENU, PERFILES_OPCIONES, USUARIOS |
| Mascotas (2) | MASCOTAS, FOTOS_MASCOTAS |
| Adopción y seguimiento (4) | SOLICITUDES_ADOPCION, SEGUIMIENTOS, RESPUESTAS_SEGUIMIENTO, NOTIFICACIONES |
| Catálogos (16) | ESTADOS_MASCOTA, ESTADOS_PROCESO, ETAPAS_SEGUIMIENTO, SEMAFOROS, PREGUNTAS_CHECKPOINT, OPCIONES_CHECKPOINT, TIPOS_NOTIFICACION, ESPECIES, RAZAS, TAMANIOS, SEXOS, NIVELES_ENERGIA, TIPOS_DOCUMENTO, CIUDADES, TIPOS_VIVIENDA, TIEMPOS_DISPONIBLES |

## Decisiones de diseño

- **Criterio de catálogo:** si un campo tiene más de una opción, va a una tabla; si es un sí/no, se queda como `CHAR(1)` con `CHECK ('S','N')`.
- **`USUARIOS` usa el documento como llave primaria**, por indicación del docente. Adoptantes y staff comparten la tabla: la antigua `ADOPTANTES` era una relación 1 a 1 y se unificó.
- **El cuestionario y el proceso formal son la misma fila** de `SOLICITUDES_ADOPCION`: son dos etapas de la misma solicitud, no dos entidades.
- **La especie no se guarda en `MASCOTAS`:** sale de la raza. Así es imposible registrar un gato de raza bulldog.
- **Los permisos se unificaron en `PERFILES_OPCIONES`:** que exista la fila perfil-módulo es el permiso de ver; las columnas `CREAR`, `MODIFICAR` y `ELIMINAR` son las acciones.
- **El checkpoint vive en la base:** preguntas, opciones, puntajes y rangos del semáforo son datos. Agregar una pregunta es un `INSERT`, no un cambio de código.
- **Nada se borra:** todo se desactiva con `ACTIVO = 'N'` y ninguna relación lleva `ON DELETE CASCADE`.
- **Lo que la base puede controlar, lo controla la base:** `CHECK`, `UNIQUE`, índices únicos condicionales (por ejemplo, una mascota no puede estar en dos adopciones vigentes a la vez) y llaves foráneas compuestas.
