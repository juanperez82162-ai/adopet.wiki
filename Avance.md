# Avance

Los **9 módulos del sistema están terminados** de punta a punta (pantallas, servidor y base de datos) y probados con un adoptante y un staff recorriendo todo el flujo, desde la solicitud hasta el cierre de la adopción. Queda la última fase: triggers y tabla de errores.

| Módulo | Estado |
| --- | --- |
| Autenticación (registro, login, recuperar contraseña) | Terminado |
| Catálogos | Terminado |
| Usuarios y Mi perfil | Terminado |
| Accesos (permisos y perfiles) | Terminado |
| Mascotas (catálogo, fotos y ciclo de vida en el albergue) | Terminado |
| Solicitudes y match | Terminado |
| Proceso formal (formalizar, entregar, cancelar, vencer) | Terminado |
| Seguimientos y semáforo | Terminado |
| Cierre del periodo de prueba | Terminado |
| Notificaciones y alertas | Terminado |
| Inicio con panel del staff | Terminado |
| Triggers y tabla de errores | Pendiente |

## Calidad

- **220 pruebas automáticas** de las reglas de negocio.
- **Revisión automática en GitHub** (lint, build y pruebas) antes de aceptar cada cambio en la rama principal.
- **Seguridad:** límite de intentos, cabeceras de seguridad y CORS restringido.
- **16 migraciones** de base de datos, aplicadas igual en los dos computadores del equipo.

La aplicación se muestra funcionando en vivo durante la sustentación.
