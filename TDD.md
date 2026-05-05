# TDD – PROYECTO HORARIO
## 1. Objetivo del TDD
Definir los casos de prueba que validen el correcto funcionamiento del sistema de gestión de horarios de clases, asegurando calidad, cumplimiento de requerimientos y detección temprana de errores.

## 2. Alcance
El TDD cubre los siguientes módulos del sistema:
- Gestión de Experiencias Educativas (EE) 
- Gestión de Clases 
- Visualización de Horario 
- Persistencia en Base de Datos (MySQL) 

## 3. Estrategia de Pruebas
### Tipos de prueba:
- Pruebas unitarias 
- Pruebas de integración 
- Pruebas funcionales 
- Pruebas de base de datos 

### Herramientas sugeridas:
- Jest + Supertest(Testing nativo en Node.js.)
- PgAdmin PostgreSQL
- npm - Gestión de Dependencias

## 4. Casos de Prueba
### Módulo 1: Experiencias Educativas
Caso de prueba CP-01:
- Nombre: Registrar experiencia educativa 
- Entrada: nombre, profesor 
- Proceso: guardar en BD 
- Resultado esperado: registro almacenado correctamente 
- Resultado alterno: error si campos vacíos 

Caso de prueba CP-02:
- Nombre: Listar experiencias educativas 
- Entrada: consulta a BD 
- Resultado esperado: lista de EE mostrada correctamente 

Caso de prueba CP-03:
- Nombre: Eliminar experiencia educativa 
- Entrada: ID de EE 
- Resultado esperado: eliminación correcta 
### Módulo 2: Gestión de Clases
Caso de prueba CP-04:
- Nombre: Registrar clase 
- Entrada: día, hora inicio, hora fin, salón, EE 
- Resultado esperado: clase registrada en BD 

Caso de prueba CP-05:
- Nombre: Validar solapamiento de horarios 
- Entrada: dos clases con misma hora 
- Resultado esperado: error o restricción 

Caso de prueba CP-06:
- Nombre: Eliminar clase 
- Entrada: ID clase 
- Resultado esperado: eliminación correcta 
### Módulo 3: Visualización del Horario
Caso de prueba CP-07:
- Nombre: Mostrar horario completo 
- Entrada: datos de BD 
- Resultado esperado: vista organizada por días y horas 

Caso de prueba CP-08:
- Nombre: Visualización sin datos 
- Entrada: BD vacía 
- Resultado esperado: mensaje “sin horarios” 
### Módulo 4: Base de Datos
Caso de prueba CP-09:
- Nombre: Conexión a MySQL 
- Entrada: credenciales correctas 
- Resultado esperado: conexión exitosa 

Caso de prueba CP-10:
- Nombre: Error de conexión 
- Entrada: credenciales incorrectas 
- Resultado esperado: mensaje de error 

Caso de prueba CP-11:
- Nombre: Integridad de datos (FK) 
- Entrada: clase con idEE inexistente 
- Resultado esperado: error de integridad 
## 5. Criterios de Aceptación
- Todas las funcionalidades deben ejecutarse sin errores 
- No debe existir solapamiento de clases 
- La base de datos debe mantener consistencia 
- Interfaz debe reflejar correctamente los datos 
## 6. Datos de Prueba
|Campo |Ejemplo|
|--|--|
|nombre EE|	Programación|
|profesor |	Juan Pérez |
|día |	Lunes |
|horaInicio| 	08:00 |
|horaFin |	10:00 |
|salón |	A101 |
## 7. Resultados Esperados
- Sistema permite crear, eliminar y visualizar horarios 
- Datos persisten correctamente en MySQL 
- Validaciones evitan errores lógicos 
## 8. Riesgos
- Fallos en conexión a BD 
- Duplicidad de horarios 
- Datos inconsistentes 
## 9. Conclusión
El TDD permite asegurar que el sistema cumpla su objetivo principal: gestionar horarios académicos de forma estructurada, validada y persistente. Además, facilita detectar errores antes de la implementación completa y mejora la calidad del software.









