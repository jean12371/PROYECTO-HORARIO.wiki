## Lista de historias de usuario
| ID | Historia de usuario | Actor | Prioridad |
|--|--|--|--|
| HU-01 | Como administrador, quiero registrar usuarios en el sistema para gestionar el acceso a la plataforma. | Administrador | Alta |
| HU-02 | Como usuario, quiero iniciar sesión con mis credenciales para acceder al sistema de forma segura. | Todos | Alta |
| HU-03 | Como administrador, quiero asignar roles a los usuarios para controlar el acceso a funcionalidades. | Administrador | Alta |
| HU-04 | Como administrador, quiero registrar cursos para gestionar la oferta académica. | Administrador | Alta |
| HU-05 | Como administrador, quiero registrar docentes para asignarlos a cursos. | Administrador | Alta |
| HU-06 | Como administrador, quiero registrar aulas para gestionar espacios disponibles. | Administrador | Alta |
| HU-07 | Como estudiante, quiero seleccionar cursos para realizar mi matrícula. | Estudiante | Alta |
| HU-08 | Como sistema, quiero validar prerrequisitos para evitar matrículas incorrectas. | Sistema | Alta |
| HU-09 | Como sistema, quiero controlar el límite de créditos por ciclo para cumplir normas académicas. | Sistema | Alta |
| HU-10 | Como estudiante, quiero confirmar mi matrícula para asegurar mi inscripción. | Estudiante | Alta |
| HU-11 | Como docente, quiero registrar mi disponibilidad horaria para evitar conflictos. | Docente | Alta |
| HU-12 | Como coordinador, quiero generar horarios automáticamente para ahorrar tiempo. | Coordinador | Alta |
| HU-13 | Como sistema, quiero detectar conflictos de horarios para garantizar consistencia. | Sistema | Alta |
| HU-14 | Como coordinador, quiero modificar horarios generados para ajustarlos según necesidad. | Coordinador | Media |
| HU-15 | Como usuario, quiero visualizar mi horario en formato calendario para entenderlo fácilmente. | Todos | Alta |
| HU-16 | Como usuario, quiero filtrar horarios por curso, docente o aula para facilitar la búsqueda. | Todos | Media |
| HU-17 | Como coordinador, quiero exportar horarios en PDF para compartirlos. | Coordinador | Media |
| HU-18 | Como administrador, quiero generar reportes de uso de aulas para análisis. | Administrador | Baja |

## Requerimientos Funcionales

| ID | Requerimiento | Descripción Detallada |
|--|--|--|
| RF01 | Gestión de Experiencias Educativas | Registro, edición y eliminación de materias con su nombre y profesor asignado. |
| RF02 | Visualización de Horario | Presentación estructurada del horario semanal organizada por días y horas. |
| RF03 | Asociación de Clases | Vinculación obligatoria de una o varias clases a una experiencia educativa específica |
| RF04 | Gestión de Experiencias Educativas | Almacenamiento en base de datos SQL y recuperación automática al iniciar la aplicación. |
| RF05 | Persistencia de Datos | Almacenamiento en base de datos SQL y recuperación automática al iniciar la aplicación. |
| RF06 | Eliminación de Datos | Capacidad de remover experiencias educativas y sus clases asociadas de forma permanente. |
| RF07 | Validación de Datos | Control de campos obligatorios, formato de horas y detección de conflictos de horario o duplicados. |

## Requerimientos No Funcionales

| ID | Atributo| Criterio de Aceptación |
|--|--|--|
| RF01 | Usabilidad | Interfaz intuitiva que no requiera capacitación previa para registrar o visualizar información. |
| RF02 | Rendimiento | Tiempo de respuesta menor a 2 segundos en operaciones de CRUD (Guardar, Consultar, Eliminar). |
| RF03 | Confiabilidad | Garantía de integridad de datos y recuperación ante cierres inesperados del programa. |
| RF04 | Escalabilidad | Arquitectura que permita añadir funciones futuras (ej. generación automática de horarios) sin rediseñar el núcleo. |
| RF05 | Mantenibilidad | Código basado en POO, con estándares de indentación, modularidad y comentarios técnicos. |
| RF06 | Portabilidad | Ejecución en cualquier entorno con soporte Nodejs y compatibilidad con motores Postgresql. |
| RF07 | Seguridad | Control básico de acceso a la base de datos y restricción de operaciones críticas. |
| RF08 | Compatibilidad | Soporte para conectores JDBC y motores de base de datos Postgresql. |