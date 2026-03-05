# 🗓️ Bitácora de Cambios

Historial de actualizaciones y mejoras del sistema.

## [2026-01-28] - Reorganización Modular (Actual)
Se realizó una reestructuración profunda del proyecto para mejorar la mantenibilidad y profesionalismo.
- **Arquitectura**: Creación de carpetas `core/`, `modules/` y `run/`.
- **Estabilidad**: Migración de la descarga de reportes PDF de Selenium a sesiones HTTP directas (más robusto).
- **Consolidación**: El script de guías ahora descarga XML y PDF en un solo flujo integrado.
- **Documentación**: Generación de portal HTML y Wiki en Markdown.

## [2026-01-06] - Sistema de Rescate e Infraestructura
- **Rutas**: Actualización masiva de rutas de producción a la unidad de red `V:`.
- **Localización**: Implementación de nombres de carpetas en español para los 12 meses.
- **Rescate**: Desarrollo de la herramienta avanzada para recuperar PDFs faltantes mediante escaneo de logs de error.
- **Rendimiento**: Optimización para ejecución en hasta 4 terminales simultáneas con bloqueos atómicos.

---
[⬅️ Volver al Inicio](Home)
