# Arquitectura

Cada petición pasa por **4 capas**, y solo la última habla con la base de datos.

```mermaid
flowchart LR
    U["Pantalla<br/>React"] -->|"petición + token"| R["routes<br/>¿tiene permiso?"]
    R --> K["controller<br/>recibe y responde"]
    K --> S["service<br/>reglas de negocio"]
    S --> P["repository<br/>SQL"]
    P --> O[("Oracle")]
```

- **Organizado por módulos:** auth, catálogos, usuarios, accesos... cada uno con sus 4 archivos en el backend y su carpeta en el frontend.
- **El SQL solo vive en el repository** y las reglas solo en el service: así cada cosa se cambia en un solo lugar.
- **El menú no está escrito en el código:** se arma desde la base según el perfil de quien entra.
- **Conexión a la base en un solo lugar:** cada consulta pide prestada una conexión y el sistema la devuelve siempre, aunque algo falle. Cuando varias escrituras deben guardarse juntas (como los permisos de un perfil), van en una **transacción**: o se guarda todo o nada.
- **Plantilla para módulos nuevos:** un módulo de ejemplo completo, con sus 4 capas y su pantalla, que se copia para empezar cada módulo con la misma estructura.
- **Pruebas automáticas:** 34 pruebas revisan las reglas de negocio (quién puede entrar, qué se puede desactivar, validaciones del registro) sin necesitar la base de datos. GitHub las corre solo antes de aceptar cualquier cambio.
