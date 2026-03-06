# 📘 PRD - Descarga Masiva de Comprobantes desde Odoo

## Ficha del Documento
| Campo | Valor |
| :--- | :--- |
| Documento | PRD - Descarga Masiva de Comprobantes desde Odoo |
| Version | 1.0 |
| Estado | Borrador operativo / En revision |
| Fecha | 2026-03-05 |
| Autor | GitHub Proyectos AGV |
| Proyecto | Odoo Descarga |
| Area solicitante | Contabilidad / Finanzas |
| Revision tecnica | TI / Soporte tecnico |
| Revision funcional | Contabilidad / Auditoria Tributaria |
| Aprobadores | Por confirmar |

## 1. Resumen Ejecutivo
El proyecto **Odoo Descarga** automatiza la extracción, clasificación y validación de comprobantes electrónicos (Facturas, Boletas, Notas y Guías) desde Odoo ERP para reducir carga operativa, mejorar trazabilidad y asegurar cumplimiento tributario.

La evolución técnica más relevante es la migración de un enfoque con alta dependencia de Selenium a un flujo basado en **XML-RPC + HTTP Session autenticada**, logrando mayor estabilidad y mejor rendimiento operativo.

## 2. Problema y Oportunidad
### 2.1 Problema actual (AS-IS)
- Descarga manual documento por documento, con alto costo de tiempo.
- Riesgo de errores humanos en clasificación y respaldo.
- Dificultad para mantener una trazabilidad consistente para auditoría.

### 2.2 Oportunidad (TO-BE)
- Automatizar descargas masivas y organización de archivos.
- Reducir el tiempo de procesamiento mensual y anual.
- Estandarizar ejecución y validación para operación recurrente.

## 3. Flujos AS-IS (Boceto Inicial)
### 3.1 Flujo manual de Facturas/Notas (proceso anterior)
```mermaid
flowchart TD
A[Facturador ingresa a Odoo] --> B[Contabilidad > Facturas]
B --> C[Selecciona comprobante<br/>Factura / Nota de Crédito / Nota de Débito]
C --> D[Abre comprobante]
D --> E[Imprimir]
E --> F[Imprimir AGV]
F --> G[PDF en Descargas]
G --> H[Crear/validar carpetas<br/>Año > Mes > Diario > Tipo]
H --> I{Tipo}
I -->|Factura| J[V:\2026\02_Febrero\F110 _Venta nacional_\01_Facturas]
I -->|Boleta| K[V:\2026\02_Febrero\F110 _Venta nacional_\03_Boletas]
I -->|Nota Crédito| L[V:\2026\02_Febrero\F110 _Venta nacional_\07_Notas_Credito]
I -->|Nota Débito| M[V:\2026\02_Febrero\F110 _Venta nacional_\08_Notas_Debito]
J --> N{Quedan comprobantes?}
K --> N
L --> N
M --> N
N -->|Si| C
N -->|No| O[Fin del proceso manual]
O --> P[Dolor: 800 comprobantes = 800 repeticiones]
```

### 3.2 Flujo manual de Guias de Remision (proceso anterior)
```mermaid
flowchart TD
A[Facturador ingresa a Odoo] --> B[Modulo Inventario]
B --> C[Operaciones]
C --> D[Reporte de Guias Electronicas]
D --> E[Filtra mes a descargar]
E --> F[Selecciona una guia]
F --> G[Abre guia]
G --> H[Imprimir]
H --> I[Selecciona PDF: e-Guia de Remision AGV]
I --> J[Se descarga PDF en Descargas]
J --> K[Mover PDF a V:\2026\02_Febrero\09_Guias_Remision]
K --> L{Quedan guias por descargar?}
L -->|Si| F
L -->|No| M[Fin del proceso manual de guias]
M --> N[Dolor: 500 a 800 PDFs manuales por mes]
```

### 3.3 Flujo objetivo TO-BE (automatizado)
En el escenario TO-BE, el operador deja de ingresar comprobante por comprobante. La ejecucion se concentra en scripts de `run/`, con autenticacion centralizada, descarga masiva y clasificacion automatica de archivos.

```mermaid
flowchart TD
A[Inicio: ejecucion manual o programada] --> B[Cargar .env y parametros de periodo]
B --> C[Autenticar en Odoo XML-RPC + HTTP Session]
C --> D{Tipo de proceso}

D -->|Facturas / Boletas / Notas| E[run/descargar_comprobantes.py]
E --> F[Consultar comprobantes del periodo]
F --> G[Descargar XML/PDF por lote]
G --> H[Clasificar automaticamente<br/>Anio > Mes > Diario > Tipo]
H --> I[Guardar en V: segun estructura]

D -->|Guias| J[run/descargar_guias.py]
J --> K[Consultar guias del periodo]
K --> L[Descargar XML/PDF por lote]
L --> M[Guardar en V:\\\\2026\\\\02_Febrero\\\\09_Guias_Remision]

I --> N[Registrar logs y resumen de corrida]
M --> N
N --> O{Hubo errores?}
O -->|Si| P[Ejecutar flujo de rescate<br/>run/reparar_faltantes.py]
O -->|No| Q[Fin: documentos completos y trazables]
P --> Q
```

