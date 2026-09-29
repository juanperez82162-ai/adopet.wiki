# Arquitectura

Toda petición recorre el mismo camino: la pantalla pide algo a la API, la API pasa por 4 capas y **solo la última habla con Oracle**.

```mermaid
flowchart LR
    U["Pantalla<br/>React"] --> C["cliente.js<br/>(token JWT)"]
    C -->|"HTTP /api/..."| M["Middlewares<br/>autenticar · autorizar"]
    subgraph Backend["Backend · Express · un módulo por carpeta"]
        M --> R["routes<br/>direcciones y permisos"]
        R --> K["controller<br/>recibe y responde"]
        K --> S["service<br/>reglas de negocio"]
        S --> P["repository<br/>SQL"]
    end
    P --> O[("Oracle XE<br/>en Docker")]
```

## Reglas de dependencia

- El **SQL** vive solo en los `.repository.js`; las **reglas de negocio**, solo en los `.service.js`.
- Un servicio puede llamar a otro servicio, pero **nunca** al repository de otro módulo.
- `process.env` se lee solo en `config/env.js`.
- Todas las respuestas tienen el mismo formato:

```json
{ "ok": true, "datos": { } }
{ "ok": false, "error": { "codigo": "CORREO_REGISTRADO", "mensaje": "...", "detalles": { "correo": "..." } } }
```

## Organización del repositorio

```text
ADOPET/
├── db/migration/          migraciones de Flyway (V1 a V8)
├── backend/src/
│   ├── config/            env.js, database.js
│   ├── middlewares/       autenticar, autorizar, manejarErrores
│   ├── utils/             respuesta, errores, correo, perfiles
│   └── modules/
│       ├── auth/          registro, login, menú, recuperar contraseña
│       ├── catalogos/     catálogos y razas
│       ├── usuarios/      Mi perfil y administración de usuarios
│       └── accesos/       matriz de permisos y perfiles
└── frontend/src/
    ├── api/cliente.js     único archivo que conoce la URL del backend
    ├── rutas/             qué pantalla va en cada dirección
    ├── componentes/       plantilla, menú, campos reutilizables
    └── features/          una carpeta por módulo, igual que el backend
```

**El menú no está escrito en el frontend:** se arma desde la base de datos según el perfil de quien inicia sesión.
