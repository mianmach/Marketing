# Instrucciones para Claude Chat: SEO de I Love You Barcelona
(Copia y pega TODO este texto en Claude Chat)

Hola Claude. Soy Miguel (I Love You Barcelona, www.iloveyoubarcelona.com, Squarespace). Claude Code me hizo una auditoría SEO. Tú tienes acceso a mi Squarespace, a Google Search Console y a mi computadora. Ejecuta este plan. Avanza sin preguntar salvo dudas reales; antes de publicar cambios grandes de texto, enséñamelos.

Datos fijos: Instagram siempre **@iloveyouarchives**. Email público siempre **hola@iloveyoubarcelona.com** (nunca el Gmail). WhatsApp +34 674 404 534. Precios: Love & The City 400 €, Wild At Heart 550 € (lista de espera), In The Mood For Love 650 €. Tono: cinematográfico, real, nada cursi.

## Paso 0: Search Console (primero)
1. Revisa Páginas > indexadas / no indexadas. Dime qué URLs no están indexadas y por qué. Pide indexación (Inspección de URL) de: /, /inicio, /couple-photoshoot-barcelona, /sesion-de-pareja-barcelona, /marriage-proposal-photographer-barcelona, /fotografo-propuesta-matrimonio-barcelona, /services, /servicios.
2. Confirma que el sitemap https://www.iloveyoubarcelona.com/sitemap.xml está enviado y sin errores.
3. Rendimiento (3 meses): lista las consultas con impresiones. Úsalas para los textos del paso 3.

## Paso 1: Squarespace, arreglos rápidos
1. Configuración > Avanzado > Inyección de código > ENCABEZADO: pega el bloque JSON-LD del final de este documento. Luego valida la home en https://search.google.com/test/rich-results.
2. Home (EN e ES): añade enlaces visibles a /couple-photoshoot-barcelona (ES: /sesion-de-pareja-barcelona) en la sección "Three chapters" y a /marriage-proposal-photographer-barcelona (ES: /fotografo-propuesta-matrimonio-barcelona) en "Planning to propose?". Añádelos también al footer.
3. Títulos SEO (Página > Configuración > SEO):
   - Home: `Couple Photographers in Barcelona | I Love You Barcelona`
   - /couple-photoshoot-barcelona: `Couple Photoshoot in Barcelona from €400 | I Love You Barcelona`
   - /services: `Prices: Couple Photo Sessions Barcelona | I Love You Barcelona`
   - /sesion-de-pareja-barcelona: `Sesión de fotos de pareja en Barcelona desde 400 € | I Love You Barcelona`
4. Borra los bloques de título vacíos en /about y /nosotros. Oculta el icono de carrito.
5. Crea página "Aviso Legal" (titular, NIF, email hola@, domicilio a efectos de notificaciones; pregúntame NIF/titular). Enlaza Aviso Legal y /privacy-policy en el footer.

## Paso 2: Google Business Profile
1. Si no existe, créalo: negocio de área de servicio (Barcelona, SIN dirección pública), categorías "Fotógrafo de bodas" (principal) y "Fotógrafo", web, teléfono, horario según disponibilidad, 20+ fotos de sesiones, servicios con precio, descripción con "fotógrafos de parejas y propuestas en Barcelona".
2. Copia el enlace para pedir reseñas (g.page/r/...) y el enlace del perfil. Añade el enlace del perfil dentro de "sameAs" en el JSON-LD.
3. Redacta los WhatsApp para pedir reseña (modelo abajo) a las parejas de /giulicami, /ameale, /launico, /wooreejaehyun. Yo los envío. Meta: 5 reseñas reales en 14 días. Nunca reseñas falsas ni a cambio de descuento.

