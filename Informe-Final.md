# INFORME FINAL DEL PROYECTO (FINAL PROJECT REPORT)
## PROYECTO-HORARIO
### Sistema de Gestión y Generación de Horarios Académicos

---

## Información General

| Campo | Información |
| :--- | :--- |
| **Proyecto** | PROYECTO-HORARIO |
| **Tipo de proyecto** | Desarrollo de Software Web |
| **Área** | Ingeniería de Sistemas e Informática |
| **Curso** | Taller de Proyectos II |
| **Metodología** | Gestión Adaptativa basada en PMBOK |
| **Modalidad** | Desarrollo Iterativo e Incremental |
| **Repositorio** | PROYECTO-HORARIO |
| **Versión del documento** | 1.0 |
| **Estado** | Final |
| **Fecha** | Junio 2026 |

---

## Historial de Versiones

| Versión | Fecha | Responsable | Descripción |
| :--- | :--- | :--- | :--- |
| 0.1 | Inicio del proyecto | Equipo | Creación del documento |
| 0.5 | Seguimiento | Equipo | Actualización del avance |
| 1.0 | Cierre | Equipo | Versión final aprobada |

---

## 1. Resumen Ejecutivo

El presente documento constituye el Informe Final del proyecto **PROYECTO-HORARIO**, desarrollado como parte del curso **Taller de Proyectos II** de la carrera de Ingeniería de Sistemas e Informática.

El proyecto tuvo como finalidad diseñar e implementar una aplicación web orientada a optimizar la gestión y generación de horarios académicos mediante procesos automatizados, permitiendo reducir conflictos de asignación de docentes, aulas y horarios, además de mejorar la eficiencia operativa de la institución educativa. Durante el desarrollo se aplicó un enfoque adaptativo inspirado en las buenas prácticas del PMBOK, ejecutando iteraciones sucesivas de planificación, desarrollo, pruebas y seguimiento continuo. Esta estrategia permitió gestionar cambios en los requerimientos, controlar riesgos y mantener la calidad del software durante todo el ciclo de vida del proyecto.

Desde la perspectiva de Ingeniería de Software, el proyecto fue tratado como un problema complejo debido a la interacción simultánea entre múltiples restricciones académicas, disponibilidad de recursos, conflictos de horarios y necesidades de los diferentes interesados. La solución implementada requirió integrar aspectos funcionales, técnicos, organizacionales y de calidad para proporcionar un sistema escalable y mantenible. Asimismo, se consideraron estándares y buenas prácticas reconocidas internacionalmente, incluyendo:
* Principios de calidad de software (**ISO/IEC 25010**)
* Recomendaciones de seguridad (**OWASP Top 10**)
* Accesibilidad (**WCAG**)
* Compatibilidad con tecnologías web (**W3C**)
* Criterios de sostenibilidad (**Green Software**)

Como resultado se obtuvo un sistema funcional que centraliza la administración de horarios académicos, facilita la gestión de cursos, docentes y aulas, mejora la planificación institucional y proporciona una base tecnológica preparada para futuras ampliaciones.

---

## 2. Información General del Proyecto

### 2.1 Nombre del Proyecto
**PROYECTO-HORARIO**: Sistema de Gestión y Generación de Horarios Académicos.

### 2.2 Problema Identificado
La elaboración manual de horarios académicos representa un proceso altamente complejo debido a la cantidad de restricciones que deben cumplirse simultáneamente. Entre las principales dificultades identificadas se encuentran:
* Conflictos entre horarios de docentes.
* Doble asignación de aulas.
* Cruce de cursos.
* Errores humanos durante la planificación.
* Alto tiempo requerido para elaborar horarios.
* Escasa trazabilidad de modificaciones.
* Dificultad para realizar reajustes académicos.

Estas limitaciones generan retrasos administrativos, incremento de costos operativos e insatisfacción tanto de docentes como de estudiantes.

### 2.3 Solución Implementada
Se desarrolló una aplicación web que automatiza la administración de horarios académicos mediante módulos especializados para la gestión de usuarios, docentes, cursos, aulas, horarios, asignaciones y la administración general del sistema. La solución permite centralizar la información académica, reducir errores operativos y mejorar la planificación institucional mediante una interfaz web moderna y un backend estructurado.

