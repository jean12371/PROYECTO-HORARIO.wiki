# Documentación de Capacitación (Training Documentation)

**Proyecto:** PROYECTO-HORARIO – Sistema de Gestión y Generación de Horarios Académicos  
**Código del Proyecto:** PFA-TP2-2026-02  
**Curso:** Taller de Proyectos II  
**Carrera:** Ingeniería de Sistemas e Informática  
**Institución:** Universidad Continental  
**Versión:** 1.0  
**Estado:** Final  
**Fecha:** Junio 2026  
**Responsable:** Equipo de Desarrollo – PROYECTO-HORARIO

---

# Historial de Versiones

| Versión | Fecha | Responsable | Descripción |
|----------|--------|-------------|-------------|
| 0.1 | Inicio del proyecto | Equipo de Desarrollo | Creación de la documentación de capacitación. |
| 0.5 | Durante el desarrollo | Equipo de Desarrollo | Actualización del contenido conforme al avance del proyecto. |
| 1.0 | Cierre del proyecto | Project Manager | Versión final aprobada para la entrega del proyecto. |

---

# 1. Objetivo

La presente documentación tiene como finalidad proporcionar al usuario final, al equipo de mantenimiento y a futuros desarrolladores la información necesaria para instalar, configurar, utilizar y mantener correctamente el sistema **PROYECTO-HORARIO**.

Asimismo, busca facilitar la transferencia del conocimiento generado durante el desarrollo del proyecto, reduciendo la curva de aprendizaje y asegurando la continuidad del sistema.

---

# 2. Público Objetivo

La capacitación está dirigida a los siguientes interesados:

Administradores del sistema.
Personal de soporte técnico.
Equipo de mantenimiento del software.
Futuros desarrolladores.
Docente evaluador del proyecto.

---

# 3. Objetivos de la Capacitación

Al finalizar la capacitación, los participantes serán capaces de:

Comprender la arquitectura general del sistema.
Instalar correctamente el proyecto.
Configurar el entorno de desarrollo.
Ejecutar la aplicación localmente.
Administrar los módulos principales.
Comprender la estructura del repositorio.
Ejecutar pruebas del sistema.
Realizar tareas básicas de mantenimiento.

---

# 4. Contenido de la Capacitación

## Módulo 1. Introducción al Proyecto

**Objetivo**

Presentar la finalidad del sistema y el problema que resuelve.

**Temas**

Descripción general del proyecto.
Objetivos.
Alcance.
Funcionalidades principales.
Arquitectura general.

---

## Módulo 2. Arquitectura del Sistema

**Objetivo**

Explicar la estructura tecnológica del proyecto.

**Tecnologías utilizadas**

| Componente | Tecnología |
|------------|------------|
| Frontend | React |
| Backend | Node.js |
| Framework | Express |
| Base de Datos | PostgreSQL |
| ORM | Prisma |
| Autenticación | JWT |
| Control de Versiones | Git y GitHub |

---

## Módulo 3. Instalación del Proyecto

### Requisitos Previos

Node.js
npm
PostgreSQL
Git
Visual Studio Code (opcional)

### Instalación

1. Clonar el repositorio.

bash
git clone <URL_DEL_REPOSITORIO>



2. Instalar dependencias.


bash
npm install



3. Configurar las variables de entorno.

4. Ejecutar las migraciones de Prisma.


bash
npx prisma migrate deploy



5. Ejecutar el proyecto.


bash
npm run dev



---

## Módulo 4. Configuración

Durante la capacitación se explica la configuración de:

Variables de entorno.
Base de datos PostgreSQL.
Prisma.
JWT.
Puertos del servidor.
Dependencias del proyecto.

---

## Módulo 5. Uso del Sistema

Se realiza una demostración práctica de los principales módulos:

Inicio de sesión.
Gestión de usuarios.
Gestión de docentes.
Gestión de cursos.
Gestión de aulas.
Gestión de horarios.
Administración del sistema.

---

## Módulo 6. Testing

Se explica la estrategia de pruebas implementada.

Incluye:

Pruebas unitarias.
Pruebas de integración.
Pruebas funcionales.
Validación de requerimientos.
Corrección de defectos.

---

## Módulo 7. Mantenimiento

Durante esta sesión se presenta:

Organización del código fuente.
Arquitectura por módulos.
Buenas prácticas de desarrollo.
Procedimiento para agregar nuevas funcionalidades.
Gestión de incidencias.
Uso del repositorio GitHub.

---

# 5. Material Entregado

Como apoyo a la capacitación se entrega la siguiente documentación:

Manual Técnico.
Manual de Usuario.
Informe Final del Proyecto.
Registro de Riesgos.
Registro de Incidentes.
Registro de Defectos.
Registro de Impedimentos.
Registro de Supuestos.
Repositorio GitHub.
Código fuente del proyecto.

---

# 6. Metodología

La capacitación se desarrolla mediante:

Exposición teórica.
Demostraciones prácticas.
Ejercicios guiados.
Resolución de preguntas.
Revisión del código fuente.
Navegación por el repositorio.

---

# 7. Resultados Esperados

Al finalizar la capacitación, el equipo responsable del mantenimiento podrá:

Instalar el sistema correctamente.
Configurar el entorno de desarrollo.
Ejecutar el proyecto sin inconvenientes.
Comprender la arquitectura del software.
Identificar los principales módulos.
Resolver incidencias básicas.
Implementar mejoras futuras siguiendo la arquitectura existente.

---

# 8. Recomendaciones

Se recomienda:

Mantener actualizada la documentación técnica.
Actualizar las dependencias periódicamente.
Realizar copias de seguridad de la base de datos.
Ejecutar pruebas antes de cada despliegue.
Mantener actualizado el repositorio GitHub.
Registrar cualquier cambio relevante mediante control de versiones.

---

# 9. Evidencias de Capacitación

| Evidencia | Descripción |
|-----------|-------------|
| Manual Técnico | Documento de arquitectura y desarrollo. |
| Manual de Usuario | Guía para el uso del sistema. |
| Presentación del Proyecto | Material utilizado durante la exposición final. |
| Código Fuente | Repositorio del proyecto. |
| Documentación del Proyecto | Documentos técnicos y administrativos generados durante el desarrollo. |

---

# 10. Estado Final

La documentación de capacitación fue elaborada y revisada como parte del cierre formal del proyecto.

El material generado proporciona la información necesaria para garantizar la transferencia de conocimiento, facilitar el mantenimiento del sistema y apoyar futuras mejoras del proyecto.

---

# 11. Aprobaciones

| Rol | Responsable | Estado |
|------|-------------|--------|
| Project Manager | Jean Carlos Quispe Breña | ✅ Aprobado |
| Equipo de Desarrollo | PROYECTO-HORARIO | ✅ Revisado |
| Docente del Curso | Taller de Proyectos II | Pendiente de validación |
````
