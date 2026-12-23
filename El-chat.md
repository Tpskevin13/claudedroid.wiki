[![](https://tpskevin13.github.io/claudedroid/assets/flag-gb.svg) English](The-Chat) · ![](https://tpskevin13.github.io/claudedroid/assets/flag-es.svg) **Español** · [![](https://tpskevin13.github.io/claudedroid/assets/flag-cn.svg) 中文](聊天)

## La pantalla

| Dónde | Botón | Qué hace |
| --- | --- | --- |
| Arriba | Menú | Tus chats (primero el último en el que escribiste), proyectos, archivos, terminal y configuración |
| Arriba | Nombre del proyecto | Cambia de proyecto |
| Arriba | Panel de la sesión | Carpeta, rama de Git, enlace web, Remote Control, MCP y control del celular |
| Arriba | Chat nuevo (lápiz) | Empieza de cero. El chat anterior queda en el menú |
| Caja de mensaje | + | Foto, imagen, archivo (hasta 30 MB), comandos rápidos y textos guardados |
| Caja de mensaje | Modo | Qué puede hacer Claude sin preguntar |
| Caja de mensaje | Modelo | El modelo y cuánto piensa Claude (esfuerzo) |
| Caja de mensaje | Micrófono | Dicta |
| Caja de mensaje | Enviar | Se convierte en **Detener** mientras Claude trabaja y la caja está vacía |

**Configuración → Acerca de → Ver el tutorial de nuevo** te los muestra en la pantalla.

## Tus chats

En el menú, mantené apretado un chat para **Subirlo**, **Bajarlo**, **Archivarlo** o **Borrarlo**. En **Más** le cambiás el nombre o lo compartís.

- **Orden:** los que no moviste van por el último mensaje que les mandaste. Abrir uno no lo mueve.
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

Mantené apretada una respuesta para copiarla, compartirla o escucharla con **Leer en voz alta**.

## Mientras Claude trabaja

- **Mensaje en cola:** escribilo y mandalo. Espera arriba de la caja de mensaje y sale cuando termina la respuesta. Tocalo para editarlo o quitarlo. Si detenés a Claude o hay un error, no se manda solo. La página del enlace web no tiene cola.
- **Comandos en segundo plano:** lo que Claude deja corriendo sigue después de su respuesta y con la pantalla apagada, hasta un día. Tocá **en segundo plano**, arriba de la caja de mensaje, para ver lo que escribe o detenerlo.
- **Cuando termina:** si el comando tardó más de un minuto y no estás mirando el chat, una notificación te muestra el final de su salida.

Android igual puede cerrar la app si le limita la batería: mirá [Solución de problemas](Solución-de-problemas).

## Archivos

Tocá el nombre de un archivo en una respuesta, o **Abrir** en un archivo que Claude creó o editó, para verlo, abrirlo en otra app o compartirlo. La vista previa muestra páginas web, imágenes, Markdown, código y texto.

## Comandos rápidos

Escribí `/` en la caja vacía, o tocá **+ → Comandos rápidos**: están los comandos de Claude Code, como `/compact`, y los textos que guardaste.

## Contexto y límites del plan

Un anillo muestra qué tan lleno está el chat. Cuando se llena, Claude se olvida del principio. Tocalo para ver los detalles, los límites de 5 horas y semanal de tu plan, y **Compactar**, que resume el chat para hacer lugar.

También ayuda abrir un chat nuevo para cada tema, y así gastás menos de tu plan.

## Fuera de la app

- **Notificaciones:** Claude sigue trabajando con la pantalla apagada, y podés responderle desde su notificación.
- **Widget:** muestra qué está haciendo Claude, con botones para permitir, rechazar y detener.
- **Cualquier app:** seleccioná un texto → **Preguntar a Claude**, o **Compartir → Claudedroid**.
- **Asistente:** **Configuración → Chat → Asistente del teléfono**.

## La terminal

**Menú → Abrir la terminal** abre Claude Code completo en la carpeta del proyecto. Con `/exit` quedás en una terminal común, y con `claude` volvés.

```bash
pkg install git python nodejs          # instalar herramientas
touch ~/.claudedroid/no-autostart      # no abrir Claude automáticamente
rm ~/.claudedroid/no-autostart         # volver a abrirlo
```
