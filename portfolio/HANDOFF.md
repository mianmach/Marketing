# Portafolio Miguel Manzano — Handoff

**Link (privado):** https://claude.ai/artifact/9ynhHFAnKutCpuyDA7s7Wz
**Artifact slug:** `48b6ebae-2949-40c1-8e4b-aa93f38b9773` (última versión: `1797357623-ce54`)

## Estado actual (15 dic 2026)
- **Inicio:** una portada por sesión (12, horizontales, las portadas que Miguel eligió en miguelmanzanoc.myportfolio.com). Tira de miniaturas en el mero centro; la foto activa se expande desde la miniatura a pantalla completa (clip-path).
- **Clic en una miniatura o en la foto** → abre la galería de esa sesión (`#s-<slug>`): empieza con la portada de fondo, tira abajo (no pegada al borde), título chiquito arriba de la tira, "← Inicio". Clic en miniatura = cambio directo de foto (fundido corto, sin expansión). Fotos de la sesión en `contain`, lo más grandes posible.
- **Menú (3 rayitas):** Inicio, Contacto, Instagram @ojodearbol. La sección Sesiones y la pila de fotos se quitaron.
- **Tipografías:** Instrument Serif (títulos) + Inter Tight (UI).
- **Orden:** Editorial with BonoBono, Portraiture, Underwater, Japan, Lovers, Cocktails, Growold, Portraiture, Music Video, Portraits with Barcelona, Sports Clothing FridayMood, welovecolors.

## Archivos
- `portfolio/index.html` — toda la página (CSS + JS).
- `portfolio/data.json` — sesiones en orden: slug `s`, título `t`, ratio `r`, color `c`, fotos `p` (índice `i` → `img/NN.jpg` y `th/NN.jpg`).
- Las imágenes (`cov/`, `cth/`, `img/`, `th/`) viven solo en el artifact. Para cambiar la página basta publicar `index.html` (y `data.json` si cambia) con `publish_files` en modo patch; las imágenes se conservan.

## Siguientes pasos
1. **Versión móvil vertical:** en celular, las fotos como una columna vertical que se arrastra como scroll de página (scroll-snap vertical, a pantalla completa).
2. Renombrar una de las dos sesiones "Portraiture" (pendiente de que Miguel diga el nombre).
3. Cuando quiera compartirlo: desde el botón Compartir en claude.ai.
