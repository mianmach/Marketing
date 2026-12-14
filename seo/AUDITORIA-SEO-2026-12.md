# Auditoría SEO: iloveyoubarcelona.com
**Fecha:** 14 dic 2026 · **Objetivo:** primeras reservas pagadas desde Google

## Veredicto
La base técnica está **bien hecha** (HTTPS, sitemap, títulos, descripciones, hreflang EN/ES, alt en todas las imágenes, carga rápida: 0,15 s). **Lo que te frena no es técnico, es confianza y visibilidad local:** sin perfil de Google Business con reseñas no apareces en el mapa (el "local pack"), y ahí es donde se reservan los fotógrafos. Segundo freno: tus páginas de palabra clave son demasiado cortas para ganarle a la competencia.

## Hallazgos (de mayor a menor impacto)

| # | Problema | Impacto | Evidencia | Solución |
|---|----------|---------|-----------|----------|
| 1 | **Sin perfil de Google Business (o sin optimizar) y 0 reseñas** | ALTO | La web no enlaza a ningún perfil de Google; no hay reseñas en el sitio | Crear/verificar perfil como negocio de "área de servicio" (sin dirección pública), categoría *Fotógrafo de bodas* + *Fotógrafo*, conseguir 5+ reseñas. Ver `kit-resenas.md` |
| 2 | **Landing pages delgadas** | ALTO | `/couple-photoshoot-barcelona` y `/sesion-de-pareja-barcelona`: 147 palabras. Propuesta: ~250. Competidores rankeados tienen 800–1.500 | Ampliar a 700–900 palabras: lugares concretos (Born, Bunkers, Montjuïc, Collserola), cómo es la sesión, qué ponerse, FAQ, galería y enlace a casos reales |
| 3 | **Landings huérfanas** | ALTO | La home NO enlaza a `/couple-photoshoot-barcelona` ni a `/marriage-proposal-photographer-barcelona` (solo están en el sitemap) | Enlazarlas desde home (sección "Tres capítulos" y "Planning to propose?") y desde el footer. Google da poco valor a lo que tu propia web no enlaza |
| 4 | **Canibalización** | MEDIO | Home, `/services` y `/couple-photoshoot-barcelona` compiten por "couple photoshoot Barcelona" | Home = marca + "couple photographers Barcelona"; `/services` = precios; landing = "couple photoshoot Barcelona". Ajustar títulos (abajo) |
| 5 | **Sin datos estructurados del negocio** | MEDIO | Solo hay schema `WebSite`. Falta `LocalBusiness`/servicios/precios | **Hecho:** código listo en `schema-jsonld.html` para pegar en Inyección de código |
| 6 | **Páginas en español declaradas como inglés** | MEDIO | Todas las páginas ES tienen `<html lang="en-US">` | Squarespace fija un idioma global. El hreflang ya compensa en Google. Si quieres lo corrijo con un script en Inyección de código (pídelo) |
| 7 | **Casos reales sin hreflang ni subtítulos, URLs sin palabra clave** | BAJO | `/giulicami`, `/ameale`… sin hreflang, sin H2, ~110 palabras | Añadir 2–3 párrafos de historia + H2 ("La sesión en el Born"). A futuro URL tipo `/stories/giulia-camilo-el-born` (con redirección 301) |
| 8 | **Falta Aviso Legal** (obligatorio en España, LSSI) | BAJO (confianza) | `/aviso-legal` = 404; privacy-policy existe pero no está en el sitemap ni en el menú | Crear página Aviso Legal (titular, NIF, email) y enlazar ambas en el footer |
| 9 | `/home` duplicada de la raíz en el sitemap | BAJO | Canónica apunta a `/` (correcto) | Ok tal cual; opcional ocultarla |
| 10 | Página "cart" enlazada y H2 vacíos en About | BAJO | `href="/cart"`, 4 `<h2>` vacíos en `/about` y `/nosotros` | Desactivar icono de carrito; borrar bloques de título vacíos |

**Lo que necesito de ti (no lo puedo ver desde aquí):** Search Console está conectado en tu Claude Chat, no en este entorno. Pégame o expórtame: *Páginas > indexadas / no indexadas* y *Rendimiento (consultas, últimos 3 meses)*. Con eso confirmo qué está indexado y qué buscan.

## Títulos recomendados (cambio rápido en Squarespace > página > SEO)
- Home: `Couple Photographers in Barcelona | I Love You Barcelona` (ya casi; quitar "& Proposal" para no pisar la landing de propuestas)
- `/couple-photoshoot-barcelona`: `Couple Photoshoot in Barcelona from €400 | I Love You Barcelona`
- `/services`: `Prices: Couple Photo Sessions Barcelona | I Love You Barcelona`
- `/sesion-de-pareja-barcelona`: `Sesión de fotos de pareja en Barcelona desde 400 € | I Love You Barcelona`

## Plan de acción (30 días)

**Semana 1: confianza local (lo que más vende)**
1. Crear/verificar Google Business Profile (área de servicio Barcelona, sin dirección pública, teléfono +34 674 404 534, web, horario "martes", 20+ fotos, servicios con precio).
2. Pedir reseña a TODAS las parejas ya fotografiadas (las de /giulicami, /ameale, /launico, /wooreejaehyun): plantillas en `kit-resenas.md`. Meta: 5 reseñas en 14 días.
3. Pegar `schema-jsonld.html` en Inyección de código (5 min) y añadir el enlace de Google Business en `sameAs`.

**Semana 2: arreglos en la web**
4. Enlazar las 2 landings desde la home y el footer.
5. Cambiar los 4 títulos de arriba.
6. Bloque de reseñas en home + landings en cuanto haya 3 (testimonio real con nombre y foto de la sesión).
7. Aviso Legal + privacidad en el footer; quitar carrito y H2 vacíos.

**Semanas 3–4: contenido que posiciona**
8. Reescribir `/couple-photoshoot-barcelona` (+ ES) a 700–900 palabras.
9. Reescribir `/marriage-proposal-photographer-barcelona` (+ ES): mejores lugares para pedir matrimonio en Barcelona, cómo nos escondemos, precio claro.
10. 1 artículo/historia por sesión real (300–500 palabras), enlazado a la landing.

**Continuo**
- 1 publicación semanal en Google Business (foto de sesión + enlace).
- Listados en directorios con backlink: Bodas.net/Zankyou (propuestas), Flytographer/Shoot My Travel (si encaja), Airbnb Experiences (ya planeado).
- Revisar Search Console cada 2 semanas.

## Ya hecho en esta sesión
- `seo/schema-jsonld.html`: datos estructurados listos para pegar.
- `seo/kit-resenas.md`: mensajes para pedir reseñas (ES/EN) y respuestas.
- Corregido el Instagram antiguo (@iloveyoutoobcn → @iloveyouarchives) en `.agents/product-marketing.md`.
