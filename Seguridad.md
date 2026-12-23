[![](https://tpskevin13.github.io/claudedroid/assets/flag-gb.svg) English](Security) · ![](https://tpskevin13.github.io/claudedroid/assets/flag-es.svg) **Español** · [![](https://tpskevin13.github.io/claudedroid/assets/flag-cn.svg) 中文](安全)

Claude Code es un agente: ejecuta comandos y edita archivos en tu celular. Así lo podés limitar.

## Lo básico

- Usá **Preguntar** y leé cada comando antes de permitirlo.
- Dale el permiso de almacenamiento solo si lo necesitás. Con ese permiso, Claude llega a tus fotos y descargas.
- Cuidado con textos, páginas y repositorios de otras personas: pueden traer instrucciones para engañar a Claude.
- Apagá lo que no uses: [Enlace web](Enlace-web), [Usar desde la compu](Usar-desde-la-compu), [Control del celular](Control-del-celular) y [Root y Shizuku](Root-y-Shizuku).

## Bloqueo y privacidad

En **Configuración → Seguridad**:

- **Bloquear Claudedroid:** con la huella, la cara o el PIN del celular.
- **Ocultar la pantalla:** en blanco en las apps recientes y sin capturas.
- **Permitir desde los avisos:** esos botones también funcionan con el celular bloqueado. Desactivalo si otra persona puede agarrarlo.
- **Avisos privados:** no muestran lo que escribió Claude.
- **Borrar todos los chats.**

## A dónde van tus datos

- Tus mensajes, y los archivos que Claude lee, van a Anthropic para obtener la respuesta, como en cualquier app de Claude.
- Los chats, las claves y las sesiones se guardan dentro de la app, en el celular.
- Si iniciás sesión en **Google Drive**, una copia de todo, también de tus cuentas, va a una carpeta oculta de tu propio Drive. [Ponele una contraseña](Copias-de-seguridad) para que nadie más pueda leerla.
- El enlace web y el enlace por internet de *Usar desde la compu* pasan por Cloudflare.

## Comprobar el APK

Cada versión tiene su SHA-256 y su análisis de virus en las [notas de la versión](https://github.com/Tpskevin13/claudedroid/releases). Desde la v2.2 todas están firmadas con este certificado:

```
52fb349f9418a98439e7f719fa8a9de9090b14035366bb541f2943976340e9be
```

```bash
apksigner verify --print-certs claudedroid-vX.Y-arm64.apk
```

**¿Por qué lo marca Dr.Web?** Lo llama `Tool.Linux.Proot.1`. Es [proot](https://github.com/termux/proot), el programa de código abierto de Termux que Claudedroid usa para ejecutar Claude Code sin root. Es una etiqueta de "herramienta", no un virus.
