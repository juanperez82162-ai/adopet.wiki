# Seguridad y accesos

El **rol** dice qué es la persona para la fundación y el **perfil** dice qué puede hacer. Cada usuario tiene un perfil y cada perfil pertenece a un rol.

| Rol (fijo) | Perfil | Qué puede hacer |
| --- | --- | --- |
| STAFF | Admin | Todo. Nunca pierde el acceso a Usuarios ni a Accesos |
| STAFF | Practicante | Opera (mascotas, solicitudes, seguimientos) pero no administra ni desactiva |
| ADOPTANTE | Adoptante | El perfil con el que nace toda cuenta registrada |
| ADOPTANTE | Vetado | Entra al sistema y solo ve el aviso de que su cuenta está vetada |

Los roles no se crean porque el código decide con ellos. Los perfiles sí: el Admin puede crear uno nuevo (por ejemplo, "Voluntario") y darle permisos desde la pantalla Accesos.

## Cómo se protege cada petición

```mermaid
sequenceDiagram
    participant P as Pantalla
    participant A as autenticar
    participant Z as autorizar
    participant B as Oracle
    P->>A: GET /api/usuarios + token
    A-->>P: 401 si no hay token o venció
    A->>Z: token válido
    Z->>B: ¿el perfil tiene permiso USUARIOS · CONSULTAR?
    B-->>Z: fila en PERFILES_OPCIONES
    Z-->>P: 403 si no tiene permiso
    Z->>P: 200 con los datos
```

- **Contraseñas:** se guardan con hash bcrypt, nunca en texto. Deben tener 8 caracteres o más, con letras, números y un carácter especial.
- **Token JWT de 8 horas:** lleva quién es la persona, **no sus permisos**. Los permisos se leen de la base en cada petición, así que un cambio de perfil o un veto aplica de inmediato.
- **Validaciones dobles:** el formulario avisa en vivo campo por campo (documento según su tipo, teléfono colombiano, mayoría de edad...), pero el backend vuelve a validar todo. Esconder un botón es comodidad; la seguridad real está en el servidor.
- **Mi perfil:** cada quien solo puede ver y editar lo suyo, porque el documento sale del token y no de lo que envía el navegador.
- **Reglas de administración:** un Admin no puede quitarse su propio perfil ni desactivarse, así el sistema nunca queda sin administrador.
- **Recuperar contraseña:** enlace de un solo uso que vence en 15 minutos, sin guardar nada en la base: se firma con el hash actual de la contraseña, así que al cambiarla el enlace deja de servir.
- **Login sin pistas:** el mismo mensaje para correo inexistente y contraseña errada, y el mismo tiempo de respuesta, para que nadie averigüe qué correos tienen cuenta.
