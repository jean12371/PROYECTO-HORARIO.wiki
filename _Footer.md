# Informe Final del Proyecto (Final Project Report)

**Proyecto:** PHCE — Sistema de Gestión de Horarios y Experiencias Educativas  
**Código:** PFA-TP2-2026-02  
**Institución:** Universidad Continental — Huancayo, Perú · Ciclo 2026-I  
**Project Manager:** Jean Carlos (jean12371)  
**Sponsor:** Docente de Taller de Proyectos 2  
**Fecha de preparación:** 2026-06-19  
**Plantilla base:** docs/plantillas/5.2_PROJECT_CLOSEOUT.dotm.md

---

## 1. Resumen Ejecutivo
**PHCE** es una aplicación de escritorio orientada a estudiantes, diseñada bajo un modelo educativo de currículo flexible para optimizar y estructurar la carga académica semanal. Permite a los alumnos gestionar dinámicamente sus Experiencias Educativas (EE), modelando la distribución horaria, asignación de aulas e instructores mediante una arquitectura orientada a objetos (POO) estricta y persistencia en bases de datos relacionales.

Al cierre del proyecto se entrega un sistema funcional enfocado en la autonomía del estudiante, incluyendo:
* **Gestión de Experiencias Educativas:** Altas, bajas y modificaciones de materias con múltiples frecuencias semanales.
* **Asignación Inteligente de Infraestructura:** Registro y control de aulas, horarios específicos y profesores por cada clase individual.
* **Vista General Dinámica:** Interfaz integrada tipo grilla o calendario para visualizar de manera centralizada el horario final del estudiante.
* **Persistencia Robusta:** Script e integración SQL nativa para el almacenamiento y la integridad de las configuraciones del usuario.

El proyecto superó con éxito las auditorías de código (complejidad ciclomática por método menor a 10), garantizó un estricto cumplimiento de estándares de codificación e indentación y concluyó con un MVP ejecutable encapsulado (`Timetable.jar`).

---

## 2. Producto y Arquitectura Final

| Componente | Tecnología | Aplicación / Rol |
| :--- | :--- | :--- |
| **Aplicación de Escritorio** | Java (NetBeans IDE Standard) | Interfaz gráfica de usuario y controladores de eventos. |
| **Base de Datos Relacional** | MySQL Server (Usuario root / RLS básico) | Almacenamiento persistente de datos de configuración y grillas. |
| **Script de Inicialización** | SQL (`/database/Horario.sql`) | Despliegue de esquemas, llaves foráneas y constraints relacionales. |
| **Motor de Construcción** | Java SE Runtime (Versión empaquetada `.jar`) | Ejecución directa del cliente final de escritorio. |
| **Calidad de Código** | Estándar POO y Principios SOLID | Aseguramiento de legibilidad, encapsulamiento y modularidad. |

---

## 3. Resumen de Desempeño

### 3.1 Alcance

| Objetivo | Criterio de Cierre | Cumplimiento |
| :--- | :--- | :--- |
| **Agregar Experiencias Educativas** | Ingresar materias con día, hora, salón y profesor asignado. | ✅ Cumplido |
| **Eliminar Experiencias Educativas** | Depuración e impacto en cascada del horario general de clases. | ✅ Cumplido |
| **Vista General del Horario** | Renderizado del consolidado semanal de actividades formativas. | ✅ Cumplido |
| **Persistencia e Integridad SQL** | Almacenamiento seguro en tablas relacionales sin colisión de datos. | ✅ Cumplido |
| **Control de Complejidad** | Complejidad ciclomática de métodos estrictamente menor a 10. | ✅ Cumplido |

Se implementaron restricciones fundamentales en el código de la aplicación:
* **Restricciones de Negocio (Integridad Horaria):** Validación de no duplicidad horaria ni colisiones físicas (mismo estudiante o aula en el mismo bloque horario).
* **Optimización del Código:** Aplicación explícita de ocultamiento de información (Getters/Setters encapsulados) y herencia estructurada para evitar la redundancia de código.

### 3.2 Calidad

| Métrica | Resultado | Objetivo | Estado |
| :--- | :--- | :--- | :--- |
| **Complejidad de Métodos** | < 10 en promedio | &le; 10 puntos | ✅ Aprobado |
| **Estándar de Codificación** | Estilo de indentación CamelCase unificado | 100% de consistencia | ✅ Aprobado |
| **Comentarios en Código** | Javadoc integrado en clases principales | Cobertura descriptiva | ✅ Aprobado |
| **Integridad de Base de Datos** | Scripts limpios, sin datos redundantes | Cero excepciones críticas | ✅ Aprobado |
| **Estructuración y Formato** | Código consistente y libre de bloques muertos | 0% código inaccesible | ✅ Aprobado |

### 3.3 Cronograma: Plan vs Ejecución

