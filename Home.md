# 📦 Descarga Masiva de Comprobantes Electrónicos desde Odoo

<p align="center">
  <img src="logo-agrovet.png" alt="Agrovet Market" width="420" />
</p>

Bienvenido a la Wiki oficial del proyecto **Odoo Descarga**. Este sistema está diseñado para la extracción masiva y organizada de documentos fiscales directamente desde Odoo ERP.

## 🚀 Acceso Rápido
- [📖 Manual de Usuario](Manual-de-Usuario)
- [⚙️ Instalación y Configuración](Instalación-y-Configuración)
- [🛠️ Manual del Desarrollador](Manual-del-Desarrollador)
- [📘 PRD del Proyecto](PRD-Descarga-Masiva-de-Comprobantes)
- [🗓️ Bitácora de Cambios](Bitácora-de-Cambios)

---

## 🎯 Propósito del Proyecto
Automatizar el respaldo local y la organización de:
- **Facturas, Boletas y Notas de Crédito/Débito** (vía XML-RPC + HTTP).
- **Guías de Remisión** (vía XML-RPC + HTTP autenticado).

El enfoque principal de la versión actual (`run/`) es la **estabilidad corporativa**, consolidando la descarga en `XML-RPC + HTTP Session` y dejando Selenium como enfoque legacy de referencia histórica.

## 📁 Estructura Principal
| Carpeta | Función |
| :--- | :--- |
| `run/` | Scripts principales de ejecución diaria. |
| `modules/` | Lógica de negocio reutilizable. |
| `core/` | Configuración y clientes de conexión. |
| `tools/` | Herramientas de mantenimiento y diagnóstico. |
| `archive/` | Scripts legacy (solo usar si fallan los de `run/`). |

---
**Desarrollado por:** GitHub Proyectos AGV
**Repositorio:** [josemontero-agv/descarga_masiva_Facturas_Guias](https://github.com/josemontero-agv/descarga_masiva_Facturas_Guias.git)
