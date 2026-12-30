# Estante de color

Las 581 combinaciones de color del *Haishoku Sōkan* (1933–1934) de Sanzo Wada, ordenadas como lomos en un estante. Cada una se abre en cuatro páginas: sus colores, su tela tejida, su uso (una interfaz, un cuarto o ropa) y lo que te puedes llevar.

**Ábrela aquí:** https://quiwitl.github.io/biblioteca-wada/

Es una sola página (`index.html`), sin instalación ni librerías. Los cuartos, las prendas y las fotos del inicio son archivos aparte (`cuarto-*.js`, `sala-*.js`, `ropa-*.js` y `portada/`) que se piden solo al verlos. Funciona en el navegador, en computadora y en celular.

## Qué puedes hacer

- **Recorrer** las 581 combinaciones por número, por familia de color o por cantidad de colores, y filtrar por tomo.
- **Buscar** por número («82», «II 12»), por nombre («azul marino») o por un color: escribe un HEX, elígelo en el selector o toca la franja de colores.
- **Ver cada combinación** con sus colores en HEX, RGB, CMYK y OKLCH, y verla tejida en catorce motivos y cinco tejidos: punto, tafetán, sarga, espiga y tartán.
- **Ver todas las combinaciones de un color.**
- **Contraste** WCAG de cada par de colores.
- **Usarla en una interfaz:** qué color va de fondo, cuál de texto y cuál de acento, con el más claro y con el más oscuro de fondo.
- **Armar tu sala:** cuatro sofás, dos mesas, dos lámparas, dos plantas, dos cuadros, tapete, ventana y piso. Los muebles se arrastran a su lugar y cada pieza toma el color que elijas. De día o de noche, con luz neutra, fría o cálida; también hay una cocina.
- **Verla en ropa:** 98 prendas y seis conjuntos. Cada prenda se cambia y se pinta por separado, con sugerencias de color.
- **Dibujar tu propia tela:** un patrón tuyo en cinco tejidos.
- **Escalas** de nueve tonos de cada color, con el mismo matiz.
- **Llevártela:** copiar como HEX, CSS, SCSS, JSON o Tailwind; descargar la paleta para Adobe (`.ase`) o GIMP e Inkscape (`.gpl`); descargar la tela como fondo de pantalla (PNG o SVG); copiar un enlace directo a la combinación, con la sala, la tela o la ropa como las dejaste.
- **Oírla:** cada color tiene una nota, grave si es oscuro y aguda si es claro, así que cada combinación suena distinta al abrirse. Los sonidos se sintetizan en el navegador y se apagan en la barra o en «Acerca».
- Una intro breve al abrir, con sonido desde el principio; si el navegador no lo permite, ofrece un botón para verla con sonido. Se corta con un toque.
- Modo claro u oscuro. Respeta «reducir movimiento».

Atajos: `/` busca; en una combinación, `←` y `→` pasan a la anterior o la siguiente y `Esc` la cierra.

## De dónde salen los datos

Los valores CMYK y las combinaciones del tomo I vienen del conjunto de datos abierto [dictionary-of-colour-combinations](https://github.com/mattdesl/dictionary-of-colour-combinations) de Matt DesLauriers (licencia MIT), basado en el trabajo de Dain M. Blodorn Kim. El tomo II viene del paquete [sanzo-wada-colors](https://github.com/estevesjh/sanzo-wada-colors) de Johnny Esteves, con la digitalización de [Shikifu Codex](https://shikifucodex.com). Shikifu Codex no publica una licencia y pide apoyar la obra comprando los libros impresos: la edición de Seigensha, *A Dictionary of Color Combinations*, vale la pena.

Los HEX vienen de tintas CMYK impresas: en pantalla son una aproximación.

Los modelos de las prendas son de sus autores en Sketchfab: 94 con licencia CC BY 4.0 y 4 en CC0. La lista completa, con enlaces, está en «Acerca» dentro de la página. Se les cambió el material y el color.

Las transiciones siguen recetas de [transitions.dev](https://transitions.dev) y los íconos son de [Tabler](https://tabler.io/icons). Los patrones, los cuartos y los textos son propios.

## Autoría

Diseño y dirección: Atlahua Quiahuitl Martínez Obregón.
