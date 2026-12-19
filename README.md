# Teleprompter · Novena Día 3 · La Fe

Teleprompter del dramatizado con la pista de 16:15 (música, canciones y efectos ya puestos en su momento) y sincronización en vivo entre el PC y los celulares de los narradores.

**Página:** https://viveministeriointernacional-dev.github.io/telepronter/

## Uso en vivo (PC + celulares)

1. **PC (control):** abre la página, toca **📡 En vivo** y luego **Soy el control (PC)**. El audio suena solo en el PC.
2. **Celulares (narradores):** abre
   `https://viveministeriointernacional-dev.github.io/telepronter/?rol=narrador`
   o toca **📡 En vivo** y luego **Soy narrador**. No suenan y no tienen botones de control: solo siguen el guion.
3. Todo lo que haga el PC lo ven los celulares al instante: Play, pausa, ±5 s, ◀ Línea / Línea ▶, tocar una línea de la lista y los cambios guardados en el editor.

Todos entran siempre a la sala fija `novena-dia3-vive`.

Arriba aparece el estado. Debe decir lo mismo en todos los dispositivos (sala y versión):

| Mensaje | Qué significa |
|---|---|
| `Controlando · … · 3/3 servidores · v9` (PC) | El control está conectado. Con 1/3 basta. |
| `Siguiendo al control · …` (celular) | Todo bien. |
| `Conectado, esperando al control` | El celular está conectado, pero el PC no está en modo control. |
| `Conectando…` | Ese dispositivo no llega a los servidores: revisa el internet o usa datos móviles. |
| `⚠ Sin señal del control` | Se cayó la conexión del PC. |

Si un dispositivo no muestra la versión más nueva (`v9`), recarga la página (en el PC: Ctrl + Shift + R; en iPhone: pestaña privada de Safari).

## Modo por líneas (recomendado en vivo)

En el PC toca **Modo: pista** para cambiar a **Modo: por líneas**. La pista fija deja de sonar y la obra va al ritmo de los actores:

- **▶ Empezar / ▶ Siguiente**, **Espacio** o **N**: pasa a la siguiente línea y dispara su efecto (toc, portazo, campana, burro, redoble, caja…).
- Las canciones arrancan en su línea (villancico de inicio, ronda, pesebre, reparto y refrigerio), siguen en bucle mientras dure la escena y se apagan suavemente al cambiar de escena.
- **P** o **◀ Línea**: vuelve una línea atrás, sin repetir el efecto. Tocar una línea de la lista salta a ella sin efectos y pone la música de su escena.
- **⏮ Inicio**: vuelve al principio y apaga todo.
- Los celulares en vivo siguen la línea exacta del PC.

Para volver a la pista de 16:15, toca otra vez el botón de modo.

## Líneas resaltadas por narrador

Cada narrador abre su propio link:

- **Santi:** `https://viveministeriointernacional-dev.github.io/telepronter/?rol=narrador&quien=santi`
- **Valery:** `https://viveministeriointernacional-dev.github.io/telepronter/?rol=narrador&quien=valery`

En su turno aparece **TE TOCA** con borde dorado. Las líneas de los demás se ven más tenues, sus próximas líneas salen marcadas con **TÚ** y arriba dice cuántas líneas faltan para su próximo turno. En **📡 En vivo** también se puede elegir **Soy: Santi / Valery**, o copiar sus links desde el PC.

## Controles

- **Espacio:** play / pausa (en modo por líneas: siguiente línea) · **← →:** ±5 s (solo en modo pista) · **P / N:** línea anterior / siguiente.
- **✎ Editar guion:** cambia el segundo, el tipo, el personaje, el texto o el efecto de cada línea, y agrega o borra líneas. **Guardar** lo deja en ese navegador y, en modo en vivo, lo manda a los narradores. **Restaurar original** vuelve al guion de siempre. Los efectos y las canciones de la pista no se mueven al editar: solo el texto.
- **Efectos sueltos:** botones para repetir un efecto o poner un villancico a mano.

## Cómo funciona la sincronización

La página usa servidores MQTT públicos y gratis por WebSocket (EMQX, HiveMQ y Mosquitto), conectándose a los tres a la vez. No necesita cuentas ni claves. Estos servidores no tienen garantía de estar siempre disponibles, y cualquiera que conozca el nombre de la sala podría ver el guion o mandar mensajes a ella. Si falla el internet el día del evento, el plan B es que los narradores vean la pantalla del PC.

## Archivos

- `index.html`: la página completa (guion, controles, editor y sincronización en vivo).
- `audio/novena_master.mp3`: pista completa de 16:15.
- `audio/fx/`: efectos y villancicos sueltos.
- `vendor/mqtt.min.js`: librería [MQTT.js](https://github.com/mqttjs/MQTT.js) 5.18.0 (licencia MIT, en `vendor/mqtt-LICENSE.md`).