### 3.4 Comparativa AS-IS vs TO-BE
| Dimension | AS-IS (manual) | TO-BE (automatizado) | Impacto esperado |
| :--- | :--- | :--- | :--- |
| Tiempo de ejecucion | Descarga y organizacion documento por documento; un lote mensual podia tomar alrededor de 2 horas o mas | Proceso por lote con meta de <= 30 minutos | Reduccion significativa del tiempo operativo |
| Cantidad de pasos manuales | Muy alta; ingreso a menus, apertura, impresion y movimiento archivo por archivo | Baja; ejecucion concentrada en scripts y validacion final | Menor carga operativa y menor dependencia humana |
| Riesgo de error | Alto; riesgo de omitir documentos, clasificar mal o duplicar trabajo | Menor; clasificacion automatica, validacion previa y rescate de faltantes | Mayor confiabilidad del proceso |
| Trazabilidad | Parcial; dependia del seguimiento manual del operador | Estandarizada; logs `.txt` con eventos, errores y duracion de corrida | Mejor evidencia para control y auditoria |
| Escalabilidad | Limitada; 500 a 800 guias o 800 comprobantes implicaban repetir el mismo flujo manual | Alta; el mismo flujo soporta lotes masivos por periodo | Capacidad de crecimiento sin aumentar esfuerzo proporcional |
| Dependencia de interfaz | Alta; la operacion estaba atada a navegacion manual en Odoo | Baja; prioridad a `XML-RPC + HTTP Session` y scripts de ejecucion | Mayor estabilidad frente a cambios operativos |
| Recuperacion ante fallos | Reactiva y manual | Soportada por flujo de rescate y reintento controlado | Menor tiempo de recuperacion |

## 4. Objetivo del Producto
Implementar y mantener una solución robusta para descarga masiva de comprobantes desde Odoo, con ejecución recurrente y capacidad de rescate de documentos faltantes, minimizando intervención manual.

## 5. Alcance
### 5.1 En alcance
- Descarga de XML y PDF de Facturas, Boletas y Notas.
- Descarga integrada de XML y PDF de Guías de Remisión.
- Organización jerárquica de archivos: Año > Mes > Diario > Tipo.
- Registro de ejecución y validación mediante logs.
- Exportación de log en `.txt` con tiempo de operación (inicio, fin y duración total).
- Herramientas de diagnóstico y rescate de faltantes.

### 5.2 Fuera de alcance (v1)
- Rediseño del ERP Odoo o cambios de su modelo de datos.
- Sustitución del sistema tributario externo.
- Desarrollo de interfaz web para usuarios finales.

## 6. Usuarios y Stakeholders
### 6.1 Usuarios operativos
- Equipo de Contabilidad.
- Equipo de Finanzas.
- Soporte TI para operación y continuidad.

### 6.2 Stakeholders clave
- Auditoría Tributaria.
- Jefaturas de Finanzas y Contabilidad.
- Área de Ciberseguridad (cumplimiento de controles corporativos).

## 7. Requerimientos Funcionales
- RF-01: El sistema debe autenticar contra Odoo y obtener documentos por periodo.
- RF-02: El sistema debe descargar XML y PDF de comprobantes soportados.
- RF-03: El sistema debe organizar automáticamente los archivos en estructura estándar.
- RF-04: El sistema debe validar existencia previa para evitar reprocesamiento innecesario.
- RF-05: El sistema debe generar trazas de éxito/error por cada operación de descarga.
- RF-06: El sistema debe permitir ejecución de rescate para documentos faltantes.
- RF-07: El sistema debe operar mediante scripts de ejecución en `run/`.
- RF-08: El sistema debe exportar un log `.txt` por corrida con marca de inicio, fin y duración total de la operación.

## 8. Requerimientos No Funcionales
- RNF-01 (Rendimiento): Reducir el tiempo de ejecución mensual de ~2 horas a ~30 minutos en condiciones operativas equivalentes.
- RNF-02 (Disponibilidad): Permitir ejecución recurrente diaria o por lotes según planificación del área.
- RNF-03 (Seguridad): Gestionar credenciales por variables de entorno, sin exponer secretos en código.
- RNF-04 (Mantenibilidad): Mantener separación por capas (`core/`, `modules/`, `run/`, `tools/`).
- RNF-05 (Trazabilidad): Mantener evidencia de ejecución y fallos para auditoría.
- RNF-06 (Confiabilidad): Priorizar `XML-RPC + HTTP Session` como flujo principal de descarga.
- RNF-07 (Observabilidad): Registrar y conservar en log `.txt` la duración total por corrida para análisis de desempeño.

