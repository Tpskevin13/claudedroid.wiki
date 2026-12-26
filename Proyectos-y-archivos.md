[![](https://tpskevin13.github.io/claudedroid/assets/flag-gb.svg) English](Projects-and-Files) · ![](https://tpskevin13.github.io/claudedroid/assets/flag-es.svg) **Español** · [![](https://tpskevin13.github.io/claudedroid/assets/flag-cn.svg) 中文](项目与文件)

Un proyecto es una carpeta con sus propios chats. Claude trabaja dentro de esa carpeta. **General** es el de todo lo demás.

## Crear o agregar uno

Tocá el nombre del proyecto, arriba en el chat:

- **Proyecto nuevo:** crea una carpeta en `Claudedroid`, en el almacenamiento del celular, así la encontrás con cualquier administrador de archivos. Puede estar vacío, o empezar con los primeros archivos de una página web, un script de Python, un bot de Telegram o una API.
- **Proyecto nuevo → Desde GitHub:** uno de tus repositorios, o cualquier otro con su dirección. Va a `~/projects`, adentro de la app.
- **Agregar una carpeta:** una que ya tenés. Los archivos del celular están en `~/storage/shared`.
- **Quitar un proyecto:** borra su chat de la app. La carpeta y sus archivos quedan.

> Los proyectos que usan `node_modules` funcionan mejor en una carpeta interna, como `~/projects/mi-app`: el almacenamiento compartido de Android no admite los enlaces que necesita npm. Creala en la terminal y usá **Agregar una carpeta**.

## Ver y editar los archivos

**Menú → Archivos del proyecto** permite buscar, abrir, editar y compartir los archivos del proyecto, y crear nuevos.

Tocá un archivo y después **Editar** para abrir el editor: números de línea, los colores del código, deshacer y **Buscar**.

- **Preguntarle a Claude** lleva al chat las líneas que seleccionaste.
- Si Claude u otra app cambia el archivo mientras lo tenés abierto, elegís qué versión queda.
- Si la app se cierra antes de guardar, lo que escribiste está ahí cuando volvés a abrir el archivo.

## Git

**Panel de la sesión → Git** muestra qué cambió desde el último commit. Marcá los archivos, escribí qué cambió y tocá **Commit** o **Commit y push**. También podés hacer pull, cambiar de rama, leer el historial y descartar cambios.

- **La primera vez** puede instalar Git, crear el repositorio y, con **Crearlo en GitHub**, subirlo como privado.
- **Si algo falla** o hay conflictos, **Preguntarle a Claude** te explica el error y **Pedirle a Claude que los resuelva** los arregla.

Para hacer push, antes conectá tu cuenta: mirá [GitHub](MCP-y-GitHub#github).

## Ver la página que hizo Claude

**Menú → Ver la web** abre, dentro de la app, un servidor que inició Claude o un `index.html` del proyecto.

Ejemplo: *"Hacé una página con una lista de tareas e iniciá un servidor para que la vea."*

## Instrucciones para Claude

**Panel de la sesión → Instrucciones para Claude** escribe el `CLAUDE.md` del proyecto, que Claude lee al empezar cada chat. Por ejemplo:

```markdown
- Usá Python y explicá los comandos antes de ejecutarlos.
- No hagas commit sin preguntarme.
```

En **General**, estas instrucciones valen para todos los proyectos.

## Compartir un chat

**Panel de la sesión → Compartir este chat** crea un archivo Markdown para mandar por WhatsApp, Drive o correo.
