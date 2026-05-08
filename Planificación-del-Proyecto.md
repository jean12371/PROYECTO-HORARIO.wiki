# PLANIFICACIÓN DEL PROYECTO (JIRA)
La planificación del Sistema de Generación Óptima de Horarios Académicos (SGOHA) se estructura bajo el marco ágil Scrum, adaptado a la complejidad de un problema de satisfacción de restricciones (CSP). Se utilizó Jira como herramienta de gestión, organizado en épicas, historias de usuario, sprints y versiones de entrega.

## Product Backlog – Historias de Usuario
Las historias de usuario se redactaron bajo el formato estándar: Como [rol] quiero [funcionalidad] para [beneficio], priorizadas mediante el método MoSCoW (Must/Should/Could/Won't) considerando valor de negocio, riesgo técnico y complejidad CSP.

| ID | Épica | Historia de Usuario | Prioridad | Story Pts | Restricción CSP |
|--|--|--|--|--|--|
| US-01 | Gestión de Entidades | Como administrador quiero registrar docentes con disponibilidad horaria para que el sistema los asigne respetando sus restricciones. | Must | 8 | R-DISP |
| US-02 | Gestión de Entidades | Como administrador quiero registrar aulas con capacidad y equipamiento para que el sistema las asigne según requisitos de cada curso. | Must | 5 | R-AULA |
| US-03 | Gestión de Entidades | Como administrador quiero registrar cursos con créditos, secciones y docente asignado para configurar las variables del problema CSP. | Must | 8 | R-CURSO |
| US-04 | Motor CSP | Como sistema quiero que el motor CSP detecte y elimine conflictos de solapamiento de horarios entre docentes para garantizar asignaciones válidas. | Must | 13 | R-SOLAP |
| US-05 | Motor CSP | Como sistema quiero verificar que un aula no sea asignada a dos secciones en el mismo horario para evitar conflictos de recursos. | Must | 8 | R-AULA |
| US-06 | Motor CSP | Como administrador quiero ejecutar el algoritmo de optimización (backtracking+heurística) para generar un horario completo sin conflictos. | Must | 21 | R-OPT |
| US-07 | Visualización | Como coordinador académico quiero visualizar el horario generado en formato grilla semanal para revisar y validar la distribución. | Should | 5 | - |
| US-08 | Visualización | Como docente quiero consultar mi horario asignado y recibir notificación de cambios para planificar mis actividades. | Should | 3 | - |
| US-09 | Exportación | Como administrador quiero exportar el horario generado en formato PDF y Excel para distribuirlo a la comunidad académica. | Should | 5 | - |
| US-10 | Configuración | Como administrador quiero definir restricciones blandas (preferencias de horario de docentes) para que el sistema las optimice cuando sea posible. |  Should| 8 | R-SOFT |
| US-11 | Currículo Flexible | Como coordinador quiero configurar electivos optativos con múltiples secciones para que el sistema respete la currícula flexible por estudiante. | Could | 13 | R-FLEX |
| US-12 | Currículo Flexible | Como administrador quiero importar la malla curricular desde el sistema académico (ERP) para evitar la carga manual de datos. | Could | 8 | - |
| US-13 | Reportes | Como directivo quiero generar métricas de ocupación de aulas y carga docente para evaluar la eficiencia del horario generado. | Could | 5 | - |

## Épicas, Versiones y Sprints

| Épica | Versión (Release) | Sprint(s) | Objetivo |
|--|--|--|--|
| EP-01: Gestión de Entidades | v0.1 – Alpha | Sprint 1 | Registro de docentes, aulas y cursos. CRUD completo con validaciones básicas. |
| EP-02: Motor CSP | v0.2 – Beta | Sprint 2 – 3 | Implementar restricciones duras: no solapamiento de docentes, aulas y grupos. Backtracking básico. |
| EP-03: Algoritmo de Optimización | v1.0 – MVP | Sprint 4 | Algoritmo completo con heurísticas (MRV, grado, LCV) para generación óptima de horarios. |
| EP-04: Visualización | v1.0 – MVP | Sprint 5 | Interfaz de grilla semanal, filtros por docente/aula/sección y vista de conflictos. |
| EP-05: Exportación e Integración | v1.1 | Sprint 6 | Exportación PDF/Excel, notificaciones a docentes y API REST para integración con ERP. |
| EP-06: Currículo Flexible y Reportes | v2.0 | Sprint 7 – 8 | Soporte de electivos optativos, importación desde ERP y tablero de métricas de eficiencia. |

## Cronograma del Proyecto y Ruta Crítica

| Sprint | Período | Inicio | Fin | Duración | Hitos / Entregables |
|--|--|--|--|--|--|
| S1 | Entidades y BD | Sem. 1 | Sem. 2 | 2 sem. | Modelo de datos, CRUD de entidades |
| S2 | Restricciones Duras (CSP) |  |  |  |  |
| S3 | CSP Avanzado |  |  |  |  |
| S4 | Algoritmo Optimización |  |  |  |  |
| S5 | Interfaz y Visualización |  |  |  |  |
| S6 | Exportación e Integración |  |  |  |  |
| S7 | Currículo Flexible |  |  |  |  |
| S8 | Reportes y Cierre |  |  |  |  |