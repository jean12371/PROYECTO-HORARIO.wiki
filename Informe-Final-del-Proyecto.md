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

**PHCE** es una aplicación de escritorio orientada a estudiantes, diseñada bajo un modelo educativo de currículo flexible para optimizar y estructurar la carga académica semanal.

Permite a los alumnos gestionar dinámicamente sus Experiencias Educativas (EE), modelando la distribución horaria, asignación de aulas e instructores mediante una arquitectura orientada a objetos (POO) estricta y persistencia en bases de datos relacionales.

### Entregables principales

- Gestión de Experiencias Educativas (CRUD completo).
- Asignación de aulas, horarios y docentes.
- Vista general tipo calendario/grilla.
- Persistencia SQL robusta.

---

## 2. Producto y Arquitectura Final

| Componente | Tecnología | Aplicación / Rol |
|------------|------------|-----------------|
| Aplicación de Escritorio | Java (NetBeans IDE Standard) | Interfaz gráfica y controladores de eventos |
| Base de Datos Relacional | MySQL Server | Almacenamiento de datos del sistema |
| Script de Inicialización | SQL (`Horario.sql`) | Creación de esquema, tablas y constraints |
| Motor de Ejecución | Java SE Runtime (.jar) | Ejecución del sistema empaquetado |
| Calidad de Código | POO + Principios SOLID | Estructuración y mantenibilidad |

---

## 3. Resumen de Desempeño

### 3.1 Alcance

| Objetivo | Criterio de Cierre | Cumplimiento |
|----------|-------------------|--------------|
| Agregar Experiencias Educativas | Registro de materias con horario, aula y docente | ✅ Cumplido |
| Eliminar Experiencias Educativas | Eliminación con actualización del horario | ✅ Cumplido |
| Vista General del Horario | Visualización semanal consolidada | ✅ Cumplido |
| Persistencia SQL | Almacenamiento consistente sin colisiones | ✅ Cumplido |
| Control de Complejidad | Complejidad < 10 por método | ✅ Cumplido |

### Restricciones implementadas

- No duplicidad horaria.
- No colisión de aulas.
- No colisión de docentes.
- Encapsulamiento mediante POO.
- Control de acceso a datos.

---

### 3.2 Calidad

| Métrica | Resultado | Objetivo | Estado |
|----------|----------|----------|--------|
| Complejidad de Métodos | < 10 | ≤ 10 | ✅ Aprobado |
| Estilo de Código | CamelCase uniforme | 100% | ✅ Aprobado |
| Documentación | Javadoc en clases principales | Completo | ✅ Aprobado |
| Integridad de BD | Sin errores críticos | 0 fallos | ✅ Aprobado |
| Código Muerto | Eliminado | 0% | ✅ Aprobado |

---

### 3.3 Cronograma: Plan vs Ejecución

| Sprint | Planificado | Real | Entregable |
|--------|------------|------|------------|
| Sprint 1 | 2 semanas | 2 semanas | Diseño OO + UML + SQL base |
| Sprint 2 | 2 semanas | 3 semanas | JDBC + CRUD de Experiencias Educativas |
| Sprint 3 | 2 semanas | 2 semanas | Interfaz final + vista de horario |
| Entrega MVP | 10/06/2026 | 19/06/2026 | Sistema ejecutable (.jar) |

**Variación:** Retraso de 1 semana por configuración de MySQL y JDBC en NetBeans.

---

### 3.4 Costos

| Concepto | Total (S/.) |
|----------|-------------|
| Recursos Humanos | 6,800 |
| Infraestructura (Software Libre) | 0 |
| Costos Indirectos | 650 |
| **Total del Proyecto** | **7,450** |

---

## 4. Variaciones (Plan vs Resultado)

| Dimensión | Resultado Final | Variación | Comentario |
|----------|----------------|----------|------------|
| Alcance | Sistema de horarios de estudiantes | Sin cambios | Alcance mantenido |
| Tiempo | 19/06/2026 | +4 días | Retraso menor por JDBC |
| Costo | S/. 7,450 | -5% | Uso de software libre |

---

## 5. Resumen de Riesgos e Incidentes

### Riesgos materializados

- R002: Desalineación de estándares de código (mitigado con guía unificada).
- R005: Problemas de credenciales en BD (resuelto con configuración estándar).

### Incidentes cerrados

1. Error de conexión MySQL por puertos.
2. Desbordamiento visual en grilla horaria.
3. NullPointerException en métodos complejos (refactorizados).

---

## 6. Gestión de Beneficios y Necesidad de Negocio

### Necesidad de negocio

Los estudiantes requerían una herramienta local para organizar sus horarios académicos sin depender de sistemas centrales saturados.

### Beneficio entregado

- Reducción de errores de horario.
- Simulación de carga académica.
- Organización eficiente del semestre.
- Eliminación de colisiones de aula y docente.

---

## 7. Conclusiones Estratégicas

1. La aplicación de POO permitió modularidad y mantenimiento del sistema.
2. Mantener complejidad < 10 garantiza escalabilidad futura.
3. Se recomienda migrar a bases de datos embebidas (SQLite) para mayor portabilidad.

---

## 8. Evidencia Verificable

| Evidencia | Descripción |
|----------|-------------|
| Código fuente | Carpeta `/src` organizada |
| Base de datos | `Horario.sql` |
| Ejecutable | `Timetable.jar` funcional |

---

## Estado Final del Proyecto

| Estado | Resultado |
|--------|----------|
| Cierre | Aprobado |
| Tipo | MVP de escritorio |
| Calidad | Conforme a POO |
| Recomendación | Migrar a BD embebida o cloud |