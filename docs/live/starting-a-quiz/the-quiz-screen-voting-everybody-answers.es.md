# La pantalla del quiz

Después del vídeo de cuenta atrás aparece la pantalla del quiz y se reproducen las diapositivas de tu quiz. Esta página describe lo que ocurre en la pantalla con los distintos tipos de diapositiva, empezando por una pregunta de votación, en la que responden todos.

## Votación (todos responden)

El panel de información de la parte superior de la pantalla muestra:

1. El temporizador de cuenta atrás. Cuenta hacia atrás desde el tiempo configurado para la pregunta en QuizXpress Studio. Debajo del temporizador ves la posición de la pregunta en el quiz, como número de pregunta/número total de preguntas.
2. Los jugadores que han respondido. Primero muestra una cuadrícula de cuadrados, uno por mando, para dar una imagen general. Cuando quedan pocos mandos, muestra sus números y, cuando quedan aún menos, los nombres de los jugadores configurados en Quiz Setup, para que veas quién falta por responder.
3. El número de jugadores que han respondido.
4. El número de puntos de una respuesta correcta. Los puntos pueden disminuir con el tiempo, según los ajustes de la diapositiva en Studio.

![](../../assets/images/image407.webp){ loading=lazy }

Cuando todos los jugadores han respondido, o se ha acabado el tiempo, el sistema juzga todas las respuestas y suma o resta puntos. Un gráfico en la parte superior de la pantalla muestra:

| | |
|---|---|
| ![](../../assets/images/image408.webp){ width="368" loading=lazy } | El número de jugadores que respondieron correctamente, que respondieron incorrectamente y que no respondieron. |

Con los pulsadores Sony, una pregunta de votación funciona de forma algo distinta. En lugar de un contador en la parte superior de la pantalla, aparece un panel con el nombre y el avatar de cada equipo a medida que responde. Cuando todos han pulsado su pulsador, o la cuenta atrás ha llegado a cero, QuizXpress Live muestra todas las respuestas elegidas, las juzga y muestra las puntuaciones totales de todos los equipos:

| ![](../../assets/images/image409.webp){ width="160" loading=lazy } | ![](../../assets/images/image410.webp){ width="166" loading=lazy } | | ![](../../assets/images/image411.webp){ width="155" loading=lazy } |
|---|---|---|---|
| ![](../../assets/images/image412.webp){ loading=lazy } | | ![](../../assets/images/image413.webp){ loading=lazy } | ![](../../assets/images/image414.webp){ loading=lazy } |

Si cada voto se muestra en pantalla (con menos de 20 jugadores) se configura con ‘Mostrar comentarios individuales durante la votación (<20 jugadores)’ en la [pestaña Avanzado](../../setup/other-settings-the-advanced-tab-page.md) de Quiz Setup.

## Lo que ves en cada diapositiva

- **Animaciones de entrada.** Cuando la pregunta y las respuestas tienen una [animación de entrada](../../studio/other-functionality/entrance-animations.md), se reproduce después de la transición de la diapositiva. La cuenta atrás empieza cuando todo está en la pantalla, salvo que la opción ‘Cuenta atrás durante la animación’ de la diapositiva esté activada. La primera pulsación de Espacio (o ‘Siguiente’) muestra la diapositiva completa de una vez; la siguiente avanza como siempre. Para reproducir todas las diapositivas sin estas animaciones, desmarca ‘Animaciones de diapositivas’ en el menú que aparece al hacer clic con el botón derecho en los botones de comando de [QuizXpress Director](../quizxpress-director/index.md).
- **Los GIF animados** de una diapositiva se reproducen durante la cuenta atrás.
- **Los quizzes en dos idiomas** muestran los dos idiomas uno al lado del otro, o solo uno de ellos, según ‘Idioma mostrado’ en la sección ‘Dos idiomas’ de la [pestaña Pantallas](../../setup/customizing-the-look-the-screens-tab-page.md) de Quiz Setup. La opción de línea de comandos `-language` prevalece sobre este ajuste (consulta [Opciones de línea de comandos](../command-line-options.md)).
- **Fotos de perfil.** Los jugadores con un teléfono o una tableta que tienen foto de perfil aparecen con ella en el panel de fastest finger, la pantalla de bonificación y los marcadores.
- **Conexión móvil.** Cuando se cae la conexión con el servidor de mandos móviles, aparece un pequeño aviso con un indicador giratorio en la esquina inferior derecha mientras QuizXpress Live se vuelve a conectar.

