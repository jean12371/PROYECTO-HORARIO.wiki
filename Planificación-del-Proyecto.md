# PLANIFICACIÓN DEL PROYECTO (JIRA)

La planificación del Sistema de Generación Óptima de Horarios Académicos (SGOHA) se estructura bajo el marco ágil Scrum, adaptado a la complejidad de un problema de satisfacción de restricciones (CSP). Se utilizó Jira como herramienta de gestión, organizado en épicas, historias de usuario, sprints y versiones de entrega.

## Product Backlog – Historias de Usuario

Las historias de usuario se redactaron bajo el formato estándar: Como [rol] quiero [funcionalidad] para [beneficio], priorizadas mediante el método MoSCoW (Must/Should/Could/Won't) considerando valor de negocio, riesgo técnico y complejidad CSP.

| ID    | Épica                | Historia de Usuario                                                                                                                                | Prioridad | Story Pts | Restricción CSP |
| ----- | -------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- | --------- | --------- | --------------- |
| US-01 | Gestión de Entidades | Como administrador quiero registrar docentes con disponibilidad horaria para que el sistema los asigne respetando sus restricciones.               | Must      | 8         | R-DISP          |
| US-02 | Gestión de Entidades | Como administrador quiero registrar aulas con capacidad y equipamiento para que el sistema las asigne según requisitos de cada curso.              | Must      | 5         | R-AULA          |
| US-03 | Gestión de Entidades | Como administrador quiero registrar cursos con créditos, secciones y docente asignado para configurar las variables del problema CSP.              | Must      | 8         | R-CURSO         |
| US-04 | Motor CSP            | Como sistema quiero que el motor CSP detecte y elimine conflictos de solapamiento de horarios entre docentes para garantizar asignaciones válidas. | Must      | 13        | R-SOLAP         |
| US-05 | Motor CSP            | Como sistema quiero verificar que un aula no sea asignada a dos secciones en el mismo horario para evitar conflictos de recursos.                  | Must      | 8         | R-AULA          |
| US-06 | Motor CSP            | Como administrador quiero ejecutar el algoritmo de optimización (backtracking+heurística) para generar un horario completo sin conflictos.         | Must      | 21        | R-OPT           |
| US-07 | Visualización        | Como coordinador académico quiero visualizar el horario generado en formato grilla semanal para revisar y validar la distribución.                 | Should    | 5         | -               |
| US-08 | Visualización        | Como docente quiero consultar mi horario asignado y recibir notificación de cambios para planificar mis actividades.                               | Should    | 3         | -               |
| US-09 | Exportación          | Como administrador quiero exportar el horario generado en formato PDF y Excel para distribuirlo a la comunidad académica.                          | Should    | 5         | -               |
| US-10 | Configuración        | Como administrador quiero definir restricciones blandas (preferencias de horario de docentes) para que el sistema las optimice cuando sea posible. | Should    | 8         | R-SOFT          |
| US-11 | Currículo Flexible   | Como coordinador quiero configurar electivos optativos con múltiples secciones para que el sistema respete la currícula flexible por estudiante.   | Could     | 13        | R-FLEX          |
| US-12 | Currículo Flexible   | Como administrador quiero importar la malla curricular desde el sistema académico (ERP) para evitar la carga manual de datos.                      | Could     | 8         | -               |
| US-13 | Reportes             | Como directivo quiero generar métricas de ocupación de aulas y carga docente para evaluar la eficiencia del horario generado.                      | Could     | 5         | -               |

## Épicas, Versiones y Sprints

| Épica                                | Versión (Release) | Sprint(s)    | Objetivo                                                                                           |
| ------------------------------------ | ----------------- | ------------ | -------------------------------------------------------------------------------------------------- |
| EP-01: Gestión de Entidades          | v0.1 – Alpha      | Sprint 1     | Registro de docentes, aulas y cursos. CRUD completo con validaciones básicas.                      |
| EP-02: Motor CSP                     | v0.2 – Beta       | Sprint 2 – 3 | Implementar restricciones duras: no solapamiento de docentes, aulas y grupos. Backtracking básico. |
| EP-03: Algoritmo de Optimización     | v1.0 – MVP        | Sprint 4     | Algoritmo completo con heurísticas (MRV, grado, LCV) para generación óptima de horarios.           |
| EP-04: Visualización                 | v1.0 – MVP        | Sprint 5     | Interfaz de grilla semanal, filtros por docente/aula/sección y vista de conflictos.                |
| EP-05: Exportación e Integración     | v1.1              | Sprint 6     | Exportación PDF/Excel, notificaciones a docentes y API REST para integración con ERP.              |
| EP-06: Currículo Flexible y Reportes | v2.0              | Sprint 7 – 8 | Soporte de electivos optativos, importación desde ERP y tablero de métricas de eficiencia.         |

## Cronograma del Proyecto y Ruta Crítica

| Sprint | Período                   | Inicio  | Fin     | Duración | Hitos / Entregables                                  |
| ------ | ------------------------- | ------- | ------- | -------- | ---------------------------------------------------- |
| S1     | Entidades y BD            | Sem. 1  | Sem. 2  | 2 sem.   | Modelo de datos, CRUD de entidades                   |
| S2     | Restricciones Duras (CSP) | Sem. 3  | Sem. 4  | 2 sem.   | Motor CSP básico, pruebas unitarias                  |
| S3     | CSP Avanzado              | Sem. 5  | Sem. 6  | 2 sem.   | Restricciones blandas, propagación de arcos          |
| S4     | Algoritmo Optimización    | Sem. 7  | Sem. 8  | 2 sem.   | Heurísticas MRV+LCV, generación completa **CRÍTICO** |
| S5     | Interfaz y Visualización  | Sem. 9  | Sem. 10 | 2 sem.   | UI grilla, filtros, validación de horario            |
| S6     | Exportación e Integración | Sem. 11 | Sem. 12 | 2 sem.   | Release v1.1, API REST, PDF/Excel                    |
| S7     | Currículo Flexible        | Sem. 13 | Sem. 14 | 2 sem.   | Electivos optativos, múltiples secciones             |
| S8     | Reportes y Cierre         | Sem. 15 | Sem. 16 | 2 sem.   | Dashboard, documentación final, Release v2.0         |

Ruta Crítica identificada: S1 (Modelo de datos) → S2 (CSP básico) → S3 (CSP avanzado) → S4 (Algoritmo de optimización) → S5 (UI). Cualquier retraso en estos sprints impacta directamente la fecha de entrega del MVP. El Sprint 4 (Algoritmo de Optimización) es el nodo de mayor riesgo por su complejidad algorítmica.

## Métricas Ágiles

### Gráfico de Trabajo Hecho (Burnup)

El gráfico Burnup muestra la acumulación de puntos de historia completados frente al total del backlog a lo largo de los 8 sprints del proyecto. El eje X representa los sprints y el eje Y los story points acumulados.

| S1              | S2     | S3     | S4     | S5     | S6     | S7     | S8     |
| --------------- | ------ | ------ | ------ | ------ | ------ | ------ | ------ |
| Backlog: 84 pts | 84 pts | 84 pts | 84 pts | 84 pts | 84 pts | 84 pts | 84 pts |
| Completado: 13  | 26     | 39     | 47     | 60     | 68     | 76     | 84     |

Interpretación: La línea de trabajo completado converge hacia la línea de alcance total al final del Sprint 8, evidenciando que el equipo completó el 100% del backlog planificado. Se observa una desaceleración relativa en el Sprint 4 (solo 8 pts adicionales) debido a la mayor complejidad del algoritmo de optimización, lo que obligó al equipo a re-estimar y redistribuir tareas en el Sprint 5.

### Gráfico de Trabajo Pendiente (Burndown)

El Burndown chart muestra la reducción de trabajo pendiente por sprint comparado con la línea ideal de quema.

| Métrica         | S1  | S2  | S3  | S4  | S5  | S6  | S7  | Fin |
| --------------- | --- | --- | --- | --- | --- | --- | --- | --- |
| Pendiente Ideal | 74  | 63  | 53  | 42  | 32  | 21  | 11  | 0   |
| Pendiente Real  | 71  | 58  | 45  | 37  | 24  | 16  | 8   | 0   |

Interpretación: El equipo se mantuvo generalmente por encima de la línea ideal (quema más lenta), con mayor desviación en S3-S4 por la complejidad de las restricciones blandas y el algoritmo de optimización. A partir de S5 el equipo recuperó el ritmo, cerrando el proyecto en cero al finalizar S8. Este patrón indica que la estimación inicial fue ligeramente optimista para las épicas técnicas del núcleo CSP.

### Gráfico de Velocidad

| Métrica      | S1  | S2  | S3  | S4  | S5  | S6  | S7  | Fin |
| ------------ | --- | --- | --- | --- | --- | --- | --- | --- |
| Comprometido | 13  | 13  | 13  | 13  | 13  | 13  | 13  | 13  |
| Completado   | 13  | 13  | 13  | 8   | 13  | 8   | 8   | 0   |

Interpretación: La velocidad promedio del equipo fue de 10.5 pts/sprint con una desviación de ±2.5 pts. Los sprints S4, S6, S7 y S8 tuvieron menor velocidad (8 pts) por la complejidad de las tareas del motor CSP y la integración. La variabilidad moderada indica un equipo en proceso de madurez que debe mejorar la granularidad de las historias técnicas en futuros proyectos.

### Gráfico de Control (Lead Time / Cycle Time)

| Historia de Usuario             | Lead Time (días) | Cycle Time (días) | Observación                                 |
| ------------------------------- | ---------------- | ----------------- | ------------------------------------------- |
| US-01: Registro de docentes     | 4                | 3                 | Flujo normal, sin bloqueos                  |
| US-04: No solapamiento docentes | 9                | 7                 | Cuello de botella: diseño del CSP           |
| US-06: Motor de optimización    | 14               | 10                | Historia compleja, requirió 2 refinamientos |
| US-07: Grilla visual            | 6                | 5                 | Flujo estable                               |
| US-11: Currículo flexible       | 11               | 9                 | Dependencia con US-06                       |

Interpretación: El gráfico de control evidencia que las historias relacionadas con el núcleo CSP (US-04, US-06, US-11) tienen tiempos de ciclo significativamente mayores al promedio (4.8 días). US-06 es el outlier con 10 días de cycle time, identificando el algoritmo de optimización como el principal cuello de botella del proceso. Se recomienda desglosar historias técnicas de más de 13 story points en sub-tareas.
