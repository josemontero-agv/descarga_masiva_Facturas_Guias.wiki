# 📘 PRD - Descarga Masiva de Comprobantes desde Odoo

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

## 3. Objetivo del Producto
Implementar y mantener una solución robusta para descarga masiva de comprobantes desde Odoo, con ejecución recurrente y capacidad de rescate de documentos faltantes, minimizando intervención manual.

## 4. Alcance
### 4.1 En alcance
- Descarga de XML y PDF de Facturas, Boletas y Notas.
- Descarga integrada de XML y PDF de Guías de Remisión.
- Organización jerárquica de archivos: Año > Mes > Diario > Tipo.
- Registro de ejecución y validación mediante logs.
- Herramientas de diagnóstico y rescate de faltantes.

### 4.2 Fuera de alcance (v1)
- Rediseño del ERP Odoo o cambios de su modelo de datos.
- Sustitución del sistema tributario externo.
- Desarrollo de interfaz web para usuarios finales.

## 5. Usuarios y Stakeholders
### 5.1 Usuarios operativos
- Equipo de Contabilidad.
- Equipo de Finanzas.
- Soporte TI para operación y continuidad.

### 5.2 Stakeholders clave
- Auditoría Tributaria.
- Jefaturas de Finanzas y Contabilidad.
- Área de Ciberseguridad (cumplimiento de controles corporativos).

## 6. Requerimientos Funcionales
- RF-01: El sistema debe autenticar contra Odoo y obtener documentos por periodo.
- RF-02: El sistema debe descargar XML y PDF de comprobantes soportados.
- RF-03: El sistema debe organizar automáticamente los archivos en estructura estándar.
- RF-04: El sistema debe validar existencia previa para evitar reprocesamiento innecesario.
- RF-05: El sistema debe generar trazas de éxito/error por cada operación de descarga.
- RF-06: El sistema debe permitir ejecución de rescate para documentos faltantes.
- RF-07: El sistema debe operar mediante scripts de ejecución en `run/`.

## 7. Requerimientos No Funcionales
- RNF-01 (Rendimiento): Reducir el tiempo de ejecución mensual de ~2 horas a ~30 minutos en condiciones operativas equivalentes.
- RNF-02 (Disponibilidad): Permitir ejecución recurrente diaria o por lotes según planificación del área.
- RNF-03 (Seguridad): Gestionar credenciales por variables de entorno, sin exponer secretos en código.
- RNF-04 (Mantenibilidad): Mantener separación por capas (`core/`, `modules/`, `run/`, `tools/`).
- RNF-05 (Trazabilidad): Mantener evidencia de ejecución y fallos para auditoría.
- RNF-06 (Confiabilidad): Priorizar `XML-RPC + HTTP Session` como flujo principal de descarga.

## 8. Arquitectura y Enfoque Técnico
### 8.1 Enfoque vigente
- Obtención de metadatos y operaciones de negocio vía `XML-RPC`.
- Descarga de reportes PDF mediante sesiones HTTP autenticadas (`requests.Session`).
- Orquestación desde scripts ligeros en `run/`.

### 8.2 Evolución tecnológica
- Estado histórico: uso de Selenium/Web Scraping para cubrir limitaciones iniciales.
- Estado actual: migración de flujo crítico a HTTP directo para mayor estabilidad y velocidad.
- Política documental: Selenium queda como referencia histórica/legacy, no como enfoque principal vigente.

## 9. Métricas de Éxito (KPIs)
| Indicador (KPI) | Línea base (antes) | Meta objetivo (actual) | Criterio de cumplimiento |
| :--- | :--- | :--- | :--- |
| Tiempo promedio de procesamiento mensual | ~2 horas por corrida | <= 30 minutos | Se cumple en corridas mensuales en condiciones operativas equivalentes |
| Reducción de tiempo del proceso | 0% (referencia inicial) | >= 75% de mejora | Comparación contra baseline histórico de 2 horas |
| Tasa de descarga exitosa por lote | Sin control estandarizado | >= 98% | Documentos descargados correctamente / documentos solicitados |
| Reprocesos manuales por periodo | Alto y recurrente | <= 5% | Incidencias que requieren intervención manual sobre total de lote |
| Evidencia de ejecución y trazabilidad | Parcial/no homogénea | 100% de corridas con logs | Toda corrida genera y conserva registro verificable |

## 10. Criterios de Aceptación
- CA-01: Se descargan XML y PDF de documentos en alcance para un periodo objetivo.
- CA-02: Los archivos quedan clasificados en la estructura definida sin intervención manual.
- CA-03: La corrida completa mensual se ejecuta dentro del objetivo de rendimiento.
- CA-04: Toda falla queda registrada y es recuperable por flujo de rescate.
- CA-05: La operación puede repetirse sin duplicar archivos ya existentes.

## 11. Riesgos y Dependencias
### 11.1 Riesgos
- Cambios de seguridad/permisos corporativos que afecten autenticación o acceso.
- Cambios en endpoints o comportamiento del ERP Odoo.
- Intermitencia de red o accesibilidad de unidad `V:`.

### 11.2 Dependencias
- Credenciales válidas y vigentes de Odoo.
- Variables de entorno configuradas correctamente.
- Conectividad hacia Odoo y almacenamiento corporativo.

## 12. Supuestos
- El ERP mantiene disponibilidad de servicios necesarios para descarga.
- Los formatos de salida requeridos por negocio (XML/PDF) siguen vigentes.
- El equipo operativo mantiene la disciplina de ejecución y revisión de logs.

## 13. Roadmap de Mejora
- Documentar baseline de tiempos por tipo de ejecución (mensual, rescate, histórico).
- Formalizar umbrales de alerta por errores en corrida.
- Evaluar programación automática (job scheduler) con controles de auditoría.
- Mantener bitácora de cambios como fuente oficial de evolución técnica.

## 14. Trazabilidad (Requerimiento -> Componente -> Validación)
| Requerimiento | Componente principal | Script | Validación |
| :--- | :--- | :--- | :--- |
| Descarga de comprobantes | `modules/documentos_module.py` + `core/odoo_client.py` | `run/descargar_comprobantes.py` | Prueba técnica + logs |
| Descarga de guías | `modules/guias_module.py` + `core/odoo_client.py` | `run/descargar_guias.py` | Prueba funcional + logs |
| Rescate de faltantes | `tools/` + flujo de reparación | `run/reparar_faltantes.py` | Validación por incidentes |
| Configuración y entorno | `core/config.py` | scripts en `run/` | `tools/test_odoo.py` |

## 15. Fuentes de Referencia Interna
- `Proyecto Facturacion - Descarga masiva.pdf` (contexto de negocio, diagnóstico e impacto).
- `Bitácora-de-Cambios.md` (evolución y estado técnico vigente).
- `Manual-del-Desarrollador.md` (arquitectura modular y operación técnica).
- `ARCHITECTURA.md` (estructura y componentes, sujeto a actualización de terminología legacy).

---
[⬅️ Volver al Inicio](Home)