---

## 3. Objetivos del Proyecto

### Objetivo General
* Desarrollar un sistema web que permita gestionar y generar horarios académicos de forma eficiente, reduciendo conflictos y optimizando el uso de los recursos institucionales.

### Objetivos Específicos
* Automatizar la creación y administración de horarios.
* Centralizar la información académica.
* Mejorar la asignación de docentes y aulas.
* Facilitar el mantenimiento de la información.
* Reducir tiempos administrativos.
* Garantizar la integridad de los datos.
* Proporcionar una plataforma escalable para futuras mejoras.

---

## 4. Alcance Ejecutado

El proyecto alcanzó los objetivos establecidos durante la planificación mediante el desarrollo e integración de los principales módulos funcionales del sistema. Entre los entregables implementados se incluyen:
* Sistema de autenticación y control de acceso.
* Gestión de usuarios, docentes, cursos y aulas.
* Administración de horarios académicos.
* Interfaz web para operaciones administrativas.
* Base de datos relacional para almacenamiento de información.
* Documentación técnica y funcional del proyecto.
* Repositorio con control de versiones.

El alcance ejecutado permitió cubrir los requerimientos funcionales definidos y sentó las bases para futuras funcionalidades, como algoritmos avanzados de optimización, reportes analíticos y notificaciones automatizadas.

---

## 5. Cumplimiento de Requerimientos

### 5.1 Gestión de Requerimientos
Durante la fase de planificación se identificaron y documentaron los requerimientos funcionales y no funcionales, los cuales fueron refinados de manera iterativa conforme avanzó el proyecto. Esta estrategia permitió adaptar el desarrollo a nuevas necesidades detectadas durante las revisiones con los interesados, manteniendo la alineación con los objetivos del proyecto y reduciendo el impacto de cambios sobre la arquitectura del sistema. El seguimiento se realizó mediante un proceso continuo de planificación, implementación, verificación y validación.

### 5.2 Cumplimiento de Requerimientos Funcionales

| Código | Requerimiento | Estado |
| :--- | :--- | :--- |
| **RF-01** | Autenticación de usuarios | Cumplido |
| **RF-02** | Gestión de usuarios | Cumplido |
| **RF-03** | Gestión de docentes | Cumplido |
| **RF-04** | Gestión de cursos | Cumplido |
| **RF-05** | Gestión de aulas | Cumplido |
| **RF-06** | Gestión de horarios académicos | Cumplido |
| **RF-07** | Administración del sistema | Cumplido |
| **RF-08** | Persistencia de datos | Cumplido |

El cumplimiento de estos requerimientos permitió disponer de una plataforma funcional para la administración integral de la información académica y la generación de horarios.

### 5.3 Cumplimiento de Requerimientos No Funcionales
Se consideraron los siguientes atributos de calidad durante el desarrollo del proyecto, incorporados desde las primeras iteraciones para minimizar riesgos técnicos:
* Seguridad de la información
* Disponibilidad del sistema
* Integridad de los datos
* Mantenibilidad y Escalabilidad
* Usabilidad y Accesibilidad
* Rendimiento y Compatibilidad entre navegadores

---

## 6. Gestión del Proyecto

### 6.1 Metodología Aplicada
El proyecto se gestionó utilizando un enfoque adaptativo inspirado en el **PMBOK**, caracterizado por ciclos iterativos de planificación, ejecución, seguimiento y mejora continua. Cada iteración permitió refinar requerimientos, implementar funcionalidades incrementales, detectar riesgos tempranamente, incorporar la retroalimentación del equipo y validar entregables antes de la siguiente iteración.

### 6.2 Gestión del Alcance
El alcance fue controlado mediante la definición de entregables claramente identificados y revisiones periódicas. Las solicitudes de cambio fueron evaluadas considerando su impacto técnico, tiempo requerido, complejidad, riesgos asociados y beneficio para los interesados, evitando de esta manera el crecimiento descontrolado del alcance (*Scope Creep*).

### 6.3 Gestión del Cronograma
El cronograma se organizó mediante iteraciones de desarrollo que abarcaron las siguientes fases:

