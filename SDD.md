# SPEC-DRIVEN DEVELOPMENT (SDD)
El enfoque Spec-Driven Development establece que toda ambigüedad debe resolverse en la fase de especificación, antes de escribir una sola línea de código. Para el SGOHA, esto es crítico dado que el dominio CSP requiere precisión matemática en la definición de variables, dominios y restricciones.

## AGENTS.md / CONSTITUTION.md – Principios del Sistema
El archivo AGENTS.md (también referenciado como CONSTITUTION.md) define los principios rectores que guían todas las decisiones de diseño e implementación del SGOHA:

| Principio / Regla | Descripción Formal |
|--|--|
| P-01: Restricciones Duras son Inviolables | Ningún horario generado puede violar una restricción dura (hard constraint). El sistema debe rechazar o reportar cualquier solución que presente solapamiento de docente, aula o grupo en el mismo timeslot. Formalmente: para todo par (ti, tj) en T × T donde ti ≠ tj, no puede existir un recurso r tal que r sea asignado a ambos. |
| P-02: Optimización de Restricciones Blandas | Las restricciones blandas (soft constraints) como preferencias horarias de docentes, distribución balanceada de carga o minimización de huecos en el horario de estudiantes se optimizan mediante función objetivo. El sistema debe maximizar f(S) = Σ wi * gi(S) donde wi son pesos configurables y gi son funciones de satisfacción de cada restricción blanda. |
| P-03: Factibilidad antes de Optimización | El sistema siempre verifica la factibilidad del problema CSP antes de intentar optimizarlo. Si el problema es infactible, el sistema reporta el conjunto mínimo de restricciones en conflicto (Minimal Infeasibility Set - MIS) para orientar al administrador. |
| P-04: Trazabilidad de Decisiones | Cada horario generado debe poder explicar por qué cada asignación fue realizada. El sistema mantiene un log de decisiones del solver que permite auditar el proceso de generación. |
| P-05: Configurabilidad por Institución | Los parámetros del sistema (pesos de restricciones blandas, tiempo límite del solver, número máximo de secciones por curso) son configurables por institución sin modificar el código fuente. |
| P-06: Calidad sobre Velocidad | El sistema prioriza entregar un horario correcto (sin conflictos) sobre entregar uno rápido. Si el tiempo límite se agota, se entrega la mejor solución parcial encontrada con indicación explícita de las asignaciones pendientes. |

## SPEC.MD – Especificación Formal del Sistema
### Definición del Problema CSP
El problema de generación de horarios académicos se define formalmente como un Problema de Satisfacción de Restricciones (CSP):

- X = {x₁, x₂, ..., xₙ}: Conjunto de variables. Cada variable xᵢ representa la asignación de una sección de curso a un timeslot y aula.
- D = {D₁, D₂, ..., Dₙ}: Dominios. Cada dominio Dᵢ contiene los pares (timeslot, aula) válidos para la sección xᵢ, considerando la disponibilidad del docente y requisitos del aula.
- C = C_hard ∪ C_soft: Restricciones duras (C_hard) que nunca pueden violarse y restricciones blandas (C_soft) que se optimizan.

### Entradas del Sistema

| Entidad de Entrada | Formato | Atributos Requeridos |
|--|--|--|
| Docentes | JSON / Form UI | id, nombre, especialidad, disponibilidad_horaria[día][slot], max_horas_semana, preferencias_horarias (soft) |
| Aulas | JSON / Form UI | id, nombre, capacidad, tipo (laboratorio/teórico), equipamiento[], disponibilidad[día][slot] |
| Cursos / Asignaturas | JSON / CSV / ERP | id, curso_id, num_estudiantes_estimado, restricciones_especiales[] |
| Grupos / Secciones | JSON / Form UI | id, curso_id, num_estudiantes_estimado, restricciones_especiales[] |
| Configuración del Solver | JSON config | tiempo_limite_seg, estrategia_busqueda (backtracking/forward_checking/arc_consistency), pesos_restricciones_blandas{} |
| Períodos / Timeslots | JSON config | días_habiles[], horario_inicio, horario_fin, duracion_slot_min, slots_por_dia |

