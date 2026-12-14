# Plan de tráfico y ventas: I Love You Barcelona
Fecha: 2026-12-14 · Objetivo: primeras sesiones pagadas en enero y febrero (San Valentín = pico de propuestas y parejas)

## 1. Estado de la web (auditoría del 14/12)
Bien hecho, no hay que tocarlo:
- robots.txt no bloquea Google. El sitemap tiene 21 URLs, incluidas las 4 landing pages SEO (EN/ES).
- Cada página tiene su propio title, meta description y canonical. Hay hreflang EN/ES con x-default.
- Schema ProfessionalService en todas las páginas: precios, teléfono, hola@, Barcelona, @iloveyouarchives.
- Todas las imágenes tienen alt.

Arreglos pendientes (5 minutos en Squarespace, se pueden sumar al lote que ya está pendiente):
| # | Arreglo | Impacto |
|---|---|---|
| 1 | /about, /nosotros, /contact y /contacto no tienen H1: cambiar el titular principal a "Heading 1" | Medio |
| 2 | Las páginas en español declaran lang="en-US" (es una limitación de Squarespace). El hreflang lo compensa. No hacer nada salvo que GSC muestre problemas | Bajo |
| 3 | Cuando haya reseñas, añadir aggregateRating al schema (solo con reseñas reales y visibles en la web) | Medio |
| 4 | Añadir la URL del perfil de Google a "sameAs" en el schema | Bajo |

## 2. Indexación (hacer primero, unos 20 minutos, Miguel)
1. **Google Search Console**: verificar el dominio (Squarespace > Settings > SEO / Google Search Console), enviar `sitemap.xml` y usar "Inspeccionar URL > Solicitar indexación" en las 4 landing pages y en /services.
2. **Bing Webmaster Tools**: importar desde GSC (1 clic). Bing alimenta a ChatGPT y Copilot.
3. Revisar en 7 días con `site:iloveyoubarcelona.com` en Google.

## 3. Canales por velocidad de venta
| Prioridad | Canal | Por qué | Acción |
|---|---|---|---|
| A | **Perfil de Google (GBP)** | El que convierte más rápido en "photographer near me" | Posts 17/12 y 20/12 (ya en el plan). Luego 1 post por semana. Subir 20 o más fotos con geoetiqueta de Barcelona. Reseñas: objetivo 5 antes de febrero |
| A | **Marketplaces de fotógrafos** | Ya tienen la demanda turística y no necesitan SEO | Darse de alta en Flytographer, Localgrapher, Shoot My Travel y la sección de Experiencias de Airbnb (comprobar las comisiones de cada una) |
| A | **Partners locales** | Las propuestas de matrimonio se deciden fuera de Google | Joyerías de anillos, floristerías, wedding/proposal planners, rooftops y conserjes de hotel boutique (Born, Gòtic, Eixample). Ofrecer comisión del 10% o una sesión gratis por cada 3 referidos |
| B | **Instagram @iloveyouarchives** | Es la prueba del estilo | Enlace en la bio a /contact con UTM. 3 reels por semana con los casos reales (giulicami, ameale, launico, wooreejaehyun). CTA "San Valentín: plazas limitadas" |
| B | **Google Ads (pequeño)** | Intención muy alta en "proposal photographer barcelona" | €5–10 al día, solo con keywords de propuesta y pareja en EN/ES, enviando a las landing pages. Arrancar del 15/01 al 14/02 |
| C | **Contenido/SEO** | Tarda de 3 a 6 meses en dar resultados | 1 artículo al mes: "Best places to propose in Barcelona", "Lugares secretos para una sesión de pareja en Barcelona", "Rain plan". Enlazarlos a las landing pages |
| C | **Directorios/citas** | Autoridad y SEO local | Bodas.net / WeddingWire (propuestas), Yelp, Apple Business Connect, Bing Places. El mismo NAP en todos: I Love You Barcelona · +34 674 404 534 · hola@iloveyoubarcelona.com |

## 4. Oferta San Valentín (propuesta)
- "Love & The City · San Valentín": se reserva antes del 31/01 y se hace la sesión entre el 1 y el 28/02, con 5 fotos extra o 1 impresión fine-art incluida. Máximo 6 plazas, para que la escasez sea real.
- Propuestas: paquete con un plan B en caso de lluvia y localización scouteada.

## 5. Medición
- GBP: llamadas, clics a la web y solicitudes de ruta (semanal).
- GSC: impresiones y clics de las 4 landing pages.
- UTM en todos los enlaces externos: `?utm_source=instagram&utm_medium=bio` y similares.
- Preguntar siempre en el formulario de contacto "¿Cómo nos encontraste?".

## 6. Próximas tareas (Code)
- [ ] Redactar los textos de los posts de GBP de enero y febrero (falta que Miguel ponga las fotos)
- [ ] Mensaje para pedir reseñas (WhatsApp/email, ES/EN) con el enlace directo para reseñar
- [ ] Email/DM de outreach a partners (joyerías, planners, hoteles) y una lista de 20 prospectos
- [ ] Copys de Google Ads (EN/ES) para la campaña de San Valentín
- [ ] Primer artículo: "Best places to propose in Barcelona"
- [ ] Lote web: sección de reseñas, footer con el teléfono, orden de paquetes en móvil, H1 en about/contact
