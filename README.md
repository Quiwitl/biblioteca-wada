# Biblioteca Sanzo Wada

Las 581 combinaciones de color del *Haishoku Sōkan* (配色総鑑, 1933–1934) de Sanzo Wada, ordenadas como lomos en un estante. Cada una se abre en cuatro páginas: sus colores, su papel calado, su uso en una interfaz y lo que te puedes llevar.

**Ábrela aquí:** https://quiwitl.github.io/biblioteca-wada/

Es una sola página (`index.html`), sin instalación ni servidor. Funciona en el navegador, en computadora y en celular.

## Qué puedes hacer

- **Recorrer** las 581 combinaciones por número, por familia de color o por cantidad de colores, y filtrar por tomo.
- **Buscar** por número («82», «II 12»), por nombre en japonés, romaji, inglés o español («azul marino»), o por un color: escribe un HEX, elígelo en el selector o tómalo de la pantalla con el cuentagotas (en navegadores Chromium).
- **Ver cada combinación** con sus colores en HEX, RGB, CMYK y OKLCH, y cambiar su patrón entre trece motivos, siete de ellos clásicos de Japón (seigaiha, shippō, kikkō, ichimatsu, uroko, kanoko y yagasuri).
- **Ver todas las combinaciones de un color.**
- **Contraste** WCAG de cada par de colores.
- **Usarla en una interfaz:** qué color va de fondo, cuál de texto y cuál de acento, con el más claro y con el más oscuro de fondo.
- **Escalas** de nueve tonos de cada color, con el mismo matiz.
- **Llevártela:** copiar como HEX, CSS, SCSS, JSON o Tailwind; descargar la paleta para Adobe (`.ase`) o GIMP e Inkscape (`.gpl`); descargar el papel como fondo de pantalla (PNG o SVG); copiar un enlace directo a la combinación.
- Modo claro u oscuro. Respeta «reducir movimiento».

Atajos: `/` busca; en una combinación, `←` y `→` pasan a la anterior o la siguiente y `Esc` la cierra.

## De dónde salen los datos

Los valores CMYK y las combinaciones del tomo I vienen del conjunto de datos abierto [dictionary-of-colour-combinations](https://github.com/mattdesl/dictionary-of-colour-combinations) de Matt DesLauriers (licencia MIT), basado en el trabajo de Dain M. Blodorn Kim. El tomo II viene del paquete [sanzo-wada-colors](https://github.com/estevesjh/sanzo-wada-colors) de Johnny Esteves, con la digitalización de [Shikifu Codex](https://shikifucodex.com). Shikifu Codex no publica una licencia y pide apoyar la obra comprando los libros impresos: la edición de Seigensha, *A Dictionary of Color Combinations*, vale la pena.

Los HEX vienen de tintas CMYK impresas: en pantalla son una aproximación.

Las transiciones siguen recetas de [transitions.dev](https://transitions.dev) y los íconos son de [Tabler](https://tabler.io/icons). Los patrones y los textos son propios.
