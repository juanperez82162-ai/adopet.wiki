# Seguridad y accesos

El **rol** dice qué es la persona para la fundación y el **perfil**, qué puede hacer.

| Rol | Perfil | Puede |
| --- | --- | --- |
| Staff | Admin | Todo |
| Staff | Practicante | Operar, sin administrar |
| Adoptante | Adoptante | Adoptar y hacer seguimiento |
| Adoptante | Vetado | Solo ver que su cuenta está vetada |

- **Permisos desde la base:** en cada petición se revisa si el perfil puede ver, crear, modificar o eliminar en ese módulo. Un cambio aplica de inmediato.
- **Contraseñas cifradas** (bcrypt) y sesión con token de 8 horas.
- **Doble validación:** el formulario avisa en vivo, y el servidor vuelve a validar todo.
- **El sistema nunca queda sin administrador:** un Admin no puede quitarse su propio perfil ni desactivarse.