## Fastest finger / bloqueo { #fastest-finger }

En una pregunta de fastest finger, solo puede responder el primer jugador que pulsa su pulsador. Una respuesta incorrecta cuesta puntos y la cuenta atrás continúa:

- Con ‘Bloquear al fallar’ activado (el ajuste habitual), el jugador que respondió mal no puede volver a responder a esta pregunta, y los demás jugadores tienen la oportunidad de pulsar. Cuando ya nadie puede pulsar, la pregunta termina.
- Sin bloqueo, el jugador puede volver a pulsar, tantas veces como permitan los ‘Intentos de respuesta’ de la diapositiva. Cuando todos los jugadores han agotado sus intentos, la pregunta termina y se muestra la respuesta correcta.
- Con ‘Continuar tras una respuesta correcta’, la pregunta sigue después de una respuesta correcta, para que otros puedan seguir pulsando. La respuesta correcta solo se muestra cuando termina la pregunta.

Estos ajustes se describen en [Propiedades avanzadas de la diapositiva](../../studio/advanced-slide-properties.md).

Una barra en la parte inferior de la pantalla muestra el nombre y el avatar del jugador que pulsó primero, la respuesta que dio y los puntos ganados o perdidos. Una gran marca de verificación verde indica que la respuesta era correcta.

El panel de información de la parte superior de la pantalla muestra, en cuadros separados, los jugadores que pulsaron y la hora a la que lo hicieron, ordenados de izquierda a derecha, empezando por el más rápido. También muestra los puntos que se pueden ganar, que pueden disminuir con el tiempo. No hay recuento de jugadores que han respondido, ya que eso no se aplica a una pregunta de fastest finger.

| ![](../../assets/images/image415.webp){ loading=lazy } | ![](../../assets/images/image416.webp){ loading=lazy } |
|---|---|

### Valoración automática o manual

Con ‘Valoración automática’ activada para una pregunta de opción múltiple en QuizXpress Studio, QuizXpress Live juzga la respuesta en cuanto un jugador pulsa un botón de opción múltiple de su pulsador. Los jugadores responden entonces con los botones A-B-C-D.

Con ‘Valoración automática’ desactivada, los jugadores pulsan el botón grande y dan su respuesta en voz alta, y tú la juzgas con el teclado (Y o N), el mando a distancia o QuizXpress Director (consulta [Controlar el quiz](../controlling-the-quiz.md)). Los pulsadores sin botones de opción múltiple, como los postes Sparkle, funcionan siempre así.

Mientras juzgas una respuesta hablada a una pregunta de opción múltiple con valoración manual, puedes pulsar la letra de la respuesta que dio el jugador (de A a F). La respuesta aparece entonces en el panel del pulsador, parpadeando en el color de esa respuesta, para que el público vea lo que se dijo.

### Tiempo para responder { #time-to-answer }

