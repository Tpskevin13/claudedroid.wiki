[![](https://tpskevin13.github.io/claudedroid/assets/flag-gb.svg) English](Backups) · ![](https://tpskevin13.github.io/claudedroid/assets/flag-es.svg) **Español** · [![](https://tpskevin13.github.io/claudedroid/assets/flag-cn.svg) 中文](备份)

Hay dos maneras de guardar tus cosas:

- **Google Drive:** guarda todo solo, una vez por día, también tus cuentas.
- **Un archivo .zip:** lo hacés cuando querés y lo guardás donde quieras. No tiene tus cuentas.

## Google Drive

1. **Configuración → Google Drive → Iniciar sesión con Google**, y elegí tu cuenta.
2. La app te pregunta si querés una contraseña para las copias. Se recomienda ponerla.
3. La primera copia empieza sola. Después se hace una por día, con Wi-Fi, si algo cambió.

| Tiene | No tiene |
| --- | --- |
| Tus cuentas de Claude y GitHub, la clave de API y los servidores MCP | El bloqueo de la app |
| Los chats y sus adjuntos | Los programas instalados |
| Los proyectos con sus archivos (los podés sacar) | Archivos de más de 200 MB, `node_modules` y otras carpetas que se vuelven a crear |
| Tus skills, instrucciones y ajustes | |

Va a una carpeta oculta de tu propio Drive que solo abre Claudedroid. La app no puede ver tus otros archivos y nada pasa por otro servidor. De cada celular quedan las dos últimas copias.

> **Poné una contraseña.** La copia tiene tus cuentas: quien entre a tu cuenta de Google podría recuperarla. Con **Contraseña de las copias** se cifran en el celular antes de subirlas. Anotala: si la olvidás, nadie puede abrirlas.

### Recuperar todo

- **En un celular nuevo:** instalá Claudedroid y, en el paso de la cuenta, tocá **Recuperar de Google Drive**.
- **Si ya la estás usando:** **Configuración → Google Drive → Recuperar una copia**.

**Reemplaza** tus cuentas, el chat abierto, la lista de proyectos, los ajustes y los archivos con el mismo nombre. Lo demás queda. Las tareas programadas vuelven apagadas.

Si seguís usando los dos celulares, Claude le va a pedir a uno que inicie sesión de nuevo.

### Si no funciona

- **No aparece ninguna cuenta:** el celular necesita los servicios de Google. Usá el archivo .zip.
- **Google no reconoce esta versión:** solo funciona con el APK de [GitHub](https://github.com/Tpskevin13/claudedroid/releases/latest). Si ya usás ese, probá más tarde. Si la compilás vos, tiene otra firma.

## Un archivo .zip

1. **Configuración → Almacenamiento → Hacer una copia de seguridad**.
2. Activá **También los archivos de los proyectos** si los querés.
3. Tocá **Elegir dónde guardar**: el celular, Drive u otra app.

| Tiene | No tiene |
| --- | --- |
| Los chats y sus adjuntos | Tu sesión, las claves y los tokens |
| La lista de proyectos | Los servidores MCP |
| Tu perfil y las instrucciones de Claude | El bloqueo de la app |
| Los ajustes de la app | Las partes de `settings.json` que ejecutan comandos |
| Los archivos de los proyectos, si lo elegís | Archivos de más de 50 MB, `node_modules` y otras carpetas que se vuelven a crear |

> El .zip **no está cifrado** y tiene tus chats. Guardalo en un lugar privado.

### Restaurarla

En este celular o en otro: **Configuración → Almacenamiento → Restaurar una copia**, y elegí el .zip.

- **Reemplaza** el chat abierto, la lista de proyectos y los ajustes. Tus chats anteriores quedan.
- Si trae los archivos de los proyectos, los que tengan el mismo nombre se reemplazan.
- En otro celular tenés que iniciar sesión de nuevo.

Hacela con la v3.6 o más nueva: las anteriores no guardaban los adjuntos que están en el almacenamiento del celular.