| Fase | Resultado |
| :--- | :--- |
| **Inicio** | Definición del problema |
| **Planificación** | Levantamiento de requerimientos |
| **Diseño** | Arquitectura y modelo de datos |
| **Desarrollo** | Implementación incremental |
| **Pruebas** | Validaciones funcionales |
| **Cierre** | Documentación final |

El seguimiento continuo permitió identificar retrasos oportunamente y aplicar acciones correctivas sin afectar significativamente la planificación general.

### 6.4 Gestión de Costos
Debido al carácter académico del proyecto, no se manejó un presupuesto financiero formal; sin embargo, se realizó una gestión eficiente de los recursos disponibles utilizando herramientas de software libre para reducir costos. Los principales recursos utilizados fueron: tiempo del equipo de desarrollo, infraestructura tecnológica, herramientas de desarrollo, servicios de control de versiones y entornos de pruebas.

---

## 7. Arquitectura del Sistema

### 7.1 Arquitectura General
La solución adopta una arquitectura **cliente-servidor**, separando la lógica de presentación, la lógica de negocio y la persistencia de datos para facilitar el mantenimiento, la escalabilidad y la reutilización de componentes. Componentes clave: Frontend, Backend, Base de Datos, Servicios de Autenticación y API REST.

### 7.2 Frontend
La capa de presentación proporciona una interfaz intuitiva para los usuarios administrativos diseñada bajo principios de usabilidad y accesibilidad. Responsabilidades clave:
* Gestión de formularios.
* Visualización de información.
* Validación básica de datos.
* Comunicación con la API.
* Navegación entre módulos.

### 7.3 Backend
Concentra la lógica de negocio del sistema, estructurada en controladores, servicios y acceso a datos para favorecer la mantenibilidad del proyecto. Responsabilidades clave:
* Validación de reglas de negocio.
* Procesamiento de solicitudes.
* Gestión de autenticación y administración de permisos.
* Persistencia de información y comunicación con la base de datos.

### 7.4 Base de Datos
Almacena de forma estructurada la información correspondiente a usuarios, docentes, cursos, aulas, horarios y asignaciones. El modelo relacional implementado garantiza la integridad referencial y reduce la redundancia de información.

---

## 8. Tecnologías Utilizadas

| Categoría | Tecnología |
| :--- | :--- |
| **Frontend** | React |
| **Backend** | Node.js |
| **Framework Backend** | Express |
| **Base de Datos** | PostgreSQL |
| **ORM** | Prisma |
| **Control de versiones** | Git |
| **Repositorio** | GitHub |
| **Gestión de dependencias** | npm |
| **Autenticación** | JWT |
| **Documentación** | Markdown |

La selección tecnológica se realizó considerando criterios de mantenibilidad, escalabilidad, disponibilidad de documentación y amplia adopción en la industria.

---

## 9. Gestión de la Calidad del Proyecto

### 9.1 Enfoque de Calidad
La calidad fue considerada de forma transversal a lo largo del ciclo de vida del proyecto. En lugar de limitarse a una etapa final de pruebas, se aplicó un proceso continuo de aseguramiento y control de calidad en cada iteración del desarrollo (revisión de código, validación de historias de usuario y verificación de requisitos). Esto redujo la deuda técnica, minimizó retrasos por errores y aseguró el cumplimiento de las expectativas.

### 9.2 Calidad basada en ISO/IEC 25010
Se adoptó la norma **ISO/IEC 25010** como referencia técnica integral para la evaluación del sistema:

| Característica | Aplicación en el proyecto |
| :--- | :--- |
| **Adecuación funcional** | Los módulos implementados satisfacen los requerimientos funcionales definidos para la gestión académica. |
| **Eficiencia del desempeño** | Se optimizó el acceso a la base de datos y la comunicación cliente-servidor para reducir tiempos de respuesta. |
| **Compatibilidad** | El sistema fue diseñado para funcionar en los principales navegadores modernos mediante tecnologías web estándar. |
| **Usabilidad** | Interfaz intuitiva con una estructura de navegación clara y formularios de fácil comprensión. |
| **Fiabilidad** | Mecanismos de validación de datos y manejo de errores para garantizar un funcionamiento estable. |
| **Seguridad** | Autenticación basada en JWT, control de acceso y validaciones en cliente y servidor. |
| **Mantenibilidad** | Arquitectura modular que facilita la incorporación de nuevas funcionalidades y la corrección de incidencias. |
| **Portabilidad** | Despliegue en distintos entornos compatibles con Node.js y PostgreSQL con cambios mínimos de configuración. |

