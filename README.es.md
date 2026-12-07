<img src="assets/banner.webp" width="100%" alt="Banner de multi-tenant-asset-register"/>

<p align="center"><a href="README.md">English</a> · <b>Español</b></p>

# Multi-Tenant Asset Register

Una plataforma multi-tenant que consolida inventarios de inmovilizado del sector público a partir de décadas de
fuentes heterogéneas, valora y amortiza cada activo con un rastro auditable, y sustituye un
sistema contable de escritorio heredado **cuadrando sus cifras al céntimo**. Desarrollada en **Intervalor Data**
(2026).

> Este repositorio es un **caso de estudio más una reimplementación clean-room** de patrones seleccionados.
> No contiene código, datos, nombres ni detalles de infraestructura del cliente. Todos los datos de ejemplo son sintéticos.

---

## Contexto

- Las administraciones públicas locales deben llevar un inventario, definido por ley, de todo lo que poseen
  (edificios, terrenos, viales, vehículos, mobiliario, patrimonio histórico), valorado, amortizado y conciliado
  con su contabilidad.
- En la práctica, ese inventario vivía en hojas de cálculo, escrituras escaneadas, una base de datos Access antigua y, en
  muchas organizaciones, una **aplicación de escritorio heredada de hace décadas** cuyo formato de fichero y
  reglas de cálculo eran la única especificación.
- Cada organización es un tenant independiente con su propio plan de cuentas, tablas de vida útil e
  histórico. Los informes se montaban a mano.
- Sustituir el sistema heredado solo era aceptable si las cifras de cierre de ejercicio salían **idénticas**:
  un auditor compara totales, no intenciones.

## Mi papel

Arquitecto y desarrollador principal, de principio a fin: modelo de datos, ETL, motor de valoración, almacenamiento
multi-tenant, back office web, seguridad, empaquetado y operación en producción. Trabajé con los
expertos en valoración y el equipo de contabilidad para convertir sus criterios en código, y con los datos de cada
tenant para que las migraciones cuadraran. **~1.100 commits en ~8 meses, 29 registros de decisión.**

## Arquitectura

```mermaid
flowchart LR
  S1[Hojas de cálculo<br/>Access · ficheros de BD heredados] --> X[~20 extractores]
  S2[Escrituras escaneadas y PDF] -->|OCR + LLM local| X
  S3[Registros públicos<br/>catastro · callejeros] -->|REST| X
  X --> T[Transformación<br/>normalizar · deduplicar · validar]
  T --> DB[(Almacén del tenant<br/>fichero SQLite o esquema PG)]
  DB --> E[Motor de valoración<br/>amortización · revalorización]
  E --> DB
  DB --> W[Back office FastAPI<br/>RBAC · módulos por tenant]
  DB --> R[Informes y exportaciones<br/>Word · Excel · etiquetas]
  DB --> P[Portal de transparencia estático]
  C[Capa de dialecto SQL] -.-> DB
```

**Por qué esta forma:** el producto empezó como una app SQLite de un solo fichero que además se podía entregar a un
tenant como ejecutable de Windows. Cuando el servicio tuvo que alojar decenas de tenants en un mismo servidor,
mantuve el SQL directo y añadí una **capa de dialecto mínima** que ejecuta las mismas sentencias en PostgreSQL,
con un esquema por tenant. ~1.200 puntos de llamada SQL en ~90 ficheros pasaron al nuevo motor sin
reescribirse, y el modo de un solo fichero sigue funcionando para despliegues on-premise.

## Decisiones clave

| Decisión | Alternativa descartada | Por qué |
|---|---|---|
| Un esquema por tenant (`SET search_path`) | Tablas compartidas con una columna `tenant_id` | Se corresponde 1:1 con el modelo original de un fichero por tenant, así que las consultas no cambiaron; una fuga entre tenants necesita algo más que olvidar un `WHERE` |
| Traducción del dialecto SQL en tiempo de ejecución | Reescritura completa con un ORM, o dos dialectos SQL escritos a mano | ~1.200 sentencias en bruto; reescribir con un ORM suponía meses de riesgo y dos dialectos, una divergencia permanente |
| `Decimal`, redondeo half-up al céntimo, convención de meses del sistema heredado | Floats y el redondeo por defecto de la biblioteca | Los totales del sistema heredado eran la prueba de aceptación; una desviación de un céntimo por activo es una auditoría fallida |
| Cada cifra lleva una *memoria de cálculo* (origen de cada dato, regla aplicada) | Un número más documentación en otro sitio | Las valoraciones deben justificarse; la memoria responde a "¿por qué este número?" sin leer código |
| Los saldos de un cierre aprobado se cargan, no se recalculan | Recalcularlo todo con el nuevo motor | El inventario debe coincidir con unas cuentas que ya se aprobaron |
| Acceso de soporte del proveedor mediante tokens firmados con RS256 | Una fila de superadministrador sembrada en la base de datos de cada tenant | No queda ninguna credencial en el cliente que se pueda leer o atacar por fuerza bruta offline; la clave privada nunca sale del proveedor |
| La misma pila de contenedores en un servidor on-premise, la nube aplazada | Base de datos gestionada en la nube desde el primer día | La elección de proveedor cloud sigue abierta; con la misma pila, mudarse más adelante es un volcado de base de datos, no un rediseño |
| Feature flags por tenant para los módulos opcionales | Builds separados por cliente | Un único código base; los módulos se venden y se activan por tenant |

