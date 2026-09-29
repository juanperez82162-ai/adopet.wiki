# ADOPET

**Sistema de gestión, compatibilidad y seguimiento para la adopción de mascotas de la Fundación Bello Animal.**

| | |
| --- | --- |
| Institución | Politécnico Colombiano Jaime Isaza Cadavid |
| Curso | Proyecto Pedagógico Integrador (PPI) · periodo 2026-2 |
| Docente | José Ignacio Botero |
| Integrantes | Juan Sebastián Pérez Morales · Valeria Piedrahita Arbeláez |

## El problema

La fundación entrega mascotas en adopción, pero hoy no tiene cómo saber **qué animal le conviene a cada persona** ni **cómo le va a la mascota después de la entrega**. Una adopción mal emparejada termina, muchas veces, con el animal de vuelta en el albergue.

## Lo que hace ADOPET

- **Compatibilidad:** el adoptante responde un cuestionario y el sistema calcula qué mascotas encajan con su vivienda, su tiempo y su experiencia.
- **Proceso formal:** el staff formaliza la adopción con plazos controlados.
- **Seguimiento:** después de la entrega hay 3 meses de prueba con revisiones a los 3 días, 3 semanas y 3 meses (regla 3-3-3), calificadas con un semáforo.

## Tecnología

| Capa | Herramienta |
| --- | --- |
| Frontend | React + Vite |
| Backend | Node.js + Express |
| Base de datos | Oracle XE 21c en Docker |
| Conexión | node-oracledb, sin ORM |
| Sesión | JWT + bcryptjs |
| Migraciones | Flyway |
| Tareas programadas | node-cron |

Usa el menú de la derecha para recorrer el proyecto.