### 9.3 Control de Calidad
Se ejecutó de forma continua mediante: revisión de código fuente, validación de historias de usuario, pruebas funcionales, corrección de defectos, verificación de criterios de aceptación y revisión de documentación técnica. Cada iteración concluyó con una revisión de entregables antes de iniciar el siguiente incremento.

---

## 10. Gestión de Seguridad

### 10.1 Aplicación de OWASP Top 10
Para reducir la exposición a vulnerabilidades web comunes, se aplicaron las siguientes medidas basadas en **OWASP Top 10**:
* Autenticación mediante **JSON Web Token (JWT)**.
* Validación de entradas en formularios y servicios.
* Restricción de acceso según roles y permisos protegidos.
* Manejo adecuado de errores para evitar la exposición de información sensible.
* Uso de consultas gestionadas mediante ORM (Prisma) para disminuir el riesgo de inyección SQL.

### 10.2 Protection de Datos
La solución incorpora mecanismos orientados a preservar la confidencialidad, integridad y disponibilidad de la información mediante el control de autenticación, gestión de sesiones, restricción de privilegios, validación de credenciales y separación estricta entre la lógica de negocio y el acceso a datos.

---

## 11. Accesibilidad y Cumplimiento de Estándares Web

### 11.1 Cumplimiento de WCAG
Inspirado en las pautas de las **Web Content Accessibility Guidelines (WCAG)**, el diseño de la interfaz destaca por:
* Organización clara del contenido.
* Etiquetas descriptivas para formularios.
* Navegación consistente entre módulos.
* Contraste adecuado en los elementos visuales.
* Mensajes de error comprensibles para el usuario.

### 11.2 Cumplimiento de W3C
El desarrollo del frontend se realizó utilizando tecnologías web estandarizadas (HTML, CSS y JavaScript modernos), garantizando compatibilidad entre navegadores y dispositivos y facilitando la evolución futura del sistema.

---

## 12. Green Software y Sostenibilidad

### 12.1 Principios Aplicados
El proyecto incorpora criterios de sostenibilidad mediante decisiones técnicas orientadas a optimizar el uso de recursos computacionales: reutilización de componentes, modularización del código, optimización de consultas a la base de datos, uso de herramientas de código abierto y reducción de dependencias innecesarias.

### 12.2 Impacto Ambiental
A través de la digitalización de procesos administrativos relacionados con la planificación académica, se reducen recursos físicos al lograr:
* Disminución del uso de documentos impresos.
* Reducción de tareas manuales repetitivas.
* Optimización del tiempo del personal administrativo.
* Menor necesidad de reprocesar horarios por errores humanos.

---

## 13. Gestión de Riesgos del Proyecto

### 13.1 Plan de Gestión de Riesgos
Siguiendo el área de conocimiento *Project Risk Management* del **PMBOK**, se ejecutó un proceso continuo de identificación, análisis cualitativo, priorización, definición de responsables, planificación de respuestas, seguimiento y cierre de riesgos en reuniones periódicas.

### 13.2 Registro Resumido de Riesgos

| ID | Riesgo | Categoría | Probabilidad | Impacto | Prioridad | Responsable | Estrategia de respuesta | Estado |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **R-01** | Cambios frecuentes en los requerimientos | Gestión | Alta | Alto | Crítico | Project Manager | Validación continua con el Product Owner y actualización del backlog | Cerrado |
| **R-02** | Retraso en el desarrollo debido a la carga académica | Cronograma | Media | Alto | Alta | Scrum Master | Redistribution de tareas y seguimiento semanal | Cerrado |
| **R-03** | Conflictos durante la integración del código | Técnico | Media | Medio | Media | Líder Backend | Uso de ramas Git y revisión de Pull Request | Controlado |
| **R-04** | Errores en la conexión con PostgreSQL | Técnico | Baja | Alto | Media | Backend Developer | Revisión del esquema Prisma y variables de entorno | Cerrado |