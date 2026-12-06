# Portfolio — Augusto Rinaldi Davids

Abrí `index.html` con doble clic para usar el sitio localmente. La página funciona sin compilación; Google Fonts requiere conexión y, si no está disponible, se usan fuentes de respaldo.

## CV

Copiá tus archivos reales en la carpeta `assets` con estos nombres exactos:

- `AUGUSTO_RINALDI_DAVIDS_CV_ESP.pdf`
- `AUGUSTO_RINALDI_DAVIDS_CV_ENG.pdf`

Los botones de descarga necesitan esos archivos, que no están incluidos en este paquete.

## Publicación en GitHub Pages

Creá en GitHub un repositorio público vacío llamado `augustorinaldi99.github.io`. Desde la carpeta donde están `index.html`, `styles.css` y `app.js`, ejecutá:

```bash
git init -b main
git add .
git commit -m "Publicar portfolio"
git remote add origin https://github.com/augustorinaldi99/augustorinaldi99.github.io.git
git push -u origin main
```

En GitHub, en **Settings → Pages**, seleccioná **Deploy from a branch**, rama `main` y carpeta `/ (root)`, si no está configurado. La publicación puede tardar algunos minutos. Si el repositorio ya existe y tiene historial, clonalo primero y copiá estos archivos dentro, en lugar de inicializar otro repositorio.
