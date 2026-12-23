[![](https://tpskevin13.github.io/claudedroid/assets/flag-gb.svg) English](Troubleshooting) · ![](https://tpskevin13.github.io/claudedroid/assets/flag-es.svg) **Español** · [![](https://tpskevin13.github.io/claudedroid/assets/flag-cn.svg) 中文](故障排除)

## Empezá por Diagnóstico

Desde la v3.3, **Configuración → Diagnóstico** revisa Claude Code, tu cuenta, la conexión, el sistema base, la batería, las notificaciones, el almacenamiento y el espacio libre. Tocá **Arreglar** al lado de lo que falle.

## Claude se detiene cuando salgo de la app

Android la está limitando. Andá a **Ajustes → Aplicaciones → Claudedroid → Batería** y elegí **Sin restricciones**. Xiaomi, Samsung, Huawei, Honor y otras marcas también tienen su propia lista de apps que "duermen": sacá a Claudedroid de ahí.

Esto también arregla las tareas programadas que no corren y los enlaces que se cortan.

## La instalación falló

Revisá internet y tocá **Reintentar**: es seguro. Para ver qué pasó, abrí la terminal y ejecutá:

```bash
cat ~/.claudedroid/install.log
```

También podés tocar **Continuar sin instalar** y hacerlo después desde el chat.

## La barra de progreso no avanza

Algunos pasos no informan su avance. Si nada cambia en más de 15 minutos, revisá la conexión y abrí la app de nuevo.

## El chat dice que Claude Code no está instalado

Cancelaste la descarga o elegiste **Ahora no**. Tocá el aviso y después **Instalar Claude Code**.

## No se pudo instalar una herramienta

Mirá el registro en la terminal:

```bash
cat ~/.claudedroid/tools.log
```

## No me llegan las notificaciones

Activalas en **Ajustes → Aplicaciones → Claudedroid → Notificaciones**.

## "aarch64 only"

Tu celular o su Android es de 32 bits, y Claude Code no lo admite.

## La actualización no se instala

- Android necesita **Permitir desde esta fuente** para Claudedroid.
- Desde la v2.1 o anterior, primero tenés que desinstalar. Mirá [Instalación](Instalación).

## La pantalla se cierra apenas se abre

Probablemente `proot` no pudo iniciar en tu celular. Reportalo con el modelo y la versión de Android.

## Empezar de cero

**Ajustes → Aplicaciones → Claudedroid → Almacenamiento → Borrar datos** borra todo lo que hay dentro de la app: chats, sesión y archivos internos. Antes hacé una [copia de seguridad](Copias-de-seguridad).

## Reportar un problema

En **Configuración → Diagnóstico**, tocá **Reportar un problema**. La app escribe un informe con el modelo del celular, las versiones, el resultado de los chequeos y los últimos registros de errores. Quita claves, enlaces, correos y nombres de carpetas, y nunca incluye tus chats.

Podés leerlo y editarlo antes de tocar **Abrir GitHub**. Revisalo: los issues son públicos. No se publica nada hasta que confirmes en GitHub.

Si la app no abre, [abrí un issue](https://github.com/Tpskevin13/claudedroid/issues/new) con el modelo del celular, las versiones de Android y Claudedroid, qué hiciste y qué pasó.
