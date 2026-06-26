# Registro de Defectos (Defect Log)

**Proyecto:** PROYECTO-HORARIO – Sistema de Gestión y Generación de Horarios Académicos  
**Código del Proyecto:** PFA-TP2-2026-02  
**Curso:** Taller de Proyectos II  
**Carrera:** Ingeniería de Sistemas e Informática  
**Institución:** Universidad Continental  
**Versión:** 1.0  
**Estado:** Final  
**Fecha:** Junio 2026  
**Responsable:** Equipo de Desarrollo – PROYECTO-HORARIO

---

# Historial de Versiones

| Versión | Fecha | Responsable | Descripción |
|----------|--------|-------------|-------------|
| 0.1 | Inicio del proyecto | Equipo de Desarrollo | Creación del registro de defectos. |
| 0.5 | Durante el desarrollo | Equipo QA | Registro y seguimiento de defectos encontrados durante las pruebas. |
| 1.0 | Cierre del proyecto | Project Manager | Consolidación y aprobación del registro final. |

---

# 1. Objetivo

El Registro de Defectos tiene como propósito documentar los errores identificados durante las pruebas del sistema, registrar su impacto, las acciones correctivas implementadas y verificar su resolución antes de la entrega final del proyecto.

---

# 2. Resumen General

| Indicador | Valor |
|-----------|------:|
| Defectos registrados | 8 |
| Defectos críticos | 2 |
| Defectos moderados | 4 |
| Defectos menores | 2 |
| Defectos corregidos | 8 |
| Defectos pendientes | 0 |

---

# 3. Registro de Defectos

| ID | Fecha | Módulo | Descripción del Defecto | Severidad | Responsable | Acción Correctiva | Fecha de Corrección | Estado |
|----|--------|--------|-------------------------|-----------|-------------|-------------------|---------------------|--------|
| DEF-001 | 09/04/2026 | Autenticación | Error en la validación de credenciales de usuarios. | Alta | Backend Developer | Se corrigió la lógica de autenticación y validación de contraseñas. | 10/04/2026 | Cerrado |
| DEF-002 | 18/04/2026 | Gestión de Cursos | No se validaban campos obligatorios al registrar cursos. | Media | Frontend Developer | Se añadieron validaciones en cliente y servidor. | 19/04/2026 | Cerrado |
| DEF-003 | 26/04/2026 | Gestión de Horarios | Se permitía registrar horarios superpuestos para un mismo docente. | Alta | Backend Developer | Se implementaron reglas de validación para evitar conflictos de horarios. | 28/04/2026 | Cerrado |
| DEF-004 | 05/05/2026 | Gestión de Aulas | El sistema permitía asignar la misma aula en el mismo horario. | Media | Backend Developer | Se incorporaron restricciones de disponibilidad de aulas. | 06/05/2026 | Cerrado |
| DEF-005 | 13/05/2026 | Interfaz Web | Problemas de visualización en dispositivos con baja resolución. | Baja | Frontend Developer | Se ajustó el diseño responsivo mediante CSS. | 14/05/2026 | Cerrado |
| DEF-006 | 20/05/2026 | Reportes | Lentitud en la generación de reportes académicos. | Media | Backend Developer | Se optimizaron consultas SQL y acceso mediante Prisma. | 22/05/2026 | Cerrado |
| DEF-007 | 30/05/2026 | API REST | Respuestas HTTP inconsistentes ante errores de validación. | Media | Backend Developer | Se estandarizaron códigos de respuesta y mensajes de error. | 31/05/2026 | Cerrado |
| DEF-008 | 08/06/2026 | Documentación | Inconsistencias entre la documentación y algunos nombres de módulos. | Baja | Project Manager | Se actualizó toda la documentación técnica y funcional. | 09/06/2026 | Cerrado |

---

# 4. Análisis de Defectos

Los defectos detectados estuvieron relacionados principalmente con:

- Validaciones de reglas de negocio.
- Integridad de la información.
- Restricciones de horarios y aulas.
- Interfaz de usuario.
- Rendimiento.
- Consistencia de la documentación.

Todos los defectos fueron corregidos antes de la liberación de la versión final del sistema.

---

# 5. Acciones Preventivas

- Incorporar revisiones de código antes de integrar cambios.
- Automatizar pruebas unitarias y de integración.
- Mantener validaciones tanto en frontend como en backend.
- Ejecutar pruebas funcionales en cada iteración.
- Actualizar la documentación junto con el desarrollo.

---

# 6. Estado Final

Todos los defectos registrados fueron corregidos y verificados durante las pruebas finales.

No existen defectos abiertos que afecten el funcionamiento del sistema.

---

# 7. Aprobaciones

| Rol | Responsable | Estado |
|------|-------------|--------|
| Project Manager | Jean Carlos Quispe Breña | ✅ Aprobado |
| Equipo de Desarrollo | PROYECTO-HORARIO | ✅ Revisado |
| Docente del Curso | Taller de Proyectos II | Pendiente de validación |