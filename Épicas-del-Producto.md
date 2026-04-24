# Desarrollo de Épicas del Producto
## Definición de épicas
Las épicas representan conjuntos de funcionalidades de alto nivel que agrupan requerimientos relacionados del sistema. Estas permiten organizar el Product Backlog y facilitan la planificación incremental del desarrollo bajo el enfoque ágil Scrum.

## Lista de épicas del sistema
### ÉPICA E1 — Gestión de usuarios y autenticación
El sistema debe permitir la gestión de usuarios mediante mecanismos de registro, autenticación y control de acceso basado en roles.

#### Actores:
Administrador, docente, estudiante, coordinador
#### Funcionalidades principales:
 - Registro de usuarios 
 - Inicio de sesión (login) 
 - Gestión de roles (admin, docente, estudiante) 
 - Recuperación de contraseña 
 - Control de acceso a funcionalidades 
#### Criterios de aceptación:
 - El sistema permite el acceso solo a usuarios autenticados 
 - Se restringe el acceso según el rol del usuario 
 - Las credenciales se almacenan de forma segura 
 - La sesión del usuario se gestiona correctamente 

### ÉPICA E2 — Gestión de información académica
El sistema debe permitir el registro, edición y administración de la información académica necesaria para la generación de horarios.
#### Actores:
Administrador
#### Funcionalidades principales:
 - Registro de estudiantes, docentes, cursos y aulas 
 - Edición y eliminación de registros 
 - Validación de datos ingresados 
#### Criterios de aceptación:
 - Los registros se almacenan correctamente en la base de datos 
 - No se permite duplicidad de información 
 - Los datos obligatorios son validados 
 - Se pueden actualizar y eliminar registros sin errores 

### ÉPICA E3 — Matrícula académica
El sistema debe permitir a los estudiantes realizar su matrícula con validación automática de restricciones académicas.
#### Actores:
Estudiante
#### Funcionalidades principales:
 - Selección de cursos 
 - Validación de prerrequisitos 
 - Control de créditos por ciclo 
 - Confirmación de matrícula 
#### Criterios de aceptación:
 - El sistema valida prerrequisitos antes de permitir la matrícula 
 - Se respeta el límite de créditos permitido 
 - Se muestran mensajes de error en caso de inconsistencias 
 - La matrícula se registra correctamente 

### ÉPICA E4 — Generación automática de horarios
El sistema debe generar horarios académicos de manera automática, considerando restricciones académicas y operativas.
#### Actores:
Coordinador académico
#### Funcionalidades principales:
 - Generación automática de horarios 
 - Aplicación de restricciones (docente, aula, horario) 
 - Detección de conflictos 
 - Modificación manual de horarios 
#### Criterios de aceptación:
 - No existen conflictos en la asignación de horarios 
 - Se respeta la disponibilidad de docentes y aulas 
 - El sistema genera resultados en tiempo eficiente 
 - Permite ajustes con validación automática 

### ÉPICA E5 — Visualización de horarios
El sistema debe permitir visualizar los horarios generados de forma gráfica e interactiva.
#### Actores:
Todos los usuarios
#### Funcionalidades principales:
 - Visualización en formato calendario semanal 
 - Filtros por docente, curso y aula 
 - Visualización personalizada según usuario 
#### Criterios de aceptación:
 - El horario se muestra correctamente 
 - Los filtros funcionan sin errores 
 - La interfaz es clara y fácil de usar 
 - Compatible con diferentes dispositivos 

### ÉPICA E6 — Reportes y exportación
El sistema debe permitir generar reportes del estado de los horarios y exportarlos en diferentes formatos.
#### Actores:
Administrador, coordinador
#### Funcionalidades principales:
 - Exportación de horarios en PDF y Excel 
 - Reportes de carga docente 
 - Reportes de uso de aulas 
#### Criterios de aceptación:
 - Los reportes se generan correctamente 
 - Los archivos exportados son legibles 
 - La información coincide con los datos del sistema 
 - El tiempo de generación es adecuado 

