# Diseño de la web de NexoCMD

Dirección: la de una herramienta profesional y sobria, como la propia app. Cabecera oscura con aire de terminal,
el resto claro u oscuro según el sistema, capturas reales grandes y poco adorno. Sin fotos de archivo, sin
testimonios ni cifras inventadas.

## Colores (roles)

| Rol | Claro | Oscuro |
|---|---|---|
| Fondo | `#ffffff` | `#0d1110` |
| Fondo alterno (secciones) | `#f4f7f6` | `#141a19` |
| Texto | `#16201e` | `#e7eeec` |
| Texto secundario | `#4d5c59` | `#a3b2ae` |
| Acento (turquesa de la marca, el de la app desde el 15-12-2026) | `#0f8069` | `#1fa88c` |
| Texto sobre acento | `#ffffff` | `#06120f` |
| Bordes | `#dde5e3` | `#25302e` |
| Cabecera (siempre oscura) | `#0b1413` → `#0f2a25` | igual |

Contraste: texto y botones por encima de 4,5:1 en los dos modos.

## Tipografía

- Letra del sistema (`-apple-system`, `Segoe UI`, `system-ui`): la de la app en cada plataforma.
- Monoespaciada (`ui-monospace`, `SF Mono`, `Cascadia Code`, `Consolas`) solo para detalles de terminal.
- Títulos: 700, interlineado 1,1; cuerpo 17 px, interlineado 1,6; ancho de texto de 60–70 caracteres.

## Medidas

- Espaciado en múltiplos de 8 px; secciones con 96 px arriba y abajo en escritorio, 56 px en móvil.
- Ancho máximo 1160 px. Radios: 10 px en botones, 14 px en capturas y tarjetas.
- Sombras suaves solo en las capturas.

## Componentes

- Botón principal (acento) y secundario (borde). Los dos con foco visible (anillo de 3 px del acento).
- Capturas con borde fino y sombra; las de iPhone con esquinas más redondeadas.
- Rejilla de funciones: tarjetas con título y dos líneas, sin iconos decorativos.

## Normas de contenido

- Nunca nombres de otras apps (norma del propietario).
- No anunciar lo que no funcione o no se haya probado (Kerberos no se anuncia).
- Gratis en todas las plataformas: no hablar de precios ni de compras.
- El correo de contacto sale de `_config.yml` (`contact_email`); nunca el correo personal.
