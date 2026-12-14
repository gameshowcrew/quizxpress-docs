# QuizXpress Director

QuizXpress Director es una herramienta que te da un control avanzado sobre el show del quiz en curso. Tiene su propia interfaz, que puede ejecutarse en tu pantalla principal mientras el show del quiz se muestra en el proyector, el televisor o la pantalla LED conectados. Para ello, configura el escritorio de Windows en ‘modo extendido’ (pulsa la tecla Windows + P y elige ‘Extender’).

![](../../assets/images/image441.webp){ loading=lazy }

La interfaz de QuizXpress Director consta de un área de comandos (panel izquierdo), con todos los botones de comando disponibles en ese momento, y un conjunto de pestañas, cada una con una función distinta.

## Abrir Director

Hay dos formas de abrir la ventana de Director:

1. Marca ‘Abrir QuizXpress Director al iniciar’ en la pestaña Advanced de Quiz Setup para que Director se abra cada vez que empiece el show del quiz. Consulta [Abrir QuizXpress Director al iniciar](../../setup/other-settings-the-advanced-tab-page.md#abrir-quizxpress-director-al-iniciar).
2. En cualquier momento durante el show del quiz, pulsa la tecla ‘D’.

En configuraciones de varias pantallas, Director se abre en la pantalla opuesta a la del show del quiz. Así, si el show se ejecuta en el proyector y has extendido el escritorio en Windows, Director se abre en la pantalla de tu portátil. También puedes indicar explícitamente la pantalla del show del quiz en Quiz Setup (sección ‘Pantallas’).

Puedes cerrar Director cuando ya no lo necesites y volver a abrirlo en cualquier momento con la tecla ‘D’.

!!! note
    Si has iniciado un minijuego desde Director, termina ese juego antes de cerrar Director, o perderás el control sobre él.

## El área de comandos

El panel izquierdo muestra los comandos disponibles en ese momento, como ‘Siguiente (Espacio)’, ‘Gráfico (C)’ o ‘Puntuaciones (S)’. La lista cambia a medida que avanza el quiz.

Cuando el script de una diapositiva escribe en la consola de scripts o falla, aparece entre los botones de comando un botón ‘Script’ con el número de errores. Haz clic en él para abrir la consola de scripts. Consulta [Pruebas y depuración](../../advanced/scripting/debugging.md#durante-un-show).

Haz clic con el botón derecho en los botones de comando para ver estas opciones:

| Opción | Qué hace |
|---|---|
| ‘Tema’ | Colores ‘Claro’, ‘Oscuro’ o ‘Automático (según Windows)’ para Director. Consulta [Tema y opciones de Director](quizxpress-director-dark-mode.md). |
| ‘Animaciones de diapositivas’ | Reproduce las [animaciones de entrada](../../studio/other-functionality/entrance-animations.md) de la pregunta y las respuestas configuradas en Quiz Studio. Activado de forma predeterminada; desmárcalo para mostrar las diapositivas sin ellas. |
| ‘Errores de script’ | Lo visible que es la consola de scripts, y ‘Abrir la consola de scripts’. Consulta [Pruebas y depuración](../../advanced/scripting/debugging.md#durante-un-show). |

## Las pestañas

| Pestaña | Qué muestra | Cuándo se muestra |
|---|---|---|
| [‘Preguntas’](the-questions-view.md) | Vista general del quiz cargado y controles para navegar entre diapositivas | Siempre |
| [‘Jugadores / equipos’](the-teams-view.md) | Vista general de todos los jugadores/equipos y sus puntuaciones | Siempre |
| [‘Puntuación manual’](the-manual-scoring-view.md) | Botones para sumar o restar puntos rápidamente a uno o varios jugadores | Siempre |
| [‘Respuestas’](the-responses-view.md) | Vista general de las respuestas en tiempo real | No con un skin en papel |
| [‘Analyzer’](the-analyzer-view.md) | Las respuestas y los puntos de cada pregunta jugada hasta el momento | No con un skin en papel |
| [‘Puntuaciones de la ronda’](the-round-scores-view.md) | Puntuaciones y ganadores por ronda | Solo si el quiz tiene una diapositiva de fin de ronda |
| [‘Extensiones’](the-extensions-view-mini-games-and-plugins.md) | Minijuegos y plugins instalados, con controles para iniciarlos, detenerlos y configurarlos | No en la edición Home ni en modo headless |
| [‘Media Player’](the-media-player-tab.md) | Archivos multimedia (sonido, vídeo, imágenes) para reproducir o mostrar, además de un [panel de sonidos](the-media-player-tab.md#el-panel-de-sonidos) para reproducir archivos con un solo clic | Siempre |
| [‘Mobile’](the-mobile-tab.md) | Dispositivos móviles conectados y comandos para controlar las conexiones móviles | Solo con los teclados móviles activados en Quiz Setup |
| ‘Chat’ | Mensajes de chat de los jugadores y tus respuestas. Consulta [Chat instantáneo](the-mobile-tab.md#chat-instantaneo) | Cuando abres el chat en la pestaña Mobile o un jugador envía un mensaje de chat |
| [‘Hardware’](the-hardware-tab.md) | Estado de conexión de los receptores de pulsadores/teclados, marcadores y dispositivos Galaxy | Solo con un sistema de pulsadores, marcadores inalámbricos o dispositivos Galaxy configurados en Quiz Setup; no en modo headless |
| [‘Galaxy’](the-galaxy-tab.md) | Control manual de los dispositivos LED Galaxy | Solo con dispositivos Galaxy activados en Quiz Setup; no en modo headless |

### Pestañas de una diapositiva

Algunas diapositivas añaden una pestaña propia mientras se juegan:

| Pestaña | Diapositiva | Más información |
|---|---|---|
| ‘Number Bingo’, ‘Trivia Bingo’ o ‘Emoji Bingo’ | Ronda de Bingo. La pestaña se abre sola cuando empieza la ronda; si Director está en la misma pantalla que el show, se abre en esa pestaña en cuanto abres Director. Muestra las bolas jugadas, comprueba los cartones en papel y concede un Bingo. | [Ronda de Bingo](../../studio/slide-and-game-formats/bingo-round.md#jugar-una-partida-de-bingo) |
| ‘Trivia Feud’ | Trivia Feud. Revela respuestas, muestra una cruz, da los puntos al equipo que juega, establece un multiplicador de puntos o elige dos equipos al azar. | [Trivia Feud](../../studio/slide-and-game-formats/trivia-feud.md#modo-manual) |
| ‘Reveal Word Game’ | Juego de palabras con control manual. Revela letras, una vocal, una consonante, una palabra o todo, y elige al jugador. | [Juego de palabras](../../studio/adding-multimedia-content/word-game.md) |

## Estadísticas de votación

Cuando termina una pregunta con votación, una barra en la parte inferior de la ventana muestra cuántos jugadores han acertado (verde), no han votado y han fallado (rojo). Ciérrala con la cruz de la derecha; también desaparece cuando pasas a la siguiente diapositiva. La barra no se muestra en las rondas de Bingo, en las preguntas ‘Gana el más cercano’ ni con skins en papel.

![La barra de estadísticas de votación en la parte inferior de Director](../../assets/images/director-vote-statistics.webp){ loading=lazy }

## Mensajes en Director

Director muestra algunos mensajes en una barra en la parte superior de su ventana, nunca en la pantalla proyectada:

- ‘Quiz Show se está quedando sin memoria’: reinicia Quiz Show en un momento adecuado, por ejemplo entre dos rondas. Quiz Show puede continuar donde lo dejaste, con las puntuaciones.
- ‘El nuevo tema se usará la próxima vez que abras el Director.’: aparece después de cambiar el tema.

Cierra una barra con su cruz.

## Aplicación Mobile Director

También existe una aplicación móvil, Mobile Director (‘QuizXpress Director’ en las tiendas de aplicaciones), con casi la misma funcionalidad. Te permite controlar el quiz desde tu teléfono o tableta, para que puedas moverte e interactuar con tu público con más libertad. Conéctala con ‘Emparejar con el mando del presentador’ en la [pestaña Mobile](the-mobile-tab.md). Consulta [Aplicación de control remoto: Mobile Director](../using-mobile-keypads/using-the-mobile-apps.md#aplicacion-de-control-remoto-mobile-director).