### Salidas del Sistema

| Salida | Descripción |
|--|--|
| Horario Generado (Schedule) | Colección de asignaciones: {sección_id, docente_id, aula_id, día, slot_inicio, slot_fin}. Estado: COMPLETO | PARCIAL | INFACTIBLE. |
| Reporte de Calidad | Puntuación de restricciones blandas satisfechas (0-100%), listado de preferencias no cumplidas y su justificación. |
| Diagnóstico de Infactibilidad | Si el problema es infactible: conjunto mínimo de restricciones en conflicto con sugerencias de resolución. |
| Exportación PDF | Horario en formato grilla semanal por sección, por docente y por aula. Generado con librería ReportLab/iTextPDF. |
| Exportación Excel | Hoja por vista (sección/docente/aula), con formato condicional para detectar visualmente solapamientos. |

### Restricciones Duras (Hard Constraints)

1.	RC-01 No solapamiento de docente: Un docente no puede impartir dos clases distintas en el mismo timeslot.
2.	RC-02 No solapamiento de aula: Un aula no puede ser asignada a dos secciones distintas en el mismo timeslot.
3.	RC-03 No solapamiento de grupo: Una sección no puede tener dos clases distintas en el mismo timeslot.
4.	RC-04 Disponibilidad del docente: Una sección solo puede asignarse a timeslots donde el docente esté disponible.
5.	RC-05 Capacidad del aula: El número de estudiantes estimados de la sección no puede exceder la capacidad del aula asignada.
6.	RC-06 Tipo de aula requerido: Si un curso requiere laboratorio, solo puede asignarse a aulas de tipo laboratorio.
7.	RC-07 Carga máxima del docente: El total de horas asignadas al docente no puede superar su max_horas_semana.

### Restricciones Blandas (Soft Constraints)
1.	RS-01 Preferencias horarias del docente: Asignar secciones en los horarios preferidos por el docente (peso: 0.3).
2.	RS-02 Minimizar huecos en horario de estudiantes: Evitar períodos libres entre clases del mismo grupo (peso: 0.25).
3.	RS-03 Distribución balanceada de carga semanal: Evitar que todos los cursos de un docente se acumulen en un solo día (peso: 0.2).
4.	RS-04 Aulas de capacidad óptima: Preferir aulas cuya capacidad sea entre 100% y 130% del número de estudiantes (peso: 0.15).
5.	RS-05 Cursos consecutivos en misma aula: Preferir que un docente dé clases consecutivas en la misma aula para minimizar desplazamientos (peso: 0.1).

### Casos Límite (Edge Cases)

| ID | Caso Límite | Comportamiento Esperado del Sistema |
|--|--|--|
| CL-01 | Problema infactible: todos los docentes disponibles solo el lunes y no hay aulas suficientes. | El sistema detecta la infactibilidad antes de ejecutar el solver completo (diagnóstico temprano), identifica las restricciones en conflicto y notifica al administrador con recomendaciones (ej: agregar docente de reemplazo o abrir nueva aula). |
| CL-02 | Currículo flexible con electivo ofrecido en múltiples secciones paralelas que compiten por el mismo docente especialista. | El sistema genera todas las secciones del electivo con docentes distintos si están disponibles. Si hay un único docente especialista, genera secciones en timeslots distintos y lo notifica como restricción crítica. |
| CL-03 | Curso de 4 horas semanales: ¿2 sesiones de 2 horas o 4 sesiones de 1 hora? | Configurable por institución en el archivo de configuración (sesiones_config). Por defecto: 2 sesiones de 2 horas para cursos de 4+ créditos. Se valida en el ingreso del curso. |
| CL-04 | Docente con disponibilidad de solo 3 horas semanales pero asignado a curso de 4 horas. | El sistema detecta la inconsistencia en la fase de validación de entradas (pre-procesamiento CSP) y genera una alerta bloqueante antes de iniciar el solver. |
| CL-05 | Timeout del solver: el algoritmo no converge en el tiempo límite configurado. | El sistema entrega la mejor solución parcial encontrada hasta el momento, con indicación explícita de las secciones no asignadas y el motivo (timeout vs. infactibilidad parcial). |

