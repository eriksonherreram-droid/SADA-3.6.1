# SADA Analytics — Plataforma de Análisis Académico Integral

**Versión:** v3.6.1 (interna) / v29 (interfaz)
**Idioma:** Español
**Tipo de proyecto:** Prototipo web funcional en un solo archivo HTML

SADA es una plataforma web pensada para instituciones educativas que permite gestionar usuarios, cursos, notas, observaciones, análisis de desempeño y orientación vocacional, con distintos niveles de acceso según el rol del usuario (administrador, docente, estudiante o padre de familia).

Todo el sistema corre en el navegador: no requiere servidor, base de datos externa ni instalación. Los datos se guardan en el `localStorage` del navegador.

## Características principales

- **Login y registro de usuarios**, con política de contraseñas seguras, bloqueo por intentos fallidos y recuperación de contraseña mediante pregunta de seguridad.
- **Gestión de instituciones**, con alta, listado y eliminación (solo administrador).
- **Gestión de usuarios**, con aprobación de cuentas nuevas y control de roles.
- **Gestión de cursos y matrículas**, con asignación automática de estudiantes.
- **Registro de notas** por curso y evaluación, con permisos según el rol.
- **Observaciones docentes** sobre el desempeño de los estudiantes.
- **Análisis automático de rendimiento**: promedio, tendencia (ascendente / descendente / estable) y nivel de riesgo de deserción.
- **Reportes oficiales** y **orientación vocacional** con recomendaciones según el desempeño.
- **Panel de seguridad**: bitácora de accesos, bloqueo y desbloqueo de cuentas.
- **Modo día / noche** (tema claro y oscuro).

## Roles de usuario

| Rol | Accesos principales |
|---|---|
| Administrador | Dashboard, instituciones, usuarios, cursos, notas, observaciones, análisis, reportes, orientación, integraciones y seguridad |
| Docente | Dashboard, alumnos, sus cursos, notas, observaciones, análisis y orientación |
| Estudiante | Dashboard, sus cursos, sus notas, observaciones de sus docentes, su análisis y orientación vocacional |
| Padre de familia | Dashboard, cursos del alumno a su cargo, notas, observaciones, análisis y orientación |

## Cómo usarlo

1. Descarga el archivo `SADA_Professional_v3_6_1.html`.
2. Ábrelo directamente en tu navegador (doble clic o "Abrir con" tu navegador favorito).
3. Inicia sesión con alguno de los usuarios de prueba (ver abajo) o regístrate como estudiante nuevo.

No necesitas instalar nada más: no hay dependencias externas, servidor ni build.

## Usuarios de prueba

> Estos usuarios vienen precargados de fábrica solo para fines de demostración.

| Rol | Correo | Contraseña |
|---|---|---|
| Administrador | admin@sada.edu.pe | Admin123 |
| Docente | juan.garcia@escuela.edu.pe | Pass123 |
| Padre de familia | maria.lopez@familia.com.pe | Pass123 |
| Estudiante | carlos@escuela.edu.pe | Pass123 |
| Estudiante | ana.torres@escuela.edu.pe | Pass123 |
| Docente | pedro.rojas@escuela.edu.pe | Pass123 |

## Tecnologías utilizadas

- HTML5, CSS3 y JavaScript puro (sin frameworks ni librerías externas).
- Persistencia de datos mediante `localStorage` del navegador.

## Almacenamiento de datos

Toda la información (usuarios, cursos, notas, observaciones, etc.) se guarda localmente en el navegador mediante `localStorage`. Esto significa que:

- Los datos no se comparten entre distintos navegadores o dispositivos.
- Si limpias el caché o los datos del sitio, la información se perderá y se restaurará a los valores de fábrica.
- No hay conexión a ningún servidor ni base de datos externa.

## Estado del proyecto

Este es un **prototipo funcional** pensado para fines de demostración, práctica o portafolio. No está optimizado para producción ni para el manejo de datos sensibles reales de instituciones educativas.

## Licencia

Este proyecto se comparte con fines educativos y de demostración. Puedes adaptarlo libremente a tus necesidades.