## Paso 3: Contenido (enséñame borrador antes de publicar)
1. Reescribe /couple-photoshoot-barcelona y /sesion-de-pareja-barcelona a 700–900 palabras: cómo es la sesión, lugares no típicos (Born, Bunkers del Carmel, Montjuïc, Collserola), qué ponerse, qué pasa si llueve, precios de los 3 capítulos, FAQ (5 preguntas), enlaces a las historias reales y botón a /contact.
2. Igual con /marriage-proposal-photographer-barcelona y versión ES: mejores lugares para pedir matrimonio en Barcelona, cómo nos escondemos, precio claro, FAQ.
3. En cada historia (/giulicami, etc.) añade 2–3 párrafos y un subtítulo H2 con el barrio.
4. Cuando haya 3 reseñas: bloque de testimonios en home y landings, y añade "aggregateRating" al JSON-LD con los números reales.

## Paso 4: Continuo
- 1 publicación semanal en Google Business (foto + enlace).
- Revisar Search Console cada 2 semanas e informarme.

## Modelo de mensaje para pedir reseña (ES; haz también versión EN)
> ¡Hola [nombre]! Nos alegra mucho que les hayan gustado las fotos 🤍 Estamos empezando I Love You Barcelona y su opinión nos ayuda muchísimo a que otras parejas nos encuentren. ¿Nos dejarían una reseña cortita en Google? Les toma 1 minuto: [ENLACE]. Nuria & Miguel

## Bloque JSON-LD para Inyección de código (encabezado)
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "ProfessionalService",
      "@id": "https://www.iloveyoubarcelona.com/#business",
      "name": "I Love You Barcelona",
      "alternateName": "I Love You Barcelona: Couple & Proposal Photographers",
      "description": "Directed, cinematic couple and marriage proposal photo sessions in Barcelona, by Nuria Alférez and Miguel Manzano.",
      "url": "https://www.iloveyoubarcelona.com/",
      "email": "hola@iloveyoubarcelona.com",
      "telephone": "+34674404534",
      "image": "https://static1.squarespace.com/static/67bdabe9ae245a48627386aa/t/6ae74bb36a8cc7772f6f5c55/1793543091442/2.png?format=1500w",
      "priceRange": "€400–€650",
      "currenciesAccepted": "EUR",
      "areaServed": { "@type": "City", "name": "Barcelona" },
      "address": { "@type": "PostalAddress", "addressLocality": "Barcelona", "addressRegion": "Catalunya", "addressCountry": "ES" },
      "knowsLanguage": ["es", "en"],
      "founder": [
        { "@type": "Person", "name": "Nuria Alférez", "sameAs": "https://www.instagram.com/nuria.alferez/" },
        { "@type": "Person", "name": "Miguel Manzano", "sameAs": "https://www.instagram.com/ojodearbol/" }
      ],
      "sameAs": [
        "https://www.instagram.com/iloveyouarchives/"
      ],
      "hasOfferCatalog": {
        "@type": "OfferCatalog",
        "name": "Photo sessions",
        "itemListElement": [
          { "@type": "Offer", "price": "400", "priceCurrency": "EUR",
            "url": "https://www.iloveyoubarcelona.com/services",
            "itemOffered": { "@type": "Service", "name": "Love & The City: couple photoshoot in Barcelona", "description": "1.5 hours in Barcelona's streets, 15–20 edited photos delivered within 10 days." } },
          { "@type": "Offer", "price": "550", "priceCurrency": "EUR", "availability": "https://schema.org/PreOrder",
            "url": "https://www.iloveyoubarcelona.com/services",
            "itemOffered": { "@type": "Service", "name": "Wild At Heart: couple photoshoot in nature near Barcelona", "description": "2 hours in nature or mountains, 20–25 edited photos delivered within 10 days." } },
          { "@type": "Offer", "price": "650", "priceCurrency": "EUR",
            "url": "https://www.iloveyoubarcelona.com/services",
            "itemOffered": { "@type": "Service", "name": "In The Mood For Love: intimate couple session in Barcelona", "description": "Private, tasteful intimate session. 20–25 edited photos delivered within 10 days. Nothing is shared without written consent." } },
          { "@type": "Offer",
            "url": "https://www.iloveyoubarcelona.com/marriage-proposal-photographer-barcelona",
            "itemOffered": { "@type": "Service", "name": "Marriage proposal photography in Barcelona", "description": "Hidden photographers capture your surprise proposal in Barcelona." } }
        ]
      }
    }
  ]
}
</script>
