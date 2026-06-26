# ACTA DE CONSTITUCIÓN DEL PROYECTO (PROJECT CHARTER)

## PROYECTO-HORARIO
### Sistema de Gestión y Generación de Horarios Académicos

---

## Información General

| Campo | Información |
|--------|-------------|
| Proyecto | PROYECTO-HORARIO |
| Código del Proyecto | PFA-TP2-2026-02 |
| Tipo de Proyecto | Desarrollo de Software Web |
| Curso | Taller de Proyectos II |
| Carrera | Ingeniería de Sistemas e Informática |
| Institución | Universidad Continental |
| Metodología | Gestión Adaptativa basada en PMBOK |
| Modalidad | Desarrollo Iterativo e Incremental |
| Repositorio | PROYECTO-HORARIO |
| Versión | 1.0 |
| Estado | Aprobado |
| Fecha | Junio 2026 |

---

# Historial de Versiones

| Versión | Fecha | Responsable | Descripción |
|----------|--------|-------------|-------------|
|0.1|Inicio del proyecto|Project Manager|Creación del Acta de Constitución|
|0.5|Planificación|Equipo de Desarrollo|Actualización del alcance y objetivos|
|1.0|Junio 2026|Project Manager|Versión final aprobada|

---

# 1. Propósito del Proyecto

El proyecto **PROYECTO-HORARIO** surge como respuesta a la necesidad de optimizar el proceso de planificación académica mediante una solución informática que automatice la generación y administración de horarios.

Actualmente, la elaboración manual de horarios demanda una gran cantidad de tiempo y presenta múltiples inconvenientes, como conflictos entre docentes, asignación duplicada de aulas, cruces de horarios y dificultades para realizar modificaciones posteriores.

El sistema permitirá centralizar la información académica y mejorar significativamente la eficiencia administrativa.

---

# 2. Justificación

La planificación manual de horarios representa uno de los procesos administrativos más complejos dentro de una institución educativa.

La automatización permitirá:

Reducir errores humanos.
Optimizar el tiempo de elaboración de horarios.
Evitar conflictos de asignación.
Centralizar la información académica.
Facilitar futuras modificaciones.
Mejorar la calidad del servicio académico.

---

# 3. Objetivo General

Desarrollar un sistema web para la gestión y generación de horarios académicos que permita optimizar la planificación institucional mediante la automatización del proceso de asignación de docentes, cursos, aulas y horarios.

---

# 4. Objetivos Específicos

Automatizar la generación de horarios académicos.
Gestionar usuarios y permisos del sistema.
Administrar docentes.
Gestionar cursos.
Gestionar aulas.
Administrar horarios académicos.
Garantizar la integridad de la información.
Facilitar el mantenimiento y evolución del sistema.

---

# 5. Descripción del Producto

El producto final corresponde a una aplicación web desarrollada bajo arquitectura cliente-servidor que permite administrar toda la información necesaria para la planificación académica.

El sistema incorpora módulos para:

Autenticación.
Gestión de usuarios.
Gestión de docentes.
Gestión de cursos.
Gestión de aulas.
Gestión de horarios.
Administración del sistema.
Persistencia de datos mediante PostgreSQL.
API REST.

---

# 6. Alcance del Proyecto

## Incluye

Diseño del sistema.
Desarrollo Backend.
Desarrollo Frontend.
Base de datos PostgreSQL.
API REST.
Gestión de autenticación.
Pruebas funcionales.
Documentación técnica.
Manual de usuario.
Manual técnico.
Documentación de cierre.
Repositorio GitHub.

## No Incluye

Implementación en producción.
Integración con plataformas institucionales externas.
Aplicaciones móviles.
Integración con sistemas ERP.
Notificaciones mediante correo electrónico.

---

# 7. Entregables Principales

