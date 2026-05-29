# Análisis, Modelado y Actualización del Sistema de Generación Óptima de Horarios Académicos
## Análisis y Validación del Problema
### Descripción del problema

La planificación de horarios académicos es uno de los procesos más complejos dentro de una institución educativa debido a la gran cantidad de variables involucradas, restricciones institucionales y dependencias entre recursos académicos.
Actualmente, la asignación manual de horarios puede generar conflictos relacionados con la disponibilidad de docentes, ocupación de aulas, superposición de cursos y distribución ineficiente de recursos. Esto afecta la calidad del servicio educativo y dificulta la toma de decisiones por parte de coordinadores académicos y autoridades universitarias.
El proyecto propone desarrollar una aplicación web basada en tecnologías MERN que permita generar horarios académicos óptimos mediante técnicas de optimización y satisfacción de restricciones (CSP), garantizando coherencia académica y eficiencia operativa.

### Proceso mayor donde se aplica la optimización
Proceso Institucional:
Gestión Académica → Planificación Académica → Generación de Horarios → Matrícula → Ejecución Académica

La optimización se aplica específicamente en la fase de Generación de Horarios Académicos.
Su finalidad es:

- Minimizar conflictos de horarios.
- Optimizar el uso de aulas.
- Distribuir adecuadamente la carga docente.
- Mejorar la experiencia de matrícula de los estudiantes.
- Facilitar la planificación institucional.

### Actores involucrados

| Actor | Descripción |
|--|--|
| Coordinador Académico | Administra horarios, cursos y recursos académicos. |
| Docente | Registra disponibilidad y preferencias. |
| Estudiante | Consulta horarios y realiza matrícula. |
| Administrador del Sistema | Gestiona usuarios y configuraciones. |
| Dirección Académica | Supervisa indicadores y resultados globales. |

### Restricciones críticas
Restricciones docentes: 

- Docente TC: máximo 36 horas semanales.
- Docente MT: máximo 20 horas semanales.
- No puede dictar dos clases simultáneamente.
- Debe respetarse su disponibilidad registrada.

Restricciones de aulas

- Un aula solo puede ser utilizada por una sección a la vez.
- La capacidad del aula debe ser suficiente para la cantidad de estudiantes.
- Debe respetarse el tipo de aula (teórica o laboratorio).

Restricciones estudiantiles

- No debe existir cruce de cursos obligatorios.
- Deben respetarse prerrequisitos.
- Debe cumplirse el mínimo de créditos permitidos.

Restricciones institucionales

- Apertura mínima de sección: 15 estudiantes.
- Capacidad máxima de sección: 30 estudiantes.
- Cumplimiento del calendario académico.

### Dependencias del sistema

- Disponibilidad docente.
- Disponibilidad de aulas.
- Cursos ofertados.
- Cantidad de estudiantes matriculados.
- Restricciones académicas institucionales.
- Configuración de periodos académicos.

### Posibles conflictos

- Docente asignado en dos horarios simultáneos.
- Aula asignada a varias secciones.
- Estudiantes con cursos superpuestos.
- Sobrecarga docente.
- Exceso de estudiantes por aula.
- Incumplimiento de prerrequisitos.

### Indicadores clave de éxito (KPI)

| Indicador | Fórmulas |
|--|--|
| Tasa de conflictos | Conflictos detectados / Total de asignaciones |
| Utilización de aulas | Horas ocupadas / Horas disponibles |
| Cobertura docente | Horas asignadas / Horas requeridas |
| Tiempo de generación | Segundos requeridos para generar horario |
| Satisfacción de restricciones | Restricciones cumplidas / Restricciones totales |
| Aprovechamiento de recursos | Recursos utilizados / Recursos disponibles |

Meta esperada:
- Conflictos = 0
- Cumplimiento de restricciones ≥ 95%
- Utilización de aulas ≥ 80%
- Tiempo de generación ≤ 60 segundos

### Justificación de la GUI
La interfaz gráfica de usuario (GUI) cumple un papel fundamental debido a que permite:

- Registrar información académica de manera intuitiva.
- Visualizar horarios mediante calendarios interactivos.
- Mostrar conflictos detectados automáticamente.
- Facilitar la validación de resultados generados por el motor CSP.
- Permitir ajustes manuales por parte de coordinadores académicos.
- Generar reportes y métricas para la toma de decisiones.

La GUI mejora la usabilidad del sistema y reduce errores operativos durante la planificación académica.

##  Modelado y Fundamentación Técnica
### Representación CSP 

Variables:

- Docentes
- Cursos
- Aulas
- Horarios
- Secciones

Dominios:

- Franjas horarias disponibles
- Aulas disponibles
- Docentes disponibles

Restricciones:

- R1: No superposición de docentes.
- R2: No superposición de aulas.
- R3: No superposición de estudiantes.
- R4: Cumplimiento de carga horaria docente.
- R5: Capacidad máxima de aula.
- R6: Cumplimiento de prerrequisitos.
- R7: Disponibilidad docente.

### Función objetivo

Maximizar:

- Uso eficiente de aulas.
- Cobertura de cursos.
- Satisfacción de preferencias.

Minimizar:

- Conflictos.
- Espacios vacíos.
- Sobrecarga docente.

### Alternativas evaluadas

| Alternativa | Ventajas | Desventajas |
|--|--|--|
| Asignación Manual | Fácil implementación | Alta probabilidad de errores |
|Algoritmo Greedy | Rápido | Puede generar soluciones subóptimas | 
| CSP (Constraint Satisfaction Problem) | Alta calidad de resultados | Mayor complejidad | 
| Programación Lineal | Óptima | Difícil modelado |

Se seleccionó CSP debido a su capacidad para manejar múltiples restricciones simultáneamente.

# Actualización del MVP

Mejoras funcionales 
- Gestión completa de docentes.
- Gestión de aulas.
- Gestión de cursos.
- Registro de disponibilidad.
- Motor de validación de conflictos.
- Generación automática de horarios.
- Dashboard académico.

Mejoras técnicas

- Arquitectura MERN.
- API REST modular.
- Integración con base de datos.
- Componentización React.
- Validaciones backend.
- Optimización de consultas.

Pruebas TDD

- Pruebas unitarias.
- Pruebas de servicios.
- Pruebas de validación de restricciones.
- Pruebas de generación de horarios.

# Gestión Documental y RepositorioControl de versiones

Convención de commits:  
- feat: nueva funcionalidad   
- fix: corrección de errores  
- docs: actualización documental  
- test: incorporación de pruebas  
- refactor: mejora interna de código  

Documentación actualizada

- README.md
- TOC
- Requerimientos funcionales
- Requerimientos no funcionales
- Casos de uso
- Modelo de datos
- Arquitectura del sistema
- Evidencias de prueb