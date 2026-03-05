# 📄 Guía de Implementación de Wiki

Este proyecto incluye documentación en formato Markdown lista para ser cargada en la sección **Wiki** de su repositorio en GitHub.

## 🚀 Pasos para Implementar la Wiki en GitHub

1. **Activar la Wiki:**
   - Vaya a la pestaña **Settings** de su repositorio en GitHub.
   - En la sección **Features**, asegúrese de que **Wikis** esté marcado.

2. **Inicializar la Wiki:**
   - Vaya a la pestaña **Wiki** de su repositorio.
   - Haga clic en el botón **Create the first page**.
   - Simplemente ponga un título (ej. `Home`) y haga clic en **Save Page**.

3. **Subir los Archivos MD:**
   Hay dos formas de hacer esto:

   ### Método A: Copiar y Pegar (Fácil)
   - Abra los archivos ubicados en `docs/wiki/` en su editor.
   - Copie el contenido de cada archivo.
   - En la Wiki de GitHub, cree páginas con los mismos nombres (ej. `Manual-de-Usuario`) y pegue el contenido.

   ### Método B: Clonar la Wiki (Profesional)
   La Wiki es un repositorio Git separado.
   - En la pestaña Wiki, busque el enlace de clonación (ej. `https://github.com/usuario/repo.wiki.git`).
   - Clone ese repositorio en su PC: `git clone https://github.com/usuario/repo.wiki.git`.
   - Copie todos los archivos de `docs/wiki/` dentro de esa carpeta.
   - Haga commit y push:
     ```bash
     git add .
     git commit -m "Actualizar documentación de Wiki"
     git push
     ```

## 📌 Recomendación de Orden
GitHub Wiki utiliza `Home.md` como la página de inicio por defecto. Asegúrese de que ese archivo se llame exactamente **Home** en la Wiki.

---
[⬅️ Volver al Inicio](Home)
