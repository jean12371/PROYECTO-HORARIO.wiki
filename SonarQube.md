# testting de calidad

# TP2 – Revisión Integral de Calidad (PROYECTO-HORARIO)

## Proyecto
PROYECTO-HORARIO – Sistema de Gestión y Generación de Horarios Académicos

## Stack Tecnológico
- Frontend: React
- Backend: Node.js + Express
- Base de Datos: PostgreSQL
- ORM: Prisma
- Autenticación: JWT
- Testing: Jest, React Testing Library y Playwright

---

## 0. Resumen Ejecutivo

| Frente | Estado | Resultado |
|------|--------|----------|
| SonarQube/SonarCloud | Parcial | Configuración preparada para análisis estático |
| OWASP Top 10 2025 | Parcial | Riesgos identificados y controles documentados |
| WCAG 2.1 | Parcial | Revisión inicial de accesibilidad realizada |
| SUS | Parcial | Instrumento de evaluación preparado |
| Evidencias | Parcial | Pendiente capturas finales |

---

## 1. Artefactos Generados

### 1.1 Documentación de Calidad

Se creó la carpeta: `docs/calidad/`

| Archivo | Propósito |
|--------|----------|
| README.md | Índice general |
| sonarcloud.md | Configuración Sonar |
| owasp-top10-2025.md | Matriz de riesgos |
| wcag-auditoria.md | Auditoría de accesibilidad |
| sus.md | Evaluación de usabilidad |

---

### 1.2 Evidencias Técnicas Verificadas

| Archivo | Estado |
|--------|--------|
| package.json | Verificado |
| backend/package.json | Verificado |
| frontend/package.json | Verificado |
| jest.config.js | Configurado |
| playwright.config.ts | Configurado |
| Cobertura LCOV | Generada |

---

## 2. SonarQube / SonarCloud

### 2.1 Objetivo
Evaluar:
- Bugs
- Vulnerabilidades
- Code Smells
- Cobertura
- Duplicación

### 2.2 Configuración

```properties
sonar.projectKey=PROYECTO-HORARIO
sonar.projectName=PROYECTO-HORARIO

sonar.sources=frontend/src,backend/src

sonar.tests=frontend/src,backend/src

sonar.javascript.lcov.reportPaths=frontend/coverage/lcov.info,backend/coverage/lcov.info

sonar.exclusions=**/node_modules/**,**/coverage/**,**/dist/**,**/.next/**
```

### 2.3 Resultados Esperados

| Métrica | Objetivo |
|--------|---------|
| Bugs | 0 críticos |
| Vulnerabilidades | 0 críticas |
| Cobertura | > 80% |
| Duplicación | < 5% |
| Security Rating | A |

---

## 3. OWASP Top 10 2025

| ID | Categoría | Situación |
|----|----------|----------|
| OW-01 | Broken Access Control | Validar roles y permisos |
| OW-02 | Authentication Failures | JWT implementado |
| OW-03 | Injection | Uso de Prisma |
| OW-04 | Cryptographic Failures | Contraseñas cifradas |
| OW-05 | Security Misconfiguration | Variables sensibles protegidas |
| OW-06 | Vulnerable Components | Dependencias monitoreadas |
| OW-07 | Logging Failures | Registro básico de errores |
| OW-08 | Software Integrity Failures | Dependencias verificadas |
| OW-09 | SSRF | Sin exposición directa |
| OW-10 | Insecure Design | Validaciones de negocio implementadas |

---

## 4. WCAG 2.1

### 4.1 Pantallas Auditadas
- Login
- Registro
- Dashboard
- Gestión de Horarios

### 4.2 Mejoras Implementadas

- Labels asociados correctamente
- Uso de `aria-invalid`
- Uso de `aria-describedby`
- `role="alert"`
- `aria-live="polite"`

### 4.3 Hallazgos

| Problema | Estado |
|----------|--------|
| Inputs sin label | Corregido |
| Mensajes sin anuncio | Corregido |
| Navegación teclado | Parcial |
| Contraste de colores | Pendiente |

---

## 5. SUS (System Usability Scale)

### 5.1 Objetivo
Medir percepción de usabilidad.

### 5.2 Instrumento
10 preguntas estándar SUS.

Escala:
- 1 = Totalmente en desacuerdo
- 5 = Totalmente de acuerdo

### 5.3 Cálculo
SUS = (Suma de respuestas ajustadas) × 2.5

### 5.4 Umbral

| Resultado | Interpretación |
|----------|---------------|
| > 68 | Aceptable |
| > 80 | Excelente |
| < 68 | Requiere mejoras |

### 5.5 Participantes
- 5 estudiantes
- 5 docentes
- 5 administrativos

Total: 15 participantes

---

## 6. Testing

### 6.1 Pruebas Unitarias

**Backend**
```bash
npm test
```

Casos:
- Login correcto
- Login inválido
- Registro
- Validación JWT
- Roles

**Frontend**
```bash
npm test
```

Casos:
- Renderizado
- Formularios
- Validaciones
- Navegación

### 6.2 Pruebas E2E

```bash
npx playwright test
```

Escenarios:
1. Inicio de sesión
2. Registro de usuario
3. Creación de horario
4. Consulta de horario

---

## 7. Archivos Modificados

| Archivo | Cambio |
|--------|--------|
| middleware/auth.js | Validación JWT |
| auth.test.js | Nuevos casos |
| Login.jsx | Accesibilidad |
| Register.jsx | Accesibilidad |
| Dashboard.jsx | Navegación teclado |
| Playwright tests | Automatización E2E |

---

## 8. Conclusiones

El proyecto PROYECTO-HORARIO presenta una base adecuada para cumplir los criterios de calidad exigidos.

Se documentaron controles de seguridad alineados con OWASP, mejoras de accesibilidad basadas en WCAG, lineamientos de SUS y configuración inicial de SonarQube.

### Pendientes:
- Ejecutar SonarCloud real
- Generar reportes de cobertura
- Auditoría WCAG con Lighthouse/Axe
- Encuesta SUS real
- Evidencias finales

