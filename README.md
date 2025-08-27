# ECOWATT — Sitio estático

**Requisitos:** ninguno (HTML/CSS/JS puros).
**Cómo abrir localmente:** doble clic en `index.html` (o abrir con cualquier navegador).

## Accesibilidad
- Dropdown “Descargas” accesible (teclado, `Esc` cierra, `aria-expanded`/`aria-controls`).
- Modales con trampa de foco, cierre con overlay y `Esc`, `role="dialog"`, `aria-modal="true"`.
- Estados `:focus-visible` visibles.

## Breakpoints validados
- ≥1200px, 992px, 768px, 576px, 360px. Sin solapamientos entre bandas.

## Notas
- Se incluyeron `assets/pdf/Ecowatt_general.pdf` y `assets/pdf/2G_catalogo.pdf` como **placeholders**, además de copias en raíz para mantener rutas existentes.
- Los recursos gráficos referenciados se incluyen como placeholders con los mismos nombres/rutas para evitar enlaces rotos en GitHub Pages/Netlify.
