# PRESUPUESTO DEL PROYECTO

El análisis económico contempla todos los costos asociados al desarrollo del SGOHA durante sus 16 semanas (8 sprints) de desarrollo, considerando recursos humanos, infraestructura y costos indirectos.

## Recursos Humanos

| Rol                             | Cantidad | Hrs/semana | Semanas | Total Hrs | Costo (S/.) |
| ------------------------------- | -------- | ---------- | ------- | --------- | ----------- |
| Jefe de Proyecto / Scrum Master | 1        | 20         | 16      | 320       | 10,200      |
| Arquitecto de Software / IA     | 1        | 25         | 16      | 400       | 13,000      |
| Desarrollador Backend (CSP)     | 2        | 30         | 16      | 960       | 12,000      |
| Desarrollador Frontend          | 1        | 20         | 16      | 320       | 10,000      |
| QA / Tester                     | 1        | 15         | 12      | 180       | 4,500       |
| TOTAL RRHH                      | 6        | -          | -       | 2,180 hrs | 49, 700     |

## Infraestructura Tecnológica

| Recurso                            | Tipo  | Costo/mes (S/.) | Meses | Total (S/.) |
| ---------------------------------- | ----- | --------------- | ----- | ----------- |
| Servidor Cloud (AWS EC2 t3.medium) | IaaS  | 120             | 5     | 600         |
| Base de datos PostgreSQL (RDS)     | DBaaS | 80              | 5     | 400         |
| Licencias Jira + Confluence        | SaaS  | 30              | 5     | 225         |
| GitHub (Team)                      | SaaS  | 20              | 5     | 100         |
| Ambiente CI/CD (GitHub Actions)    | SaaS  | 15              | 5     | 75          |
| TOTAL INFRAESTRUCTURA              | -     | -               | -     | 1,400       |

## Costos Indirectos

| Concepto                                 | Estimación             | Total (S/.) |
| ---------------------------------------- | ---------------------- | ----------- |
| Capacitación del equipo (algoritmos CSP) | 2 talleres de 8hrs c/u | 800         |
| Contingencia (10% del total)             | Reserva de riesgo      | 7,070       |
| Materiales y licencias adicionales       | Estimado fijo          | 300         |
| TOTAL INDIRECTOS                         | -                      | 8,170       |

## Costo Total y Evolución por Sprint

| S1          | S2     | S3     | S4     | S5     | S6     | S7     | S8     |
| ----------- | ------ | ------ | ------ | ------ | ------ | ------ | ------ |
| 8,271       | 9,821  | 9,821  | 11,371 | 9,821  | 8,271  | 7,671  | 7,671  |
| Acum: 8,271 | 18,092 | 27,913 | 39,284 | 49,105 | 57,376 | 65,047 | 72,718 |

Costo total estimado del proyecto: S/. 78,070 (RRHH: S/. 68,500 + Infraestructura: S/. 1,400 + Indirectos: S/. 8,170). El sprint de mayor costo es S4 (S/. 11,371) por la intensidad en horas del arquitecto y los desarrolladores backend para el algoritmo de optimización.

## Evaluación de Sostenibilidad – Enfoque Green Software

Aplicando los principios de Green Software Engineering, el SGOHA incorpora:

- Eficiencia computacional: El algoritmo CSP con podas (arc consistency AC-3) reduce el espacio de búsqueda hasta en un 70%, disminuyendo el tiempo de CPU y, por ende, el consumo energético del servidor.
- Infraestructura Cloud con instancias bajo demanda: Uso de AWS EC2 con escalado automático (auto-scaling) para apagar instancias en horarios sin carga, reduciendo el consumo energético hasta en un 40%.
- Datos en regiones cercanas: Servidores en región us-east-1 o sa-east-1 (São Paulo) para minimizar latencia y transferencia de datos, reduciendo emisiones de red.
- Código optimizado: Revisiones de código orientadas a eliminar bucles innecesarios y estructuras de datos ineficientes, con análisis de complejidad documentado en cada PR.
