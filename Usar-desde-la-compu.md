[![](https://tpskevin13.github.io/claudedroid/assets/flag-gb.svg) English](Use-from-Computer) · ![](https://tpskevin13.github.io/claudedroid/assets/flag-es.svg) **Español** · [![](https://tpskevin13.github.io/claudedroid/assets/flag-cn.svg) 中文](从电脑使用)

El celular se convierte en un **servidor MCP**: lo controla el Claude de tu computadora. No necesitás una cuenta de Claude en el celular.

Puede ejecutar comandos en la terminal, leer y escribir archivos y, si activás la accesibilidad, ver la pantalla, tocar y escribir.

## Activarlo

1. **Configuración → Claude → Usar desde la compu (MCP)**. En el primer inicio también podés elegir **Sin cuenta: usar desde la compu (MCP)**.
2. Tocá **Encender**.
3. Elegí la dirección:

| Dirección | Cuándo |
| --- | --- |
| **Misma Wi-Fi** | La computadora está en la misma red. Es más rápida |
| **Enlace por internet** | Otra red, o claude.ai. Un enlace https por Cloudflare |

## Conectarlo

**La forma fácil:** tocá **Prompt para tu IA** y pegá el mensaje en Claude Code, Claude Desktop u otra IA. Se conecta sola.

**A mano:**

- **Claude Code:** **Copiar comando de Claude Code** y ejecutalo en la terminal de la computadora.
- **claude.ai o la app de Claude:** Configuración › Conectores › Agregar conector personalizado, y pegá el **enlace por internet**.
- **Claude Desktop, misma Wi-Fi:** **Copiar config de Desktop** y pegala en `claude_desktop_config.json` (Configuración › Desarrollador › Editar configuración). Necesita Node.js en la computadora. Reiniciá Claude Desktop.
- **Otro cliente MCP:** usá la dirección como un servidor *Streamable HTTP*.

## Probalo

- *"Mostrame los archivos de la carpeta Descargas de mi celular."*
- *"Ejecutá `python --version` en el celular."*
- *"Sacá una captura del celular y decime qué ves."* (necesita el **Control de la pantalla**)

## Seguridad

- **La dirección tiene la clave.** Quien la tenga puede usar el celular: compartila solo con tu computadora.
- En una Wi-Fi pública usá el enlace por internet. La dirección de la Wi-Fi no va cifrada.
- **Clave nueva** hace que las direcciones viejas dejen de funcionar.
- Se apaga solo después de 50 intentos con una clave incorrecta.
- Acá Claudedroid no pregunta antes de cada acción: lo hace el Claude de tu computadora. Revisá sus permisos.
- Apagalo cuando termines.
