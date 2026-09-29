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
    MASCOTAS |o--o{ SOLICITUDES_ADOPCION : "se adopta en"
    SOLICITUDES_ADOPCION ||--o{ SEGUIMIENTOS : "se revisa en"
    SOLICITUDES_ADOPCION ||--o{ NOTIFICACIONES : genera
```

*El diagrama muestra las tablas principales; los 16 catálogos (ciudades, tamaños, estados...) cuelgan de ellas.*

**Decisiones clave:**

- **El documento es la llave de USUARIOS:** Oracle impide que una persona se registre dos veces.
- **La especie sale de la raza:** es imposible registrar un gato de raza bulldog.
- **Cuestionario y proceso son la misma solicitud:** dos etapas de lo mismo, no dos tablas.
- **Todo lo que tiene opciones va a un catálogo** y **nada se borra:** se desactiva.
- **La base cambia solo por migraciones** numeradas (hoy V1 a V8), iguales en los dos computadores del equipo.
