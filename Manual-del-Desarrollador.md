# 🛠️ Manual del Desarrollador

Guía técnica sobre la arquitectura y el mantenimiento del sistema **Odoo Descarga**.

## 🏗️ Arquitectura Modular
El proyecto ha sido rediseñado para separar la configuración de la lógica de ejecución:

```text
/
├── core/           # Clientes base y configuración centralizada
│   ├── config.py       # Manejo de .env, fechas y rutas
│   └── odoo_client.py  # Conector XML-RPC y HTTP Session
├── modules/        # Lógica de negocio (reutilizable)
│   ├── documentos_module.py  # Procesamiento de account.move
│   └── guias_module.py       # Lógica dual API + Scraping
├── run/            # Entry points (scripts ligeros)
│   ├── descargar_comprobantes.py
│   ├── descargar_guias.py
│   └── reparar_faltantes.py
└── tools/          # Utilidades auxiliares
    ├── migrar_documentos_2025.py
    └── test_odoo.py
```

## ⚙️ Componentes del Core
- **`core/config.py`**: Centraliza la lógica de nombres de carpetas (Meses en español), validación de unidad de red `V:` y carga de variables de entorno.
- **`core/odoo_client.py`**: Gestiona la autenticación persistente. Utiliza `requests.Session` para descargar reportes PDF directamente por URL, evitando la lentitud de Selenium.

## 🔄 Evolución del Flujo
| Característica | Flujo Histórico (Legacy) | Nueva Arquitectura (Modular) |
| :--- | :--- | :--- |
| **Organización** | Scripts fragmentados en carpetas. | Estructura Core/Modules/Run. |
| **Estabilidad** | Dependencia alta de Selenium. | Prioridad a XML-RPC + HTTP Session. |
| **Concurrencia** | Riesgo de conflictos de archivos. | Bloqueos seguros mediante PIDs. |
| **Mantenimiento** | Código duplicado. | Lógica centralizada en módulos. |

## ⚠️ Uso de Archive
La carpeta `archive/` contiene versiones antiguas de los scripts. **Solo deben utilizarse si los scripts en `run/` presentan fallos críticos** en un entorno específico.

---
[⬅️ Volver al Inicio](Home)
