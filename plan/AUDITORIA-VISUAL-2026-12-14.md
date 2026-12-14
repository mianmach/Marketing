# Auditoría visual · iloveyoubarcelona.com (14/12/2026)
Revisada en escritorio (1440) y móvil (390), con las fotos cargadas. Criterio: pulido, no rediseño.

## Veredicto
La base ya es cara: serif cursiva (Ivy Presto), crema, café y rojo, fotos de película, voz propia. Lo que la hace sentir plana es **que no se mueve nada**: el CSS actual desactiva a propósito las animaciones de entrada de Squarespace (`.ily-h .preFade{transition:none!important}`), y la primera pantalla desperdicia la mejor foto.

## Hallazgos (por impacto)
| # | Hallazgo | Quién lo arregla |
|---|---|---|
| 1 | La foto de apertura (Sagrada Família entre dos caras) es una franja de ~280 px. Es el primer impacto y está recortada | Chat (editor) |
| 2 | Sin movimiento: nada aparece, se eleva ni responde al cursor | **Code** (`plan/ily-polish.html`, ya probado en la web real) |
| 3 | El banner de cookies tapa los botones del hero en la primera visita (escritorio y móvil) | Chat (editor) |
| 4 | "Love stories" usa sans-serif; el resto de títulos, serif cursiva. Rompe la coherencia | Chat (editor) |
| 5 | Vacíos grandes antes de "Love stories", tras las FAQ y bajo el pie de página | Chat (editor) |
| 6 | Sin prueba social (reseñas): lo que más convence ahora | Pendiente (reseñas de Miguel) |
| 7 | El pie ya muestra teléfono, email e Instagram; el orden móvil de paquetes ya está en el CSS. Quedan reseñas | Hecho / pendiente |

## Qué hace la capa de pulido (v1)
- Cada sección aparece con un deslizamiento suave al hacer scroll (1 s, escalonado en pasos y tarjetas).
- Tarjetas de sesiones: se elevan 8 px con sombra suave y la foto hace zoom lento (1.05).
- Botones rojos con elevación; enlaces subrayados con subrayado animado.
- Respeta "reducir movimiento"; sin JavaScript todo se ve normal; se quita borrando el bloque.
- Probada: sin errores, hover verificado (tarjeta -8 px, foto 1.05).

## v2 (cuando quieras)
- Foto de apertura con zoom lento al cargar (efecto película).
- Barra fija "Check your date" en móvil tras pasar el hero.
- Grano de película muy sutil en la sección roja final.
- Sección de reseñas con el mismo lenguaje visual cuando lleguen.
