[![](https://tpskevin13.github.io/claudedroid/assets/flag-gb.svg) English](The-Chat) · ![](https://tpskevin13.github.io/claudedroid/assets/flag-es.svg) **Español** · [![](https://tpskevin13.github.io/claudedroid/assets/flag-cn.svg) 中文](聊天)

## La pantalla

| Dónde | Botón | Qué hace |
| --- | --- | --- |
| Arriba | Menú | Tus chats (primero el último en el que escribiste), proyectos, archivos, terminal y configuración |
| Arriba | Nombre del proyecto | Cambia de proyecto |
| Arriba | Panel de la sesión | Carpeta, [Git](Proyectos-y-archivos#git), enlace web, Remote Control, MCP y control del celular |
| Arriba | Chat nuevo (lápiz) | Empieza de cero. El chat anterior queda en el menú |
| Caja de mensaje | + | Foto, imagen, archivo (hasta 30 MB), comandos rápidos, mensajes guardados y [manos libres](#manos-libres) |
| Caja de mensaje | Modo | Qué puede hacer Claude sin preguntar |
| Caja de mensaje | Modelo | El modelo y cuánto piensa Claude (esfuerzo) |
| Caja de mensaje | Micrófono | Dicta. Mantenelo apretado para usar manos libres |
| Caja de mensaje | Enviar | Se convierte en **Detener** mientras Claude trabaja y la caja está vacía |

**Configuración → Acerca de → Ver el tutorial de nuevo** te los muestra en la pantalla.

## Tus chats

En el menú, mantené apretado un chat para **Subirlo**, **Bajarlo**, **Archivarlo** o **Borrarlo**. En **Más** lo fijás, le cambiás el nombre, lo compartís o lo ponés en la pantalla de inicio.

- **Orden:** los que no moviste van por el último mensaje que les mandaste. Abrir uno no lo mueve.
- **Fijados:** con **Más → Fijar arriba**, un chat queda siempre entre los primeros del menú, sea del proyecto que sea.
- **Archivados:** están arriba de todo, en **Archivados**. El buscador también los encuentra. Para sacarlos de ahí, mantenelos apretados y tocá **Desarchivar**.
- **Más de 50 en un proyecto:** los más viejos se archivan solos. Ninguno se borra si no lo borrás vos.

## Modos

| Modo | Qué hace Claude |
| --- | --- |
| **Preguntar** | Pregunta antes de editar archivos o ejecutar comandos |
| **Editar solo** | Edita archivos solo, pregunta antes de ejecutar comandos |
| **Planear** | Solo lee y planea. Empieza cuando tocás **Aprobar plan** |

Empezá con **Preguntar** hasta que sepas qué suele hacer Claude. El modo de los chats nuevos está en **Configuración → Claude → Modo de los chats nuevos**.

## Permisos

Cuando Claude necesita tu OK, el chat muestra qué quiere hacer, con **Permitir**, **Rechazar** y a veces **Permitir siempre**. Leé el comando antes de permitirlo.

También podés responder desde la notificación o el widget. Para desactivarlo: **Configuración → Seguridad → Permitir desde los avisos**.

## Tus mensajes

Mantené apretado uno de tus mensajes para:

- **Editar y volver a mandar.**
- **Deshacer cambios desde aquí:** los archivos que editó Claude vuelven a como estaban antes de ese mensaje. Primero te muestra cuáles.
- **Otro chat desde acá:** una copia con todo lo anterior a ese mensaje, que va a la caja para que lo cambies.

Mantené apretada una respuesta para copiarla, compartirla o escucharla con **Leer en voz alta**. Ahí, **Otro chat desde acá** hace una copia hasta esa respuesta, para probar otra cosa. El chat original queda como está.

## Manos libres

Tocá **+ → Manos libres**, o mantené apretado el micrófono. Hablás, Claude contesta en voz alta y vuelve a escuchar, sin tocar el celular.

- **Para terminar:** decí «terminar», o cerrá la barra de arriba de la caja de mensaje. También termina cuando salís del chat.
- **Para interrumpir:** tocá la barra mientras lee, y hablá.
- **Los permisos** nunca se responden por voz: te avisa que Claude está preguntando, y respondés en la pantalla.

Usa el reconocimiento de voz y la voz de tu celular.

## Mientras Claude trabaja

- **Mensaje en cola:** escribilo y mandalo. Espera arriba de la caja de mensaje y sale cuando termina la respuesta. Tocalo para editarlo o quitarlo. Si detenés a Claude o hay un error, no se manda solo. La página del enlace web no tiene cola.
- **Comandos en segundo plano:** lo que Claude deja corriendo sigue después de su respuesta y con la pantalla apagada, hasta un día. Tocá **en segundo plano**, arriba de la caja de mensaje, para ver lo que escribe o detenerlo.
- **Cuando termina:** si el comando tardó más de un minuto y no estás mirando el chat, una notificación te muestra el final de su salida.

Android igual puede cerrar la app si le limita la batería: mirá [Solución de problemas](Solución-de-problemas).

## Archivos

Tocá el nombre de un archivo en una respuesta, o **Abrir** en un archivo que Claude creó o editó, para verlo, abrirlo en otra app o compartirlo. La vista previa muestra páginas web, imágenes, Markdown, código y texto.

## Comandos rápidos

Escribí `/` en la caja vacía, o tocá **+ → Comandos rápidos**: están los comandos de Claude Code, como `/compact`, y los textos que guardaste.

Los **Mensajes guardados** son los que mandás seguido. Guardá uno desde **+ → Mensajes guardados**, o mantené apretado uno tuyo. Puede tener espacios para completar cada vez, entre llaves: `Revisá {archivo} y buscá {problema}`.

## Contexto y límites del plan

Un anillo muestra qué tan lleno está el chat. Cuando se llena, Claude se olvida del principio. Tocalo para ver los detalles, los límites de 5 horas y semanal de tu plan, y **Compactar**, que resume el chat para hacer lugar.

También ayuda abrir un chat nuevo para cada tema, y así gastás menos de tu plan.

## Fuera de la app

- **Notificaciones:** Claude sigue trabajando con la pantalla apagada, y podés responderle desde su notificación.
- **Widget:** muestra qué está haciendo Claude, con botones para permitir, rechazar y detener.
- **Cualquier app:** seleccioná un texto → **Preguntar a Claude**, o **Compartir → Claudedroid** con un texto, un enlace, una imagen o un archivo. Podés elegir **Resumir**, **Traducir**, **Explicar** o **Guardar en un proyecto**, o escribir tu propio mensaje.
- **Pantalla de inicio:** un chat puede tener su propio ícono, con **Más → Poner en la pantalla de inicio** en el menú. Un proyecto también: tocá su nombre, arriba en el chat.
- **Asistente:** **Configuración → Chat → Asistente del teléfono**.

## La terminal

**Menú → Abrir la terminal** abre Claude Code completo en la carpeta del proyecto. Con `/exit` quedás en una terminal común, y con `claude` volvés.

```bash
pkg install git python nodejs          # instalar herramientas
touch ~/.claudedroid/no-autostart      # no abrir Claude automáticamente
rm ~/.claudedroid/no-autostart         # volver a abrirlo
```
