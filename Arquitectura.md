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