Puedes limitar el tiempo que tiene el jugador que pulsó para dar su respuesta: configura ‘Tiempo para responder’ para la diapositiva en QuizXpress Studio (consulta [Pregunta](../../studio/slide-and-game-formats/question.md#time-to-answer-on-fastest-finger-questions)). Sin esta opción, el jugador tiene todo el tiempo que le permita el presentador.

En cuanto un jugador pulsa, una barra en la parte superior de la pantalla se acorta de derecha a izquierda, pasando de verde a ámbar y luego a rojo. En QuizXpress Director, el botón ‘La respuesta es incorrecta’ muestra la misma barra, para que veas cuánto tiempo queda.

![Barra del tiempo para responder en la parte superior de la pantalla, tres equipos en espera](../../assets/images/time-to-answer-bar.webp){ loading=lazy }

Si todavía no has juzgado la respuesta cuando se acaba el tiempo, cuenta como respuesta incorrecta:

- El jugador pierde los ‘Puntos que se pierden si no hay respuesta’ de la pregunta, no los puntos de una respuesta incorrecta.
- Como con cualquier respuesta incorrecta, el jugador queda bloqueado (salvo que el modo de bloqueo de la diapositiva permita otro intento, consulta [Propiedades avanzadas de la diapositiva](../../studio/advanced-slide-properties.md)).
- Con ‘Permitir que el 'siguiente en la cola' responda a las preguntas de pulsación más rápida tras una respuesta incorrecta’ activado en Quiz Setup ([la pestaña Avanzado](../../setup/other-settings-the-advanced-tab-page.md)), le toca al siguiente jugador que pulsó, con una nueva barra. En el ejemplo anterior le tocaría a Team 2 y después a Team 3.

## Cartel

Una diapositiva Cartel es una pantalla estática: los jugadores no pueden interactuar con ella. La diseñas como una pregunta normal, con texto, colores, imágenes, sonidos y vídeos.

Algunos usos útiles de una diapositiva Cartel:

- anunciar una ronda;
- mostrar la pregunta como vista previa antes de una pregunta de votación;
- mostrar información de marketing en imágenes, sonidos o vídeos.

## Fin de ronda

Una diapositiva de tipo ‘Fin de ronda’ marca el final de una ronda. Los jugadores no la responden; podrías usarla para mostrar el texto ‘Fin de la ronda 3’, diseñada con vídeo, sonido e imágenes como cualquier otra diapositiva.

Una diapositiva de fin de ronda tiene una ‘Acción de fin de ronda’ (consulta [Fin de ronda](../../studio/slide-and-game-formats/end-of-round.md)):

- ‘Ninguna acción’: solo se muestra la diapositiva.
- ‘Eliminar a un perdedor’: elimina al jugador con menos puntos. Si varios jugadores están empatados en la última posición, eliges al que se elimina con las teclas de flecha o el mando a distancia. El jugador seleccionado se resalta con una luz roja parpadeante. Pulsa la barra espaciadora o Intro, o el botón inferior del mando, para eliminar al jugador seleccionado. Cómo decides entre jugadores empatados es cosa tuya, por ejemplo con una pregunta de estimación.
- ‘El presentador selecciona a los perdedores’: seleccionas uno a uno, con el teclado o el mando, cualquier número de jugadores para eliminar. El botón ‘play’ de la parte inferior de la pantalla continúa el quiz cuando terminas. El botón con la flecha giratoria deshace las eliminaciones, para que puedas empezar de nuevo.
- ‘Eliminar % de perdedores’: el sistema elimina el porcentaje configurado de jugadores con las puntuaciones más bajas y después muestra las puntuaciones de los jugadores que quedan.
- ‘Mostrar las puntuaciones’: muestra [la clasificación](the-leaderboard.md) de todo el quiz.
- ‘Mostrar las puntuaciones de la ronda’: muestra la clasificación de esta ronda.
- ‘Mostrar los ganadores de la ronda’: muestra el ganador de cada ronda hasta ese momento (consulta [Pantalla de ganadores de la ronda](round-winners-screen.md)).
- ‘Restablecer puntuaciones’: vuelve a poner todas las puntuaciones a 0.

![](../../assets/images/image417.webp){ loading=lazy }

Una ronda es el conjunto de diapositivas comprendidas entre:

- la primera diapositiva del quiz y la primera diapositiva de fin de ronda (ronda 1);
- dos diapositivas de fin de ronda;
- la diapositiva que sigue a la última diapositiva de fin de ronda y la última diapositiva del quiz.

El ejemplo siguiente muestra un quiz con tres rondas.

![](../../assets/images/image418.webp){ width="595" loading=lazy }

Una diapositiva de fin de ronda también termina una ronda ‘El último en pie’: todos los jugadores eliminados por preguntas El último en pie pueden volver a jugar.

!!! note
    En QuizXpress Director también puedes habilitar y deshabilitar jugadores, añadir jugadores nuevos durante un quiz y cambiar puntuaciones. Consulta [QuizXpress Director](../quizxpress-director/index.md).

## Pregunta de prueba

Una ‘Pregunta de prueba’ se comporta como una pregunta normal, salvo que no se suman ni se restan puntos. Úsala para enseñar a los jugadores cómo funciona el sistema, por ejemplo como primera pregunta del quiz.

## Demográfica { #demographic }

Una diapositiva ‘Demográfica’ divide a los jugadores en grupos que compiten entre sí, por ejemplo en un quiz de ‘batalla de sexos’ o ‘marketing contra finanzas’.

Establece el tipo de la diapositiva en ‘Demográfica’ en QuizXpress Studio e introduce el nombre del grupo (por ejemplo ‘Hombres’) en el campo ‘Grupo demográfico’. Usa un diseño con una pregunta y sin respuestas, y pide a los jugadores de ese grupo que pulsen su pulsador, por ejemplo ‘Pulsa tu pulsador si eres hombre’. Consulta [Grupos demográficos](../../studio/slide-and-game-formats/demographic-groups.md).

!!! note
    También puedes dividir a los jugadores en grupos antes de que empiece el quiz, en Quiz Setup. Consulta [Agrupación de mandos](../../setup/setting-up-teams-the-teams-tab-page.md#agrupacion-de-mandos).

## El último en pie

Una pregunta ‘El último en pie’ elimina de la ronda a todos los jugadores que la responden mal. Si queda un jugador, ese jugador gana la ronda y el quiz pasa a la siguiente diapositiva de fin de ronda, o al final del quiz. Si todos los jugadores que quedan responden mal, no se elimina a ninguno.

## Preguntas de respuesta del público

Una pregunta de respuesta del público recoge opiniones o estadísticas de tu público. Las respuestas se registran, pero no afectan a las puntuaciones. Después, pulsa C para mostrar un gráfico con la distribución de las respuestas.

![](../../assets/images/image419.webp){ width="604" loading=lazy }

## Pregunta de apuesta

En una pregunta de apuesta, los jugadores apuestan parte de su puntuación en la pregunta siguiente, como en Jeopardy. En QuizXpress Studio, una diapositiva de apuesta tiene este aspecto:

![](../../assets/images/image420.webp){ loading=lazy }

El texto de la pregunta es ‘Please place your bet for the next question…’ de forma predeterminada, pero puedes cambiarlo. Cada respuesta representa un porcentaje de la puntuación del jugador. Por ejemplo, un jugador que responde ‘C’ aquí apuesta el 66 % de su puntuación: una respuesta correcta a la pregunta siguiente le suma el 66 % a su puntuación y una incorrecta se lo resta. Con cinco respuestas, los porcentajes son 0 %, 25 %, 50 %, 75 % y 100 %. Puedes cambiar el porcentaje de una respuesta con su propiedad ‘Wager’.

Con ‘Tipo de apuesta’ establecido en ‘Puntos’, cada respuesta representa un número de puntos en lugar de un porcentaje.

En una ronda Trivia Board, una apuesta se juega junto con la pregunta que la sigue, cuando los jugadores eligen esa casilla. Consulta [Apuesta](../../studio/slide-and-game-formats/wager.md) y [Ronda Trivia Board](../../studio/slide-and-game-formats/trivia-board-round.md).

## Otros tipos de diapositiva

Estos tipos de diapositiva también se reproducen en la pantalla del quiz; se describen con sus ajustes en la parte de Studio del manual:

- [Majority Rules](../../studio/slide-and-game-formats/majority-rules.md)
- [Speed Round](../../studio/slide-and-game-formats/speed-round.md)
- [Pregunta de emparejamiento](../../studio/slide-and-game-formats/pairing-question.md)
- [Ronda Trivia Board](../../studio/slide-and-game-formats/trivia-board-round.md)
- [Ronda Trivia Ladder](../../studio/slide-and-game-formats/trivia-ladder-round.md)
- [Trivia Feud](../../studio/slide-and-game-formats/trivia-feud.md)
- [Ronda de Bingo](../../studio/slide-and-game-formats/bingo-round.md)
- [Minijuegos](../../studio/slide-and-game-formats/minigame.md)