Acta de Constitución.
Plan del Proyecto.
Arquitectura del Sistema.
Base de Datos.
Código Fuente.
API REST.
Sistema Web Funcional.
Manual Técnico.
Manual de Usuario.
Informe Final.
Registro de Riesgos.
Registro de Incidentes.
Registro de Defectos.
Registro de Impedimentos.
Registro de Supuestos.
Informe de Lecciones Aprendidas.
Documentación de Capacitación.

---

# 8. Requisitos de Alto Nivel

## Funcionales

Inicio de sesión.
Gestión de usuarios.
Gestión de docentes.
Gestión de cursos.
Gestión de aulas.
Gestión de horarios.
Administración del sistema.

## No Funcionales

Seguridad mediante JWT.
Integridad de la información.
Disponibilidad.
Escalabilidad.
Mantenibilidad.
Usabilidad.
Compatibilidad entre navegadores.

---

# 9. Riesgos Iniciales

| ID | Riesgo | Probabilidad | Impacto |
|----|---------|--------------|----------|
|R-01|Cambios en requerimientos|Alta|Alta|
|R-02|Retrasos por carga académica|Media|Alta|
|R-03|Problemas de integración del código|Media|Media|
|R-04|Errores de configuración del entorno|Media|Media|
|R-05|Curva de aprendizaje de nuevas tecnologías|Media|Media|

---

# 10. Restricciones

Duración limitada al semestre académico.
Desarrollo utilizando herramientas de software libre.
Recursos económicos limitados.
Trabajo colaborativo mediante GitHub.
Desarrollo realizado por estudiantes.

---

# 11. Supuestos

Todos los integrantes dispondrán de equipos adecuados.
GitHub estará disponible durante el desarrollo.
PostgreSQL será compatible con Prisma.
Node.js será compatible con las librerías utilizadas.
Los requerimientos permanecerán relativamente estables.
El equipo participará activamente durante todo el proyecto.

---

# 12. Organización del Proyecto

| Rol | Responsable |
|------|-------------|
|Project Manager|Jean Carlos Quispe Breña|
|Equipo de Desarrollo|Integrantes del Proyecto|
|Patrocinador|Docente del Curso|
|Usuarios|Administradores Académicos|

---

# 13. Cronograma General

| Fase | Estado |
|-------|--------|
|Inicio|Completado|
|Planificación|Completado|
|Diseño|Completado|
|Desarrollo|Completado|
|Pruebas|Completado|
|Control|Completado|
|Cierre|Completado|

---

# 14. Criterios de Éxito

El proyecto será considerado exitoso cuando:

Se implementen todos los requerimientos funcionales.
El sistema opere correctamente.
Se cumpla el alcance definido.
La documentación esté completa.
Todos los riesgos críticos hayan sido gestionados.
No existan defectos críticos pendientes.
El proyecto sea entregado dentro del cronograma académico.

---

# 15. Beneficios Esperados

Disminución del tiempo de elaboración de horarios.
Reducción de errores humanos.
Mejor utilización de aulas.
Mejor asignación de docentes.
Centralización de la información.
Mayor facilidad para futuras modificaciones.
Base tecnológica para futuras mejoras.

---

# 16. Criterios de Aceptación

El proyecto será aceptado cuando:

Todos los módulos funcionen correctamente.
Las pruebas funcionales sean satisfactorias.
La documentación técnica esté completa.
El repositorio esté actualizado.
Los entregables sean 
aprobados por el docente.

---

# 17. Autorización del Proyecto

Con la aprobación del presente documento se autoriza oficialmente el inicio y ejecución del proyecto **PROYECTO-HORARIO**, asignando al Project Manager la autoridad necesaria para coordinar las actividades, administrar los recursos disponibles y realizar el seguimiento hasta el cierre formal del proyecto.

---

# 18. Aprobaciones

| Cargo | Responsable | Estado |
|--------|-------------|--------|
|Project Manager|Jean Carlos Quispe Breña|✅ Aprobado|
|Equipo de Desarrollo|PROYECTO-HORARIO|✅ Revisado|
|Docente del Curso|Taller de Proyectos II|Pendiente de validación|
