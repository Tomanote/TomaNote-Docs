---
title: Aplicación móvil
description: La experiencia móvil de TomaNote 0.5.9 — lista de notas, barra de búsqueda superior y editor a pantalla completa.
---

Desde la **v0.5.9**, TomaNote en pantallas pequeñas (hasta 768 px) funciona como una **lista de notas** en lugar de una franja de pestañas de escritorio comprimida. Ves tus notas en un solo sitio, buscas desde la parte superior y abres cualquier nota en una superficie de escritura a pantalla completa.

*[Image: Mobile List View]*

## La lista de notas

Cada nota es una **fila a todo el ancho** en vez de una pestaña estrecha. Las filas comparten la misma altura, así que la lista mantiene un ritmo uniforme sin importar lo largo que sea cada título.

- Toca una fila para abrir esa nota en el editor a pantalla completa.
- Los controles de fijar, renombrar y eliminar están **en la propia fila**: ya no hay un submenú de pestaña aparte.
- La lista es la única superficie con scroll mientras navegas por tus notas.

### Notas fijadas

Las notas fijadas pasan a la **parte superior de la lista**, conservan su **título completo** (en la franja de escritorio se reducen a una estrella) y llevan la estrella de TomaNote. Una **línea fina** las separa del resto de la lista; solo aparece cuando hay al menos una nota fijada y una sin fijar, así que una lista con todo fijado no necesita separador.

### Solo vista de lista

El selector Lista / Cuadrícula está **bloqueado en la 0.5.9**: los controles de cuadrícula existen en el marcado pero permanecen ocultos e inertes. La vista de lista es la única disposición móvil de esta versión — la cuadrícula llegará más adelante.

### El estado de bienvenida

Con la lista vacía aparece la ilustración de bienvenida de TomaNote. En cuanto existe la primera nota, la ilustración se aparta para que tus filas ocupen toda la pantalla, y vuelve si eliminas la última nota.

## La barra de búsqueda superior

El campo de búsqueda está en la parte superior de la pantalla móvil, encima de la lista.

*[Image: Top Search Bar]*

- Escribe para filtrar tus notas abiertas **por título o por contenido**, igual que busca la [paleta de comandos](/es/guides/command-palette/).
- La coincidencia no distingue mayúsculas y es por subcadena; las filas que no coinciden se ocultan, y al vaciar el campo vuelven todas.
- Pulsa `Enter` para abrir la mejor coincidencia — la primera fila visible — y la consulta se limpia sola.
- Las notas creadas mientras hay un filtro activo también se filtran.
- La barra solo existe en el rango móvil: al pasar de 768 px la consulta se limpia, así que un término móvil olvidado nunca filtra la franja de pestañas de escritorio.

## El editor a pantalla completa

Al tocar una nota, la lista se convierte en una **superficie de escritura a pantalla completa** que cubre la lista de notas y llega hasta la barra inferior flotante, sin una franja muerta debajo.

*[Image: Full-Screen Editor]*

- El editor mantiene el mismo motor Markdown, las herramientas de formato y el comportamiento de teclado que en escritorio.
- Las herramientas siguen en la barra inferior: **Contenido** (deshacer, rehacer, copiar, pegar), **Fuente** (negrita, subrayado, cursiva), **Apoyar** y **Ajustes**, además del botón **+** para una nota nueva. Consulta [Herramientas](/es/guides/tools/).
- Los atajos de teclado son solo para escritorio: en dispositivos táctiles trabajas desde la barra inferior.

## El botón Volver

Con una nota abierta a pantalla completa, un botón **Volver** (`Return` en inglés) ocupa la esquina superior izquierda de la superficie de escritura.

Un solo toque ejecuta toda la transacción de cierre:

1. **Confirma** la edición actual — el editor en vivo se vuelca en el modelo de la nota.
2. **Guarda** las pestañas, exactamente como hace el bucle de autoguardado.
3. **Cierra** la superficie de escritura.
4. **Vuelve** a la lista de notas por el principio, sin recargar la página.

La etiqueta sigue tu idioma de interfaz al instante, y los lectores de pantalla anuncian la misma palabra que ves.

:::tip
Ese único toque es la forma segura de salir de una nota: guarda lo que escribiste en lugar de depender de la pausa del autoguardado.
:::
