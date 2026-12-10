# Kiosco Gabi — Gestión de Insumos y Ganancias

Aplicación web / PWA lista para publicar en **GitHub Pages** (`https://<tu-usuario>.github.io/<nombre-del-repo>/`).

## Archivos incluidos
- `index.html`: Aplicación completa con fondo predeterminado, velo blanco translúcido, 7 secciones (`Galletitas`, `Caramelos y chicles`, `Alfajores`, `Panchos`, `Sánguche de milanesas`, `Hamburguesas`, `Snacks`), combos con opciones `(Coca-Cola / Pepsi)`, respaldo JSON y escritura directa por teclado en **Estadísticas**.
- `manifest.json` y `sw.js`: Soporte PWA para instalar como app en Android / escritorio y funcionar con caché local.
- `fondo.jpg`: Imagen de fondo del kiosco (si no venía embebida, subí tu imagen de fondo con el nombre `fondo.jpg` en la misma carpeta raíz que `index.html`).

## Pasos para subir a GitHub y activar GitHub Pages
1. Creá un repositorio nuevo en GitHub (por ejemplo `kiosco-gabi`).
2. Subí `index.html`, `manifest.json`, `sw.js` (y `fondo.jpg` si lo tenés aparte) a la rama principal (`main`).
3. Entrá en el repositorio a **Settings > Pages**.
4. En **Build and deployment > Source**, seleccioná **Deploy from a branch**, elegí la rama **`main`** y la carpeta **`/ (root)`**, y tocá **Save**.
5. En un par de minutos va a quedar publicada en tu enlace de GitHub Pages, listo para abrir y agregar a la pantalla de inicio en el celular.
