[![](https://tpskevin13.github.io/claudedroid/assets/flag-gb.svg) English](Installation) · ![](https://tpskevin13.github.io/claudedroid/assets/flag-es.svg) **Español** · [![](https://tpskevin13.github.io/claudedroid/assets/flag-cn.svg) 中文](安装)

## Qué necesitás

- Un celular de 64 bits (`aarch64`) con Android 8 o más nuevo.
- Internet para la primera configuración, mejor por Wi-Fi: solo Claude Code pesa unos 233 MB.
- Para chatear: una suscripción de Claude (Pro o Max), una cuenta de Anthropic Console o una API key.

## 1. Instalá la app

1. Descargá `claudedroid-vX.Y-arm64.apk` desde [Releases](https://github.com/Tpskevin13/claudedroid/releases/latest).
2. Abrilo. Android te pide permitir instalaciones desde ese navegador o administrador de archivos: permitilo.
3. Si Play Protect lo bloquea, tocá **Más detalles → Instalar de todas formas**.

> ¿Venís de la v2.1 o anterior? Primero desinstalala, porque en la v2.2 cambió la clave de firma. Eso borra tus chats y la sesión, así que antes exportá lo que quieras conservar.

## 2. Primera configuración

1. **Idioma:** inglés, español o chino simplificado.
2. **¿Instalar Claude Code?** No se descarga nada hasta que elijas **Instalar Claude Code**. Se descarga en segundo plano y podés salir de la app: una notificación te avisa cuando termina.
3. **Tema:** lo podés cambiar después.
4. **Iniciá sesión** de una de estas formas:

| Opción | Para quién |
| --- | --- |
| Recuperar de Google Drive | Ya usaste Claudedroid y guardaste una [copia en tu Drive](Copias-de-seguridad): vuelve todo, también tu cuenta |
| Suscripción de Claude | Tenés un plan Pro o Max. Es la recomendada |
| Anthropic Console | Pagás lo que usás con créditos de la API |
| API key | Ya tenés una key (empieza con `sk-ant-`) |
| Sin cuenta: usar desde la compu (MCP) | Solo querés controlar el celular desde la computadora. Mirá [Usar desde la compu](Usar-desde-la-compu) |

5. **Herramientas:** son opcionales. Git y ripgrep son las más útiles para Claude. Podés agregar más después en **Configuración → Trabajo → Herramientas**.

## Cancelar la descarga o saltarla

Desde la v3.2 podés tocar **Cancelar la descarga** en la pantalla o en la notificación, o elegir **Ahora no**. La terminal, las herramientas y la configuración siguen funcionando. El chat no puede responder sin Claude Code: te avisa y te ofrece instalarlo.

Iniciar sesión con tu cuenta de Claude también necesita Claude Code. Una API key se puede guardar sin él.

## Actualizar

- **La app:** **Configuración → Acerca de** avisa cuando hay una versión nueva. La descarga se compara con el SHA-256 de GitHub y Android te pide confirmar. La **Actualización automática** (apagada al principio) busca cada 12 horas con Wi-Fi.
- **Claude Code:** busca actualizaciones una vez por día. Para hacerlo ahora, tocá **Versión de Claude Code** en la misma página.

Tus chats, la sesión y los archivos se conservan.

## Desinstalar

Se desinstala como cualquier app. Se borra todo lo que tiene adentro, también los chats y la sesión. Los archivos del almacenamiento del celular quedan. Si querés conservar los chats, antes hacé una [copia de seguridad](Copias-de-seguridad).
