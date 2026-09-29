# Migraciones

La estructura de la base **no se crea a mano**: cada cambio es un archivo numerado en [`db/migration`](../tree/main/db/migration) que Flyway aplica en orden. Así los dos computadores del equipo tienen exactamente la misma base.

| Versión | Qué hizo | Por qué |
| --- | --- | --- |
| V1 | Crea las 27 tablas, llaves, restricciones e índices | El modelo aprobado por el docente |
| V2 | Siembra catálogos, 10 ciudades del Valle de Aburrá, 18 razas, roles, 4 perfiles, 9 módulos del menú y la matriz de permisos | El sistema necesita datos base para funcionar |
| V3 | Desactiva la tarjeta de identidad | El registro exige ser mayor de 18 años |
| V4 | IDs automáticos en catálogos, columna `NIVEL` (1 a 3) y opción "Otro" | El match compara niveles, no nombres, y así un valor nuevo funciona sin tocar código |
| V5 | Descripciones en los catálogos predefinidos y más tipos de vivienda | Que el adoptante entienda cada opción (por ejemplo, pequeño = hasta 10 kg) |
| V6 | Nombres legibles (Pequeño, Habitación, Perro...) | Lo que ve el usuario en pantalla |
| V7 | Nombre separado en 4 partes, reglas de formato por tipo de documento y `CHECK` de formato en `USUARIOS` | Validaciones reales del registro, también desde la base |
| V8 | Nombre de perfil único sin importar mayúsculas | Los perfiles se pueden crear desde la aplicación |

## Reglas

- **Una migración aplicada no se edita nunca:** todo cambio va en un archivo nuevo.
- **Los datos no viajan entre computadores:** solo la estructura y los datos base. Los usuarios de prueba de cada uno se quedan en su base.
- Comando: `flyway -configFiles=db/flyway.conf migrate`