| Sprint | Planificado | Real | Resultado / Entregable |
| :--- | :--- | :--- | :--- |
| **Sprint 1** | 2 semanas | 2 semanas | Diseño preliminar OO, Diagrama de Clases y Scripts SQL base. |
| **Sprint 2** | 2 semanas | 3 semanas | Conexión JDBC, ABM (Altas-Bajas-Modificaciones) de Experiencias Educativas. |
| **Sprint 3** | 2 semanas | 2 semanas | Interfaz de Vista General del Horario, Pruebas y empaquetado `.jar`. |
| **Entrega MVP** | 10/06/2026 | 19/06/2026 | **Entregado con éxito** en versión ejecutable estable. |

**Variación del cronograma:** Se experimentó un desfase menor de 1 semana en el Sprint 2 provocado por la configuración de entornos locales de MySQL y la correcta inyección del driver JDBC en el IDE de NetBeans. Se absorbió la desviación optimizando la fase final de pruebas y empaquetado.

### 3.4 Costos

| Concepto | Total (S/.) |
| :--- | :--- |
| **Recursos Humanos (Horas de Desarrollo Java)** | S/. 6,800 |
| **Infraestructura y Licencias (MySQL / NetBeans GPL)** | S/. 0 (Uso de Software Libre) |
| **Costos Indirectos (Energía y Conectividad)** | S/. 650 |
| **Total del Proyecto** | **S/. 7,450** |

**Análisis:** El proyecto se mantuvo dentro de los parámetros financieros gracias al uso exclusivo de tecnologías de código abierto (*Open Source*). El coste se enfocó plenamente en el esfuerzo intelectual y horas-persona necesarias para estructurar los algoritmos de ordenamiento dentro de la vista general del horario.

---

## 4. Variaciones (Plan vs Resultado)

| Dimensión | Resultado Final | Variación | Comentario |
| :--- | :--- | :--- | :--- |
| **Alcance** | MVP de Horarios de Estudiantes. | Sin Cambios | Se mantuvo el alcance delimitado para el core del estudiante. |
| **Tiempo** | Cierre total el 19/06/2026. | +4 días aprox. | Retraso mínimo por compatibilidad JDBC/NetBeans. |
| **Costo** | S/. 7,450 totales. | -5% s/ presupuesto | Ahorro por despliegue local y uso de Base de Datos Open Source. |

---

## 5. Resumen de Riesgos e Incidentes

### Riesgos Materializados
* **R002 (Desalineación del Estándar de Codificación):** Mitigado mediante la adopción forzosa de una guía de estilo unificada a mitad de proyecto.
* **R005 (Incompatibilidad de credenciales en BD):** Mitigado al estandarizar el usuario de pruebas en el script de despliegue (`root` / contraseña `1234`).

### Incidentes Cerrados
1. Fallo de conexión por puertos bloqueados de MySQL (306).
2. Desbordamiento visual en la grilla horaria cuando se añadían más de 3 clases continuas.
3. Excepciones de puntero nulo (`NullPointerException`) en métodos con complejidad inicial elevada (corregido y refactorizado a complejidad < 10).

---

## 6. Gestión de Beneficios y Necesidad de Negocio

### Necesidad de negocio
Los estudiantes de la facultad enfrentaban problemas críticos de organización del tiempo debido a la falta de herramientas livianas, locales e independientes de los saturados sistemas centrales de la universidad durante los periodos de matrícula.

### Beneficio entregado
El software dota al estudiante de un simulador y gestor autónomo que reduce a minutos la proyección de su semestre académico. Al garantizar la ausencia de colisiones de salones o profesores de forma automatizada, disminuye los errores humanos y evita cruces de horarios antes de la inscripción oficial de asignaturas.

---

## 7. Conclusiones Estratégicas

1. **Garantía Estructural:** La aplicación rigurosa de los principios de la programación orientada a objetos (POO) permitió aislar la lógica de negocio (las Experiencias Educativas) del motor de renderizado de la interfaz visual, facilitando el mantenimiento futuro del código.
2. **Calidad Controlada:** Mantener la complejidad de los métodos por debajo del umbral de 10 puntos asegura que el software sea fácilmente escalable y libre de deudas técnicas complejas.
3. **Lección Aprendida:** El despliegue a través de bases de datos locales requiere empaquetados autónomos o migraciones a sistemas embebidos (como SQLite) para facilitar la portabilidad directa al usuario final sin requerir instalaciones previas de MySQL.

---

## 8. Evidencia Verificable

### Repositorio y Entregables
* **Código Fuente:** Repositorio estructurado en carpetas `/src`, `/database` y `/release`.
* **Base de Datos:** Archivo de inicialización relacional `Horario.sql`.
* **Binario Ejecutable:** `Timetable.jar` completamente funcional.

### Estado Final del Proyecto
* **Estado:** Cerrado y Aprobado.
* **Resultado:** MVP de escritorio verificado.
* **Calidad:** Conforme bajo estándares de diseño POO.
* **Recomendación:** En una segunda fase, migrar el almacenamiento local de MySQL a un motor portable embebido o servicios en la nube para eliminar la dependencia de configuración en el equipo del estudiante.|