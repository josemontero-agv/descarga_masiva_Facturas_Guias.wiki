# ⚙️ Instalación y Configuración

Siga estos pasos para preparar el entorno de ejecución.

## 📋 Requisitos Previos
1. **Python 3.8+** instalado.
2. **Acceso a Red**: Asegúrese de tener mapeada la unidad de red `V:` para producción.
3. **Navegador**: Google Chrome (solo necesario si se usan scripts legacy o para el scraping de guías).

## 🔨 Instalación
Clone el repositorio e instale las dependencias:
```bash
git clone https://github.com/josemontero-agv/descarga_masiva_Facturas_Guias.git
cd descarga_masiva_Facturas_Guias
pip install -r requirements.txt
```

## 🔐 Configuración de Variables de Entorno
Cree su archivo de configuración:
1. Copie `.env.example` a `.env.produccion`.
2. Configure los valores:
   - `ODOO_URL`: Dirección de su instancia Odoo.
   - `ODOO_DB`: Nombre de la base de datos.
   - `ODOO_USER`: Su correo o usuario.
   - `ODOO_PASSWORD`: Su contraseña de acceso.

## 🧪 Prueba de Conexión
Ejecute la herramienta de diagnóstico para verificar que puede comunicarse con Odoo:
```bash
python tools/test_odoo.py
```

---
[⬅️ Volver al Inicio](Home)
