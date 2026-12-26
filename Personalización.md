[![](https://tpskevin13.github.io/claudedroid/assets/flag-gb.svg) English](Customization) · ![](https://tpskevin13.github.io/claudedroid/assets/flag-es.svg) **Español** · [![](https://tpskevin13.github.io/claudedroid/assets/flag-cn.svg) 中文](个性化)

## Cómo se ve

En **Configuración → Apariencia**:

- **Tema:** Oscuro, Negro, Claro y Medianoche, y cuatro con degradado: Nebulosa, Aurora, Atardecer y Océano.
- **Tamaño del texto** e **Idioma:** inglés, español o chino simplificado.
- **Uso del chat:** muestra los tokens y el costo debajo del nombre del proyecto. Con Pro o Max no pagás ese costo: es lo que saldría con la API.
- **Inyección de código:** tus propios colores, burbujas e imagen de fondo. Tocá **Pedirle a Claude** y contale cómo la querés, o editá `~/.claudedroid/style.json`:

```json
{
  "background": "#101820",
  "backgroundEnd": "#203040",
  "accent": "#4FC3F7",
  "backgroundImage": "/ruta/a/la/imagen.jpg",
  "backgroundDim": 40
}
```

La app solo lee valores de ese archivo. Nunca ejecuta código.

## Cómo responde Claude

En **Configuración → Claude**:

- **Modelo y esfuerzo**, y **Modo de los chats nuevos**.
- **Tu perfil (.md):** quién sos y cómo querés las respuestas. Claude lo lee en todos los chats.
- **Ajustes de Claude Code:** su propio `settings.json`, para usuarios avanzados.

## Límite de RAM y CPU

En **Configuración → Trabajo → Límite de RAM y CPU**:

| Opción | Qué hace |
| --- | --- |
| **Recomendado** | La mitad de la RAM (hasta 4 GB) y menos prioridad |
| **Ahorro** | Un cuarto de la RAM y la mitad de los núcleos: más lento, pero calienta menos |
| **Sin límite** | Lo que Claude Code necesite |

## Uso por día

**Configuración → Trabajo → Uso** muestra un gráfico con los tokens y el costo estimado de cada día y cada proyecto. Con **Límite por día** te llega una notificación cuando un día lo pasa. Claude no se detiene.

Cuenta los chats y las tareas programadas de la app, no lo que hagas en la terminal.

## Opciones del chat

En **Configuración → Chat**: **Enviar con Enter**, **Mantener la pantalla encendida**, **Leer las respuestas en voz alta**, **Vibrar al terminar** y **Asistente del teléfono**.
