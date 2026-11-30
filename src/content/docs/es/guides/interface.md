---
title: Vista general de la interfaz
description: Un recorrido por cada zona de la interfaz de TomaNote.
---

La interfaz de TomaNote se divide en varias zonas bien diferenciadas. En pantallas grandes tienes una barra lateral izquierda, una franja horizontal de pestañas, el editor y una barra lateral derecha con herramientas. En teléfonos y otras pantallas pequeñas la app pasa a una lista de notas, una barra de búsqueda superior y un editor a pantalla completa.

![interface-desktop-light](/screenshots/interface-desktop-light.png)

## Barra lateral izquierda (desktop)

La estrecha barra lateral izquierda te da acceso rápido a las acciones principales de la app, cada una con su tooltip. **Buscar** está arriba; el resto de botones están abajo:

- **Buscar** — abre la paleta de comandos (`Ctrl+K`).
- **Apoyar** — abre el modal de soporte.
- **Modo Zen** — entra en el modo de escritura a pantalla completa.
- **Atajos de teclado** — abre la ayuda de atajos (`Alt+/`).
- **Ajustes** — abre el modal de ajustes (`Alt+S`).

El logo de TomaNote está en la parte superior de la barra.

![interface-sidebar-left](/screenshots/interface-sidebar-left.png)

### Modo Zen

El modo Zen expande TomaNote a toda la pantalla con la API de pantalla completa del navegador, dejando solo la app y tu nota.

- Pulsa el botón **Modo Zen** de la barra lateral izquierda para entrar; púlsalo otra vez (ahora etiquetado **Salir del modo Zen**) para salir.
- `Esc` y los propios atajos de pantalla completa de tu sistema operativo también salen — el icono y la etiqueta del botón siempre reflejan el estado real.
- El modo Zen es solo presentación: nunca toca tus notas, tus pestañas ni el estado de guardado.

### Modal de soporte

El botón del **corazón** de la barra lateral izquierda — y de la barra inferior en móvil — abre el modal de soporte: un diálogo pequeño y accesible con cuatro acciones.

| Acción | Abre |
| --- | --- |
| ★ Dale una estrella a TomaNote | El repositorio de GitHub |
| Reportar un problema | El gestor de incidencias de GitHub |
| ☕ Invítame un café | buymeacoffee.com |
| ♥ Apoya en Ko-fi | ko-fi.com |

Los enlaces se abren en una pestaña nueva. Cierra el modal con su **X**, haciendo clic fuera o con `Esc`.

## Franja de pestañas

Tus notas abiertas viven como pestañas en una franja horizontal en la parte superior del área principal:

- Haz clic en una pestaña para cambiar a esa nota.
- Pasa el cursor sobre una pestaña para ver sus botones de **renombrar** y **eliminar**.
- Las pestañas **fijadas** se quedan al frente y conservan su emoji.
- Arrastra una pestaña para reordenarla, o pulsa `Alt+1` a `Alt+9` para saltar a una pestaña concreta.
- Pulsa **+** (o `Alt+N`) para crear una nota nueva.

![interface-top-tabs](/screenshots/interface-top-tabs.png)

## Editor

El área principal es el editor, donde escribes. Su fondo de papel puede ser **plano**, **rayado** o **cuadriculado** (ver [Ajustes](/es/guides/settings/)). Cuando no hay notas abiertas aparece el estado vacío: "¡Ups… nada por aquí!".

![interface-empty-state](/screenshots/interface-empty-state.png)

## Barra lateral derecha (desktop)

En escritorio (pantallas de 768 px o más) un panel estático a la derecha aloja las herramientas:

- **+** — crea una nota nueva.
- **Contenido** — rehacer, deshacer, copiar, pegar.
- **Fuente** — negrita, subrayado, cursiva.
- **Pestaña** — fijar, renombrar, eliminar la pestaña activa.

Consulta [Herramientas y barra lateral derecha](/es/guides/tools/) para más detalle.

## Móvil: lista, búsqueda y editor

En pantallas de hasta 768 px la disposición cambia por completo: la franja de pestañas pasa a ser una **lista de notas**, la búsqueda se mueve a una **barra superior** y abrir una nota ocupa toda la pantalla.

1. **La búsqueda** de arriba filtra la lista mientras escribes.
2. **La lista** muestra cada nota como una fila a todo el ancho, con las notas fijadas agrupadas primero.
3. **Toca una nota** para abrirla en el editor a pantalla completa.
4. **Volver**, en la esquina superior izquierda, confirma la edición, guarda y te devuelve a la lista.

La barra inferior conserva los grupos **Contenido** y **Fuente**, además de **Apoyar**, **Ajustes** y el botón **+**. Consulta [Aplicación móvil](/es/guides/mobile-app/) para el flujo completo.

![interface-mobile](/screenshots/interface-mobile.png)

## Indicador de guardado

Cuando dejas de escribir, aparece un pequeño indicador **Guardado** en la parte inferior derecha del editor. `Ctrl+S` lo muestra al instante.
