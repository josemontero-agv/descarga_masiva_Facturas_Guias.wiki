# 📖 Manual de Usuario

Este manual describe cómo utilizar el sistema de descarga masiva para las operaciones diarias.

## 🚀 Flujo de Ejecución Diario

Para una operación correcta y sin errores, siga este orden de ejecución:

| Paso | Acción | Script | Comando |
| :--- | :--- | :--- | :--- |
| 1 | Descarga de Comprobantes | `run/descargar_comprobantes.py` | `python run/descargar_comprobantes.py` |
| 2 | Descarga de Guías | `run/descargar_guias.py` | `python run/descargar_guias.py` |
| 3 | Reparar Faltantes (Opcional) | `run/reparar_faltantes.py` | `python run/reparar_faltantes.py` |

---

## ⚙️ Configuración Inicial
Antes de empezar, asegúrese de que sus credenciales estén configuradas:
1. Localice el archivo `.env.example`.
2. Renómbrelo a `.env.produccion`.
3. Complete los datos: `ODOO_URL`, `ODOO_DB`, `ODOO_USER`, `ODOO_PASSWORD`.

## 📄 Descarga de Facturas, Boletas y Notas
Ejecute:
```bash
python run/descargar_comprobantes.py
```
> **Nota:** Este proceso es extremadamente rápido ya que utiliza la API directa de Odoo. Descarga PDF, XML y CDR simultáneamente.

## 🚚 Descarga de Guías de Remisión
Ejecute:
```bash
python run/descargar_guias.py
```
El sistema realizará dos tareas:
1. Descarga de archivos XML y CDR vía API.
2. Descarga del PDF oficial "e-Guía AGR" mediante automatización de navegador.

## 🛠️ Reparación de Faltantes
Si detecta que faltan algunos archivos PDF en sus carpetas locales:
```bash
python run/reparar_faltantes.py
```
El sistema escaneará el disco y volverá a intentar la descarga de los documentos que falten.

---
[⬅️ Volver al Inicio](Home)