## 9. Arquitectura y Enfoque Técnico
### 9.1 Enfoque vigente
- Obtención de metadatos y operaciones de negocio vía `XML-RPC`.
- Descarga de reportes PDF mediante sesiones HTTP autenticadas (`requests.Session`).
- Orquestación desde scripts ligeros en `run/`.
- Exportación de bitácora `.txt` por ejecución, incluyendo hora de inicio, hora de fin y duración total del proceso.

### 9.2 Evolución tecnológica
- Estado histórico: uso de Selenium/Web Scraping para cubrir limitaciones iniciales.
- Estado actual: migración de flujo crítico a HTTP directo para mayor estabilidad y velocidad.
- Política documental: Selenium queda como referencia histórica/legacy, no como enfoque principal vigente.

## 10. Métricas de Éxito (KPIs)
| Indicador (KPI) | Línea base (antes) | Meta objetivo (actual) | Criterio de cumplimiento |
| :--- | :--- | :--- | :--- |
| Tiempo promedio de procesamiento mensual | ~2 horas por corrida | <= 30 minutos | Se cumple en corridas mensuales en condiciones operativas equivalentes |
| Reducción de tiempo del proceso | 0% (referencia inicial) | >= 75% de mejora | Comparación contra baseline histórico de 2 horas |
| Tasa de descarga exitosa por lote | Sin control estandarizado | >= 98% | Documentos descargados correctamente / documentos solicitados |
| Reprocesos manuales por periodo | Alto y recurrente | <= 5% | Incidencias que requieren intervención manual sobre total de lote |
| Evidencia de ejecución y trazabilidad | Parcial/no homogénea | 100% de corridas con logs | Toda corrida genera y conserva registro verificable |
| Registro de duración en log | No disponible de forma consistente | 100% de corridas con duración total en `.txt` | El log contiene inicio, fin y tiempo total de la operación |

## 11. Criterios de Aceptación
- CA-01: Se descargan XML y PDF de documentos en alcance para un periodo objetivo.
- CA-02: Los archivos quedan clasificados en la estructura definida sin intervención manual.
- CA-03: La corrida completa mensual se ejecuta dentro del objetivo de rendimiento.
- CA-04: Toda falla queda registrada y es recuperable por flujo de rescate.
- CA-05: La operación puede repetirse sin duplicar archivos ya existentes.
- CA-06: Cada corrida exporta un log `.txt` con inicio, fin y duración total verificable.

## 12. Riesgos y Dependencias
### 12.1 Riesgos
- Cambios de seguridad/permisos corporativos que afecten autenticación o acceso.
- Cambios en endpoints o comportamiento del ERP Odoo.
- Intermitencia de red o accesibilidad de unidad `V:`.

### 12.2 Dependencias
- Credenciales válidas y vigentes de Odoo.
- Variables de entorno configuradas correctamente.
- Conectividad hacia Odoo y almacenamiento corporativo.

## 13. Supuestos
- El ERP mantiene disponibilidad de servicios necesarios para descarga.
- Los formatos de salida requeridos por negocio (XML/PDF) siguen vigentes.
- El equipo operativo mantiene la disciplina de ejecución y revisión de logs.

## 14. Roadmap de Mejora
- Documentar baseline de tiempos por tipo de ejecución (mensual, rescate, histórico).
- Formalizar umbrales de alerta por errores en corrida.
- Evaluar programación automática (job scheduler) con controles de auditoría.
- Mantener bitácora de cambios como fuente oficial de evolución técnica.

## 15. Trazabilidad (Requerimiento -> Componente -> Validación)
| Requerimiento | Componente principal | Script | Validación |
| :--- | :--- | :--- | :--- |
| Descarga de comprobantes | `modules/documentos_module.py` + `core/odoo_client.py` | `run/descargar_comprobantes.py` | Prueba técnica + logs |
| Descarga de guías | `modules/guias_module.py` + `core/odoo_client.py` | `run/descargar_guias.py` | Prueba funcional + logs |
| Rescate de faltantes | `tools/` + flujo de reparación | `run/reparar_faltantes.py` | Validación por incidentes |
| Configuración y entorno | `core/config.py` | scripts en `run/` | `tools/test_odoo.py` |

## 16. Fuentes de Referencia Interna
- `Proyecto Facturacion - Descarga masiva.pdf` (contexto de negocio, diagnóstico e impacto).
- `Bitácora-de-Cambios.md` (evolución y estado técnico vigente).
- `Manual-del-Desarrollador.md` (arquitectura modular y operación técnica).
- `ARCHITECTURA.md` (estructura y componentes, sujeto a actualización de terminología legacy).

---
[⬅️ Volver al Inicio](Home)
