# Modelo de datos

**27 tablas** aprobadas por el docente: 11 operativas y 16 catálogos. Solo relaciones de **1 a muchos**.

```mermaid
erDiagram
    ROLES ||--o{ PERFILES : agrupa
    PERFILES ||--o{ USUARIOS : "asignado a"
    USUARIOS ||--o{ SOLICITUDES_ADOPCION : solicita
    ESPECIES ||--o{ RAZAS : agrupa
    RAZAS ||--o{ MASCOTAS : "es de"
    MASCOTAS ||--o{ FOTOS_MASCOTAS : tiene
    MASCOTAS ||--o{ SOLICITUDES_ADOPCION : "se adopta en"
    SOLICITUDES_ADOPCION ||--o{ SEGUIMIENTOS : "se revisa en"
    SEGUIMIENTOS ||--o{ RESPUESTAS_SEGUIMIENTO : contiene
    SOLICITUDES_ADOPCION ||--o{ NOTIFICACIONES : genera
```

*El diagrama muestra las tablas principales; los 16 catálogos (ciudades, tamaños, estados...) cuelgan de ellas.*

**Decisiones clave:**

- **El documento es la llave de USUARIOS:** Oracle impide que una persona se registre dos veces.
- **La especie sale de la raza:** es imposible registrar un gato de raza bulldog.
- **Solicitud y proceso son la misma tabla:** dos etapas de lo mismo, no dos tablas. Toda solicitud nace con su mascota y el cuestionario es opcional, pero completo si se diligencia.
- **El ciclo de vida lo controla la base:** no se puede llegar a "en prueba" sin entrega, ni a "fallida" sin motivo, ni cerrar una adopción sin dejar quién y cuándo. Son restricciones de Oracle, no código.
- **Un adoptante no puede tener dos trámites vigentes, ni una mascota estar comprometida en dos:** lo garantizan índices únicos condicionales, sin triggers.
- **El formulario de seguimiento vive en la base:** preguntas, puntajes y rangos del semáforo son datos.
- **Lo derivable no se guarda:** el estado de un seguimiento, el fin del periodo de prueba o la edad actual de la mascota se calculan.
- **Todo lo que tiene opciones va a un catálogo** y **nada se borra:** se desactiva.
- **La base cambia solo por migraciones** numeradas (hoy V1 a V16), iguales en los dos computadores del equipo.
