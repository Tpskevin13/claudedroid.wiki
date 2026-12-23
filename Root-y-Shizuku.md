[![](https://tpskevin13.github.io/claudedroid/assets/flag-gb.svg) English](Root-and-Shizuku) · ![](https://tpskevin13.github.io/claudedroid/assets/flag-es.svg) **Español** · [![](https://tpskevin13.github.io/claudedroid/assets/flag-cn.svg) 中文](Root-与-Shizuku)

**Configuración → Acceso avanzado** permite que Claude ejecute comandos del sistema. Las dos opciones vienen apagadas y la mayoría no las necesita.

| | Superusuario (root) | Shizuku |
| --- | --- | --- |
| Necesita root | Sí (Magisk, KernelSU…) | No |
| Qué puede hacer | Todo, también romper el sistema | Lo mismo que una computadora con adb |
| Android | 8 o más nuevo | 8 o más nuevo |
| Al reiniciar | Sigue funcionando | Hay que iniciar Shizuku de nuevo |

## Shizuku

1. Instalá [Shizuku](https://shizuku.rikka.app/) y abrilo.
2. Inicialo con la **Depuración inalámbrica** (Android 11 o más nuevo) o desde una computadora. La app explica cómo.
3. Activá **Shizuku** en Claudedroid y autorizalo.
4. El **Estado de Shizuku** tiene que decir *Iniciado y autorizado*.

Probalo: *"Usá Shizuku para decirme la temperatura de la batería."*

## Root

1. Activá **Superusuario (root)**.
2. Permití a Claudedroid en la ventana de tu gestor de root.

> Root todavía no se probó en un celular rooteado. [Contanos](https://github.com/Tpskevin13/claudedroid/issues/new) cómo te fue.

## Seguridad

- El chat muestra **cada comando entero** y espera tu OK. No hay "permitir siempre", y no se puede aprobar desde las notificaciones, el widget ni el enlace web.
- Rechazá lo que no entiendas, o pedile a Claude que te lo explique. Un comando equivocado puede borrar tus datos o hacer que el celular no arranque.
- **El root es para toda la app.** Cuando permitís a Claudedroid en tu gestor de root, los comandos de la terminal y los otros comandos de Claude también podrían usar `su`. Para sacarlo del todo, apagá la opción **y** quitá a Claudedroid en tu gestor de root.
