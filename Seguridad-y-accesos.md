# Seguridad y accesos

El **rol** dice qué es la persona para la fundación y el **perfil**, qué puede hacer.

| Rol | Perfil | Puede |
| --- | --- | --- |
| Staff | Admin | Todo |
| Staff | Practicante | Operar, sin administrar |
| Adoptante | Adoptante | Adoptar y hacer seguimiento |
| Adoptante | Vetado | Solo ver que su cuenta está vetada |

- **Permisos desde la base:** en cada petición se revisa si el perfil puede ver, crear, modificar o eliminar en ese módulo. Un cambio aplica de inmediato.
- **Cada quien ve solo lo suyo:** el adoptante solo accede a sus solicitudes, a sus seguimientos y a sus avisos. El panel del staff exige permiso de modificar, así que el adoptante nunca ve las cifras internas de la fundación.
- **Nadie es juez y parte:** un miembro del staff puede adoptar, pero no puede formalizar ni cerrar su propia solicitud. Lo impide la base de datos.
- **Contraseñas cifradas** (bcrypt) y sesión con token de 8 horas.
- **Doble validación:** el formulario avisa en vivo, y el servidor vuelve a validar todo.
- **El sistema nunca queda sin administrador:** un Admin no puede quitarse su propio perfil ni desactivarse.
- **Límite de intentos:** tras 10 intentos fallidos de inicio de sesión en 15 minutos, el sistema bloquea esa conexión por un rato. Lo mismo al pedir o usar enlaces de recuperación de contraseña. Así se frena a quien intenta adivinar contraseñas.
- **Cabeceras de seguridad y CORS:** el servidor envía cabeceras que protegen al navegador (helmet) y solo acepta peticiones del frontend de ADOPET.
- **Fotos de mascotas como archivos:** se guarda solo la ruta en la base, el servidor revisa que el archivo sea realmente una imagen y su tamaño.
