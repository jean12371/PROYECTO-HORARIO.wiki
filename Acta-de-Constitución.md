# Información del Proyecto

| Campo | Detalle |
|--|--|
| Nombre del proyecto | Sistema Inteligente de Planificación de Horarios Académicos en Entornos de Currículo Flexible |
| Código del proyecto | PFA-TP2-2026-02 |
| Asignatura | Taller de Proyectos 2 — Ingeniería de Sistemas e Informática |
| Institución | Universidad Continental — Huancayo, Perú |
| Ciclo académico | 2026-I |
| Fecha de inicio | Semana 1 del ciclo 2026-I |
| Fecha estimada de fin | Semana 16 del ciclo 2026-I |
| Metodología | Scrum (iteraciones de 2 a 3 semanas) |
| Repositorio | [https://github.com/jean12371/PROYECTO-HORARIO.git](https://github.com/jean12371/PROYECTO-HORARIO.git) |

---

# Propósito y justificación del proyecto

La planificación de horarios académicos en instituciones con currículo flexible representa un proceso complejo, que involucra múltiples variables y restricciones, tales como disponibilidad de docentes, asignación de aulas, carga académica de los estudiantes y políticas institucionales.
Actualmente, este proceso se realiza de manera manual o mediante herramientas limitadas, lo que genera conflictos de horarios, uso ineficiente de recursos y una alta inversión de tiempo por parte del personal administrativo.
El presente proyecto tiene como propósito desarrollar una solución tecnológica que automatice la generación de horarios académicos mediante un enfoque basado en satisfacción de restricciones (CSP), permitiendo optimizar el proceso, reducir errores y mejorar la calidad del servicio académico.

---

# Objetivos del proyecto
## Objetivo general
Desarrollar una aplicación web que permita generar horarios académicos óptimos de manera automatizada, considerando restricciones académicas, operativas y de disponibilidad, mediante el uso de técnicas de optimización.

## Objetivos específicos

| Código | Objetivo | Criterio de éxito |
|--|--|--|
| OE1 | Analizar el problema identificando variables, restricciones y actores involucrados. | Documento de análisis validado |
| OE2 | Diseñar la arquitectura del sistema bajo estándares de ingeniería de software. | Diagrama aprobado por el equipo |
| OE3 | Implementar el sistema incluyendo el motor de generación de horarios. | Sistema funcional con pruebas exitosas |
| OE4 | Evaluar el impacto del sistema en el entorno académico. | Informe de impacto entregado |
| OE5 | Documentar el desarrollo y decisiones técnicas del proyecto. | Documentación completa |

## Alcance del proyecto
### Dentro del alcance
 - Gestión de usuarios (estudiantes, docentes, administradores) 
 - Registro de cursos, aulas y disponibilidad  
 - Validación de matrícula  (prerrequisitos y créditos) 
 - Generación automática de horarios
 - Visualización interactiva de horarios  
 - Detección de conflictos 
 - Exportación de reportes

 ### Fuera del alcance
 - Integración con sistemas externos (ERP, SAP, etc.)
 - Desarrollo de aplicación móvil nativa 
 - Módulo de pagos o gestión financiera 
 - Soporte multilenguaje 

## Requerimientos de alto nivel
| ID | Tipo | Descripción |
|--|--|--|
| RAN-01 | Funcional | Generar horarios automáticamente sin conflictos |
| RAN-02 | Funcional | Gestionar usuarios con roles definidos |
| RAN-03 | Funcional | Validar matrícula según prerrequisitos |
| RAN-04 | Funcional | Visualizar horarios y exportarlos |
| RAN-05 | No funcional | Cumplir estándares de seguridad (OWASP)|
| RAN-06 | No funcional | Generar horarios en tiempo menor a 30 segundos |

## Cronograma de alto nivel
| Fase | Descripción |
|--|--|
| Sprint 0 | Inicio del proyecto y planificación |
| Sprint 1 | Diseño y autenticación |
| Sprint 2 | Matrícula y lógica del sistema |
| Sprint 3 | Generación de horarios |
| Sprint 4 | Pruebas y entrega final |

## Stakeholders clave
| Stakeholder | Rol | Influencia |
|--|--|--|
| Docente del curso | Sponsor | Alta |
| Equipo de desarrollo | Ejecutor | Alta |
| Área académica | Usuario | Media |
| Docentes | Usuario | Media |
| Estudiantes | Usuario | Baja |

## Riesgos del proyecto
| Riesgo | Probabilidad | Impacto | Mitigación |
|--|--|--|--|
| Fallo del algoritmo CSP | Media | Alta | Limitar alcance y optimizar algoritmo |
| Mala distribución de tareas| Alta | Media | Definir roles claros |
| Cambios en requerimientos | Alta | Media | Revisiones por sprint |
| Problemas técnicos | Media | Media | Pruebas tempranas |

## Project Manager
| Campo | Descripción |
|--|--|
| Rol| Project Manager (integrante del equipo) |
| Responsabilidad | Planificar, coordinar y supervisar el proyecto|
| Autoridad | Asignar tareas y tomar decisiones operativas |