## Resultados

| Área | Antes | Después |
|---|---|---|
| Migraciones desde el sistema heredado | — | **Más de 15 tenants** migrados, cada uno conciliado al céntimo por cuenta (coste, amortización acumulada, valor neto) |
| Tenants en un servidor | Un fichero por tenant en un puesto de trabajo | **~35 esquemas de tenant** en una única instancia de PostgreSQL |
| Revalorización anual frente al sistema heredado | ~60 % de los activos coincidían | **100 %** de un tenant de ~2.300 activos coincidió, Δ 0,00 (ver lección 05) |
| Informes técnicos por tenant | 3–8 h a mano | **10–15 min** generados |
| Paridad funcional con la aplicación heredada | ~80 % | **>90 %** |
| Tests automatizados | ~390 (endpoints de la API sin probar) | **~1.900** |
| Documentos que se pueden buscar | Carpetas escaneadas | **~10k** documentos indexados, ~97 % con texto extraído |

## Prácticas de ingeniería

- **Comparaciones doradas contra cierres del sistema heredado**: scripts de comparación por activo y por cuenta se ejecutan
  antes de abrir un tenant migrado a los usuarios; no se da por terminado hasta que la diferencia es cero.
- **Banco de pruebas con dos motores**: la suite puede ejecutarse contra PostgreSQL además de SQLite, lo que
  sacó a la luz fallos de paridad que ningún test unitario había detectado (lección 04).
- **Simulación por defecto** en toda operación masiva sobre importes; cada ejecución real escribe un log de auditoría por activo
  y se niega a ejecutarse dos veces para el mismo ejercicio (lección 05).
- **Seguridad**: permisos por rol para cada sección del back office, aplicados en la API, las páginas y
  la navegación; CSRF con doble envío en cada escritura; identificadores de tenant validados antes de llegar a una ruta o
  a un nombre de esquema; una revisión propia del OWASP Top 10 convertida en un plan de remediación priorizado
  (lección 07).
- **Copias de seguridad antes de tocar datos**: toda operación manual sobre datos empieza con una instantánea fechada
  con un nombre que indica su propósito.
- **Docs as code**: 29 registros de decisión, un changelog, runbooks por módulo y un manual de migración
  para que otro ingeniero pueda incorporar un tenant.

## Lecciones

- [Un SELECT fallido envenenó toda la transacción de PostgreSQL](docs/lessons/01-aborted-transaction.md)
- [Escapar `%` solo cuando se pasan parámetros](docs/lessons/02-percent-escaping.md)
- [Carga masiva con ids explícitos, y después fallaron todos los INSERT](docs/lessons/03-sequences-after-bulk-load.md)
- [Un único `connect()` directo abrió una base de datos fantasma vacía](docs/lessons/04-ghost-database.md)
- [Los coeficientes de revalorización se acumulan, y el término que faltaba](docs/lessons/05-coefficients-compound.md)
- [El mismo código de cuenta, distinto significado](docs/lessons/06-same-code-different-meaning.md)
- [La comprobación de roles permitía ascenderse a uno mismo](docs/lessons/07-role-escalation.md)

## Demo

Tres módulos clean-room, solo con la biblioteca estándar, **33 tests**. Validados con mutaciones: cambiar al
redondeo bancario, omitir la revalorización de la amortización acumulada, escapar siempre `%` o
saltarse la comprobación del tenant hace, en cada caso, que falle un test.

- [`src/sql_dialect.py`](src/sql_dialect.py) — traduce sentencias de SQLite a PostgreSQL:
  `?`→`%s` respetando los literales, escape de `%` solo con parámetros, `INSERT OR IGNORE/REPLACE`→
  `ON CONFLICT` (negándose a adivinar una clave de conflicto), funciones de fecha y DDL. Además, resolución del
  identificador de tenant y un `search_path` validado.
- [`src/depreciation.py`](src/depreciation.py) — amortización lineal con redondeo half-up al céntimo,
  convención de meses inclusiva, el terreno excluido de la base sin contar dos veces el valor residual,
  reglas de no amortizable ordenadas antes de las lagunas de datos, una memoria de cálculo en cada resultado y una
  revalorización anual por coeficiente **idempotente**.
- [`src/reconcile.py`](src/reconcile.py) — comparación por cuenta contra un cierre del sistema heredado que
  trata un céntimo como un fallo y señala los activos con más probabilidad de ser responsables.

```bash
python -m unittest discover -s tests -v     # Python >= 3.10, sin dependencias
```

## Stack

Python (FastAPI, Jinja2, Pydantic, pandas, openpyxl, python-docx, reportlab, Babel) · SQLite ·
PostgreSQL (esquema por tenant, búsqueda de texto completo) · Tesseract OCR · inferencia con LLM local · Docker ·
PyInstaller + instalador de Windows · pytest · ruff · mypy · registros de decisión en Markdown.

> Aviso: reimplementación clean-room; no contiene código ni datos del cliente.
