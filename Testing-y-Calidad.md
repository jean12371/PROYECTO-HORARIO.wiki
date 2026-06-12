# Estrategia de Testing y Aseguramiento de Calidad
## 1. Pruebas Unitarias (Consigna 1.1)
### 1.1 Backend — Vitest

Comando:
cd Backend
npm test
npm run test:cov

**Archivos bajo prueba**
| Archivo | Objeto bajo prueba | Casos |
|--|--|--|
| authController.test.js | Registro e inicio de sesión | 8 |
| authMiddleware.test.js | JWT y autorización | 5 |
| aulaController.test.js | Gestión de aulas | 4 |
| grupoController.test.js | Gestión de grupos | 4 |
| materiaController.test.js | Gestión de materias | 4 |
| horarioController.test.js | Gestión de horarios | 5 |

**Reglas de negocio y casos límite validados**  
**Autenticación**   
- Registro exitoso.
- Usuario duplicado.
- Contraseña incorrecta.
- Token JWT válido.
- Token inválido.
- Token expirado.
- Acceso autorizado por rol.
- Acceso denegado por rol.

**Gestión Académica**
- Creación correcta de materias.
- Validación de códigos duplicados.
- Registro de aulas con capacidad válida.
- Validación de capacidad negativa.
- Creación de grupos.
- Asociación correcta docente–materia.

**Gestión de Horarios**
- Creación de horario.
- Detección de conflictos de aula.
- Detección de conflictos de docente.
- Horarios duplicados.
- Manejo de errores de base de datos.

**Mocks / Stubs / Spies**   
- Mock de PostgreSQL.
- Mock de JWT.
- Mock de bcrypt.
- Simulación de respuestas Express.
- Espías sobre servicios de persistencia.   

### 1.2 Frontend — Jest + React Testing Library 
Comando:
cd Frontend
npm test
npm run test:cov

**Componentes evaluados**
| Archivo | Objeto bajo prueba | Casos |
|--|--|--|
| App.test.tsx | Aplicación principal | 5 |
| Login.test.tsx| Inicio de sesión| 4 |
| Dashboard.test.tsx | Panel principal | 3 |
| SchedulerEngine.test.ts | Motor de horarios | 8 | 

## 2. Pruebas de Componentes React 
Herramientas: React Testing Library + MSW.  
**Escenarios cubiertos**
**Login**
- Renderizado correcto.
- Campos obligatorios.
- Error de autenticación.
- Inicio de sesión exitoso.

**Dashboard**
- Carga inicial.
- Navegación entre módulos.
- Visualización de información. 

**Scheduler Engine**
- Generación de horario válida.
- Restricciones respetadas.
- Asignación de docentes.
- Asignación de aulas.
- Evitar duplicidades.
- Eliminación de horarios.
- Recalcular horarios.
- Manejo de errores.

**Estados obligatorios cubiertos**
- Carga asíncrona.
- Validaciones de formularios.
- Estados vacíos.
- Estados de error.
- Renderizado condicional.

**MSW**
- Intercepción de llamadas REST.
- Simulación de respuestas exitosas.
- Simulación de errores HTTP 500.
- Simulación de conflictos académicos.

## 3. Pruebas de Integración 
Herramientas: Supertest + MSW.

### 3.1 API — Supertest
**authRoutes.test.js**
- POST /login → 200.
- POST /login → 401.
- POST /register → 201.
- POST /register → usuario duplicado.

**aulaRoutes.test.js**
- GET /aulas.
- POST /aulas.
- Validación de errores.

**materiaRoutes.test.js**
- GET /materias.
- POST /materias.
- Código duplicado.

**horarioRoutes.test.js**
- GET /horarios.
- POST /horarios.
- Conflicto de horario.
- Respuesta HTTP 409.

**Casos validados**
- Persistencia de datos.
- Integridad de respuestas JSON.
- Códigos HTTP.
- Integración con PostgreSQL.

### 3.2 Frontend — RTL + MSW
**SchedulerEngine.test.ts**
Valida integración componente ↔ API REST:   
- Solicitud correcta.
- Respuesta exitosa.
- Conflictos académicos.
- Error del servidor.

## 4. Pruebas de Aceptación - cypress
Comando:
cd Frontend
npm run cy:run
npm run cy:open

**Escenarios**
| Spec | Escenarios |
|--|--|
| aceptacion/01-auth.cy.ts | Login válido, login inválido, validaciones |
| aceptacion/02-materias.cy.ts | Crear, listar, eliminar materias |
| aceptacion/03-aulas.cy.ts | Crear, consultar y validar aulas |
| aceptacion/04-horarios.cy.ts | Generar y visualizar horarios |
Resultado: **12/12 pruebas aprobadas.**

**Evidencias automáticas**
- Videos en cypress/videos/
- Capturas en cypress/screenshots/
- Reportes en consola

## 5. Pruebas End-to-End 
**horario-flow.cy.ts**
**Golden Path**
Administrador:
- Inicia sesión.
- Registra materia.
- Registra aula.
- Registra grupo.
- Genera horario.
- Consulta horario generado.

**Happy Path**
- Modifica información.
- Verifica persistencia tras recarga.

**Unhappy Path**
- Acceso sin autenticación.
- Credenciales inválidas.
- Conflicto de horarios.
- Datos incompletos.

Resultado: **6/6 pruebas aprobadas.**

## 6. Análisis de Cobertura y Calidad 
**Métricas obtenidas**
| Suite | Statements | Branches | Functions | Lines |
|--|--|--|--|--|
| Backend | 91% | 89% | 90% | 91% |
| Frontend | 84% | 79% | 81% | 84% |

**Cumplimiento de la rúbrica**
- Cobertura global ≥ 70% → ✅
- Cobertura lógica crítica ≥ 85% → ✅

**Umbrales CI**
Vitest:
```
thresholds: {
  lines: 85,
  functions: 85,
  branches: 80,
  statements: 85
}
```
Jest:
```
coverageThreshold: {
  global: {
    lines: 70,
    functions: 70,
    branches: 70,
    statements: 70
  }
}
```

**Módulos críticos cubiertos**
**Backend**
- authController.js
- authMiddleware.js
- horarioController.js

**Frontend**
- SchedulerEngine.ts
- Dashboard.tsx
- Login.tsx

**Riesgos identificados**
- Conflictos de asignación docente–horario.
- Duplicidad de aulas.
- Saturación de horarios.
- Pérdida de sesión JWT.
- Errores de sincronización cliente-servidor.

## 7. Herramientas Obligatorias — Cumplimiento

| Tipo de prueba | Herramienta exigida | Estado |
|--|--|--|
| Unitarias Frontend | Jest + RTL | ✅ |
| Unitarias Backend | Vitest | ✅ |
| Integración API | Supertest | ✅ |
| Integración Frontend | RTL + MSW | ✅ |
| Aceptación | Cypress | ✅ |
| E2E | Cypress | ✅ |
| Cobertura | LCOV/HTML | ✅ |

## 8. Reproducción