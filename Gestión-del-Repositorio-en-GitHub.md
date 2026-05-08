# GESTIÓN DEL REPOSITORIO EN GITHUB
El repositorio github.com/jean12371/PROYECTO-HORARIO sigue un proceso de desarrollo profesional estructurado bajo el flujo Git Flow, con commits semánticos, Pull Requests revisados y desarrollo incremental alineado al backlog de Jira.

## Estrategia de Ramas (Git Flow)

| Rama | Propósito | Política de Merge |
|--|--|--|
| main | Código de producción estable | Solo desde release/* mediante PR con aprobación del Scrum Master + 1 revisor adicional. Tag obligatorio (v1.0, v1.1...). |
| develop | Integración continua de features | Rama de integración principal. Recibe merges desde feature/* y bugfix/*. CI/CD ejecuta tests automáticamente en cada push. |
| feature/US-XX-descripcion | Desarrollo de historia de usuario | Creada desde develop. Merge via PR con al menos 1 revisor. Nombre incluye ID de historia Jira. Ej: feature/US-06-motor-csp-optimizacion |
| release/vX.Y | Preparación de entrega | Creada desde develop cuando el sprint alcanza Definition of Done. Solo acepta bugfixes. Se mergea a main y develop simultáneamente. |
| hotfix/descripcion | Corrección urgente en producción | Creada desde main. Merge a main y develop. Tag de parche obligatorio (v1.0.1). |
| docs/descripcion | Documentación y especificaciones | Para actualizaciones de README, SPEC.md, AGENTS.md. Merge directo a develop tras revisión. |

## Commits Semánticos
Todos los commits siguen el estándar Conventional Commits (tipo(scope): descripción). Los tipos utilizados son:

| Tipo | Ejemplo de Commit Semántico |
|--|--|
| feat | feat(csp): implementar algoritmo backtracking con heurística MRV para reducción de dominio [US-06] |
| fix | fix(scheduler): corregir condición de solapamiento en RC-02 al comparar timeslots con duración variable |
| docs | docs(spec): actualizar Spec.md con casos límite CL-04 y CL-05 identificados en Sprint 3 Review |
| test | test(csp): agregar 15 casos de prueba para restricciones duras RC-01 a RC-07 con escenarios de infactibilidad |
| refactor | refactor(domain): extraer clase ConstraintPropagator para mejorar separación de responsabilidades (SRP) |
| chore | chore(ci): configurar GitHub Actions para ejecutar pruebas unitarias y análisis SonarQube en cada PR a develop |
| perf | perf(solver): reemplazar lista por priority queue en selección de variable (MRV) - mejora 40% en tiempo de búsqueda |

## Pull Requests – Plantilla y Proceso de Revisión
Cada Pull Request debe completar la siguiente plantilla antes de ser revisado:

| Campo del PR | Descripción / Ejemplo |
|--|--|
| Título | [US-06] feat(csp): Implementar motor CSP con backtracking y heurísticas MRV/LCV |
| Historia de Usuario Jira | Enlace a ticket Jira: SGOHA-006 – Estado: In Review |
| Descripción del cambio | Implementa el algoritmo principal de satisfacción de restricciones usando backtracking con poda forward-checking. Incluye las heurísticas MRV (Minimum Remaining Values) y LCV (Least Constraining Value) para reducir el espacio de búsqueda. |
| Restricciones CSP cubiertas | RC-01 (no solapamiento docente), RC-02 (no solapamiento aula), RC-03 (no solapamiento grupo). Tests: 15 casos unitarios + 3 de integración. |
| Cómo probar | 1. python -m pytest tests/csp/ -v 2. Ejecutar demo con dataset de 20 cursos: python main.py --input data/test_20cursos.json 3. Verificar salida sin conflictos en output/schedule.json |
| Checklist de revisión | [ ] Tests pasan en CI [ ] Cobertura >= 70% [ ] SonarQube: 0 issues críticos [ ] Spec.md actualizado [ ] Sin TODOs no documentados [ ] Revisado por >= 1 par |

## README.md – Estructura y Contenido
El README.md del repositorio cumple la estructura mínima exigida por la consigna:

| Sección del README | Contenido |
|--|--|
| Descripción del Sistema | Sistema de Generación Óptima de Horarios Académicos (SGOHA) - Solver CSP para currícula flexible. Badges de CI/CD, cobertura y licencia. |
| Tecnologías | Python 3.11, FastAPI, PostgreSQL, React.js, Docker, GitHub Actions, SonarQube. |
| Arquitectura | Diagrama C4 (nivel de contenedores): Frontend React → API REST FastAPI → Motor CSP (Python-Constraint / OR-Tools) → PostgreSQL. Cada capa en contenedor Docker independiente. |
| Instalación y Configuración | git clone → docker-compose up → acceder en localhost:3000. Pasos detallados con variables de entorno requeridas y configuración del solver en config/solver.json. |
| Ejecución de Pruebas | pytest tests/ --cov=src --cov-report=html. Descripción de suites: unitarias (tests/unit/), integración (tests/integration/), CSP (tests/csp/). |
| Contribución | Referencia a CONTRIBUTING.md con el flujo Git Flow, convención de commits semánticos y plantilla de PR. |
| Documentación SDD | Enlace a docs/AGENTS.md y docs/SPEC.md. Descripción de la estructura del directorio docs/. |

## Trazabilidad: Backlog ↔ Commits ↔ Funcionalidades
| Historia | Sprint | Rama GitHub | Commits Clave |
|--|--|--|--|
| US-01 | S1 | feature/US-01-registro-docentes | feat(entities): modelo Teacher con disponibilidad horaria / test(entities): pruebas CRUD docente |
| US-04 | S2 | feature/US-04-no-solapamiento | feat(csp): restricción RC-01 no-solapamiento docente / test(csp): 8 casos de prueba para RC-01 |
| US-06 | S4 | feature/US-06-motor-csp-optimizacion | feat(csp): backtracking con forward-checking / perf(solver): heurística MRV reduce búsqueda 40% |
| US-07 | S5 | feature/US-07-grilla-visual | feat(ui): componente React ScheduleGrid con vista semanal / feat(ui): filtro por docente y aula |
| US-09 | S6 | feature/US-09-exportacion-pdf-excel | feat(export): generación PDF con ReportLab / feat(export): exportación Excel con openpyxl |
| US-11 | S7 | feature/US-11-curriculo-flexible | feat(csp): soporte electivos optativos con múltiples secciones / fix: conflicto docente único en paralelo |
--- 

# ANÁLISIS DE TRADE-OFFS TÉCNICOS Y PROPUESTAS DE MEJORA
## Trade-offs Identificados

| Decisión Técnica | Opción Elegida | Trade-off / Alternativa Descartada |
|--|--|--|
| Algoritmo de búsqueda | Backtracking con heurísticas MRV+LCV: equilibrio entre completitud y rendimiento práctico. | Algoritmos genéticos (mayor flexibilidad pero no garantizan optimalidad) o solvers ILP (óptimos pero más lentos y con mayor curva de aprendizaje para el equipo). |
| Stack tecnológico | Python (FastAPI) + React.js: familiaridad del equipo, ecosistema maduro de librerías CSP (python-constraint, OR-Tools). | Java Spring Boot: mayor rendimiento en producción pero mayor boilerplate. JavaScript full-stack: menor separación de responsabilidades. |
| Base de datos | PostgreSQL relacional: consistencia ACID crítica para integridad de horarios. Esquema claro para reportes. | MongoDB: mayor flexibilidad de esquema pero joins complejos para consultas de horario. Redis: solo como caché complementario. |
| Restricciones blandas | Pesos configurables (weighted sum): simple de entender y ajustar por el administrador institucional. | Optimización multi-objetivo (Pareto): más expresiva pero compleja de implementar y explicar a usuarios no técnicos. |

## Propuestas de Mejora para Versiones Futuras

- v3.0 – IA Generativa para Asistencia: Integrar un chatbot (usando Claude API o GPT-4) que permita al administrador consultar en lenguaje natural: '¿Cuántas horas le quedan disponibles al Prof. García la próxima semana?' y recibir respuestas contextuales del horario generado.
- v3.0 – Aprendizaje Automático para Predicción de Demanda: Usar datos históricos de inscripciones para predecir la demanda de secciones por curso, ajustando automáticamente el número de secciones antes de ejecutar el solver.
- v2.5 – Interfaz de Arrastrar y Soltar (Drag & Drop): Permitir al coordinador ajustar manualmente el horario generado mediante drag & drop, con validación en tiempo real de restricciones duras (el sistema bloquea movimientos que generen conflictos).
- v2.5 – Modo Multi-sede: Extender el CSP para manejar múltiples campus con costos de desplazamiento de docentes entre sedes como restricción blanda adicional.

# Calidad global de los artefactos

El desarrollo del Sistema de Generación Óptima de Horarios Académicos (SGOHA) constituye un ejercicio completo de ingeniería de software aplicada a un problema real de complejidad NP-hard. Las conclusiones más relevantes son:

- La aplicación del enfoque Spec-Driven Development (SDD) demostró ser esencial para un dominio tan restrictivo como el CSP: la formalización en AGENTS.md y SPEC.md antes de la implementación evitó al menos 4 conflictos de interpretación identificados en las sesiones de Sprint Planning (casos límite CL-01 a CL-05).
- La planificación ágil con Jira reveló que el Sprint 4 (Algoritmo de Optimización) es el nodo crítico del proyecto. Las métricas ágiles (Burnup, Burndown, Velocidad y Control) mostraron una desaceleración predecible en ese sprint, validando la importancia de la gestión de riesgos temprana (R-01).
- El análisis económico evidencia que el 87.7% del presupuesto corresponde a recursos humanos, con el mayor costo en perfiles técnicos especializados (arquitecto y desarrolladores backend CSP). Esto subraya que el principal activo de un proyecto de esta naturaleza es el conocimiento algorítmico del equipo.
- La gestión profesional del repositorio GitHub —con Git Flow, commits semánticos, PRs revisados y CI/CD— no solo garantizó la calidad del código sino que proporcionó trazabilidad completa entre las historias de usuario de Jira y las funcionalidades implementadas, permitiendo auditar el progreso del proyecto en cualquier momento.
- Finalmente, el enfoque Green Software adoptado (algoritmos eficientes, infraestructura bajo demanda, minimización de cómputo innecesario) posiciona al SGOHA como una solución técnicamente sólida, económicamente viable y ambientalmente responsable, alineada con los estándares de ingeniería de software del siglo XXI.
