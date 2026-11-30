---
title: Copia de seguridad y restauración
description: Dónde guarda TomaNote tus notas, qué las borra y cómo hacer una copia manual hoy.
---

TomaNote es **local-first**: tus notas nunca se suben a ningún sitio, lo que también significa que no hay copia en un servidor a la que recurrir. Esta página explica qué se guarda, qué puede borrarlo y cómo mantener tu propia copia de seguridad hasta que llegue la exportación/importación.

## Dónde viven tus notas

- Cada nota y pestaña se guarda en el **almacenamiento local** de tu navegador, en una única entrada llamada `tabsData`.
- Los datos pertenecen al **perfil del navegador** que los creó, para el origen que uses (por ejemplo `https://tomanote.app`). Otro navegador, otro perfil, una ventana privada u otro dispositivo empiezan vacíos.
- Los navegadores permiten unos **5 MB** por origen: mucho texto plano, pero no ilimitado.

Consulta [Privacidad y datos](/es/guides/privacy/) para el panorama completo.

## Qué borra tus notas

- **Borrar los datos del sitio** — "Cookies y otros datos de sitios", "Imágenes y archivos en caché" junto con el almacenamiento, o una herramienta de limpieza del navegador.
- **Ventanas privadas / de incógnito** — todo se descarta al cerrar la ventana.
- **Restablecer o reinstalar el navegador**, o eliminar su perfil.
- **Limpieza de almacenamiento** por parte del navegador cuando va justo de espacio, que puede desalojar el almacenamiento local.

No hay **deshacer** para ninguno de estos casos: cuando la entrada `tabsData` desaparece, las notas desaparecen.

## Copia de seguridad manual (copiar y pegar)

Hasta que llegue la exportación, copiar es la vía fiable:

1. Abre la nota que quieras conservar.
2. Selecciona todo en el editor (`Ctrl+A` / `Cmd+A`) y cópialo (`Ctrl+C` / `Cmd+C`).
3. Pégalo en un archivo de texto de tu dispositivo: un archivo `.md` conserva el formato Markdown; un `.txt` conserva el texto plano.
4. Ponle al archivo el nombre de la nota y repite con cada nota que te importe.
5. Guarda los archivos en un sitio de confianza: una carpeta sincronizada, un disco externo o tu propia rutina de copias.

Incluye los títulos en los archivos o en sus nombres: las pestañas no forman parte del texto copiado.

:::tip
Haz una ronda de copia cada vez que una nota te importe. Son segundos por nota y es la única red de seguridad mientras la app no tenga botón de exportar.
:::

## Avanzado: copiar la entrada de almacenamiento

Si te manejas con las herramientas de desarrollo, puedes copiar el almacén completo en lugar de nota por nota:

1. Abre TomaNote y abre las herramientas de desarrollo del navegador.
2. Ve a **Aplicación → Almacenamiento local** y selecciona el origen de TomaNote.
3. Copia el valor de la clave `tabsData` y guárdalo como archivo `.json`.

Ese archivo es una instantánea de todas tus notas y pestañas. Consérvalo como copia; no lo edites a mano salvo que conozcas el formato, y guarda una copia del valor actual antes de escribir nada.

## Restaurar tus notas

- **Desde texto copiado:** crea una nota nueva y pega el texto. El formato se conserva cuando el origen era Markdown.
- **Desde una instantánea de `tabsData`:** es una operación manual y avanzada, hecha en las herramientas de desarrollo. Haz antes copia del valor actual, restaura solo una instantánea de confianza y recarga la app después.

## Sin sincronización entre dispositivos

No hay cuentas ni servidores, así que las notas no viajan solas de un dispositivo a otro. Cambiar de dispositivo implica hacer copia en el antiguo y restaurarla en el nuevo con los pasos de arriba.

## Próximamente en 0.6.x

La **exportación e importación nativa en JSON / `.tmnt`** está planificada para el hito **0.6.x**: un archivo con todas las notas y pestañas, restaurable en cualquier dispositivo. Esta página se reescribirá con los pasos exactos cuando llegue; mientras tanto, la copia manual es el flujo soportado.
