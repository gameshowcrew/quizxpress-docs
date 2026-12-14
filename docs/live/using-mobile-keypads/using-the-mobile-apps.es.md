# Uso de las aplicaciones móviles de QuizXpress

QuizXpress Mobile tiene dos aplicaciones, ambas disponibles para Android e iOS:

- **QuizXpress Smart Buzzer**, la aplicación para los jugadores. Antes de tu primer quiz, pide a tus jugadores que instalen la aplicación gratuita desde la tienda de aplicaciones de su teléfono: buscan *QuizXpress Smart Buzzer*, la instalan y ya pueden jugar.
- **QuizXpress Director**, la aplicación para el presentador. Con ella controlas el quiz (mostrar la siguiente pregunta, revelar la respuesta, mostrar puntuaciones intermedias o gráficos), gestionas los equipos (cambiar puntuaciones o nombres de equipo), inicias minijuegos, reproduces sonidos desde un panel de sonidos y mucho más.

![](../../assets/images/image366.webp){ width="226" loading=lazy }

## Aplicación QuizXpress Smart Buzzer

Al iniciar la aplicación, los jugadores introducen su nombre y eligen cómo unirse a la partida:

![](../../assets/images/image367.webp){ width="177" loading=lazy }

- ‘Join game with PIN’: para un quiz por internet. Los jugadores introducen el PIN que Quiz Show muestra en pantalla.
- ‘Join local Wifi game’: para un quiz en una red Wi-Fi local (consulta [Modo Wi-Fi independiente](setting-up-the-system.md#modo-wi-fi-independiente)). El botón se habilita en cuanto el teléfono encuentra el quiz en ejecución en la red Wi-Fi a la que está conectado.
- ‘Join by QR scan’: los jugadores escanean el código QR que Quiz Show muestra en pantalla.

Cuando los jugadores se han unido, la aplicación muestra la imagen de bienvenida de tu personalización (consulta [Personalización de marca de la aplicación móvil](../../setup/setting-up-mobile-keypad-support.md#personalizacion-de-marca-de-la-aplicacion-movil)).

Si definiste una carpeta de sintonías en Quiz Setup, los jugadores ven una lista de todos los fragmentos de sonido que contiene y cada jugador elige una sintonía. Quiz Show la reproduce:

- con los puntos de bonificación: la sintonía del jugador que dio primero la respuesta correcta, cuando se muestra la pantalla de puntos de bonificación;
- en una pregunta de fastest finger: la sintonía del jugador que pulsó primero, mientras su nombre aparece en pantalla;
- con las puntuaciones intermedias: la sintonía del jugador que va primero, cuando se muestra la clasificación.

!!! note
    Como presentador, puedes dejar que un jugador elija una sintonía en cualquier momento con ‘Seleccionar sintonía’ en la pestaña Mobile de QuizXpress Director.

### Tipos de pregunta

El Smart Buzzer admite una variedad de tipos de pregunta:

| ![](../../assets/images/image368.webp){ width="96" loading=lazy } | ![](../../assets/images/image369.webp){ width="96" loading=lazy } | ![](../../assets/images/image370.webp){ width="96" loading=lazy } | ![](../../assets/images/image371.webp){ width="96" loading=lazy } | ![](../../assets/images/image372.webp){ width="95" loading=lazy } |
|---|---|---|---|---|
| Fastest finger | Opción múltiple: normal, de ordenación, de varias respuestas, eliminatoria | Primera letra | Texto libre | Numérica |
| ![](../../assets/images/image373.webp){ width="98" loading=lazy } | ![](../../assets/images/image374.webp){ width="99" loading=lazy } | ![](../../assets/images/image375.webp){ width="100" loading=lazy } | ![](../../assets/images/image376.webp){ width="100" loading=lazy } | ![](../../assets/images/image377.webp){ width="98" loading=lazy } |
| Opción múltiple con imagen | Opción múltiple con efecto de imagen | Fastest finger con imagen | Opción múltiple con respuestas en imagen: normal, de ordenación, de varias respuestas | Numérica o de primera letra con imagen |

La pantalla de ‘Primera letra’ muestra las partes de una pantalla de pregunta:

- Arriba a la izquierda, el número del mando del jugador.
- Arriba a la derecha, el nombre del jugador.
- La barra superior, con el número de la pregunta (por ejemplo, la primera pregunta de 21), un trofeo con el número de puntos que se pueden ganar (aproximado; cuando los puntos disminuyen con el tiempo, este número baja) y un reloj que cuenta atrás los segundos restantes. Durante los últimos 5 segundos el reloj parpadea.
- Debajo, la cuadrícula de letras para responder a la pregunta.

La aplicación también juega al Bingo: Bingo normal y Trivia Bingo con la versión 1.6 de la aplicación o posterior, patrones de Bingo personalizados con la versión 1.8 o posterior. Consulta [Ronda de Bingo](../../studio/slide-and-game-formats/bingo-round.md).

### Información y puntuaciones

Después de cada pregunta, el Smart Buzzer muestra si el jugador acertó o falló, y si ganó puntos de bonificación:

| ![](../../assets/images/image378.webp){ width="109" loading=lazy } | ![](../../assets/images/image381.webp){ width="109" loading=lazy } | ![](../../assets/images/image382.webp){ width="109" loading=lazy } |
|---|---|---|
| Respuesta correcta | Animación de puntos de bonificación | Puntos de bonificación ganados |

En una pregunta de fastest finger con un número limitado de intentos, el teléfono de un jugador que ha gastado todos sus intentos se vuelve gris después de la última respuesta incorrecta. Cuando ya nadie puede pulsar, la pregunta también termina en los teléfonos.

Las puntuaciones también se muestran en el teléfono. Las puntuaciones finales llegan en dos o tres pasos: primero un anuncio, después el puesto del jugador entre los 3 primeros (si está entre ellos) y, por último, su propia puntuación y posición.

| ![](../../assets/images/image383.webp){ width="136" loading=lazy } | ![](../../assets/images/image384.webp){ width="137" loading=lazy } | ![](../../assets/images/image385.webp){ width="137" loading=lazy } | ![](../../assets/images/image386.webp){ width="137" loading=lazy } |
|---|---|---|---|
| Puntuaciones intermedias | Anuncio de las puntuaciones finales | Puesto entre los 3 primeros | Puntuación, posición y los 3 primeros |

### Aplicación o mando web

Los jugadores necesitan la aplicación para jugar por Wi-Fi local, y solo la aplicación les permite elegir una sintonía. Para un quiz por internet, el mando web de buzzerpad funciona igual de bien sin instalar nada (consulta [Uso del mando móvil basado en web](using-the-web-based-mobile-keypad.md)). Pide a los jugadores que usan la aplicación que instalen la última versión desde la tienda de aplicaciones.

## Promociones

Tanto la aplicación Smart Buzzer como el mando web pueden mostrar imágenes ‘promocionales’ durante el quiz o durante un descanso. Las envías desde la pestaña Media Player de QuizXpress Director (consulta [La pestaña Media Player](../quizxpress-director/the-media-player-tab.md)). Primero añade tu imagen a la lista de medios; después selecciónala y haz clic en ‘Mostrar en el móvil’ en la barra de herramientas.

![](../../assets/images/image387.webp){ width="526" loading=lazy }

## Thumbs Up/Thumbs Down

En este modo de juego, los jugadores ganan puntos extra juzgando la respuesta hablada de otro jugador a una pregunta abierta. Está pensado para situaciones en las que puedes hablar directamente con los jugadores (por tanto, no para un quiz transmitido). Funciona así:

1. Se presenta una pregunta de fastest finger a los jugadores. Aparece un pulsador en todos los teléfonos.
2. Un jugador cree saber la respuesta y pulsa; todos los demás quedan bloqueados.
3. En la pantalla de Director o en la aplicación Director aparece una ventana de juicio con los botones ‘Wrong’, ‘Poll’ y ‘Right’.

    ![](../../assets/images/image388.webp){ width="145" loading=lazy }

4. Escuchas la respuesta del jugador. Puedes juzgarla enseguida o tocar ‘Poll’ para que los demás jugadores voten si *ellos* creen que la respuesta es correcta.
5. En los teléfonos de los demás jugadores aparece durante 10 segundos una votación thumbs up/thumbs down (en el mando web, con los botones ‘Sí’ y ‘No’). Los jugadores votan o se abstienen, y en ese caso no pueden perder puntos.
6. Juzgas la respuesta con ‘Right’ o ‘Wrong’. El jugador que pulsó gana o pierde puntos (según los ajustes de la pregunta). Los demás jugadores ganan o pierden el 50 % de los puntos de la pregunta, según si juzgaron bien la respuesta.

Así todos los jugadores siguen implicados en una ronda de fastest finger: no solo el jugador más rápido, sino todos pueden ganar puntos.

## Aplicación de control remoto: Mobile Director

Para controlar el quiz desde tu tableta o teléfono, usa la aplicación QuizXpress Director para iOS y Android.

### Registrar tu ordenador

Registras una vez cada ordenador que quieras controlar:

1. En la aplicación, toca el botón amarillo ‘más’ de la parte inferior derecha. Se abre un escáner de códigos QR.
2. Escanea el código QR del ordenador. Lo encuentras en Quiz Setup, en la pestaña Mobile, en ‘Control remoto móvil del presentador’ (consulta [Sección de mando a distancia móvil del anfitrión](../../setup/setting-up-mobile-keypad-support.md#seccion-de-mando-a-distancia-movil-del-anfitrion)), y mientras se juega el quiz en QuizXpress Director, con ‘Emparejar con el mando del presentador’ en la pestaña Mobile.
3. El ordenador aparece en la lista de la aplicación con su ‘Nombre de la ubicación:’ de Quiz Setup (por defecto, el nombre del ordenador).

‘Código nuevo’ en Quiz Setup sustituye el código QR. Todas las aplicaciones que registraron el código antiguo tienen que escanear entonces el nuevo.

Después de iniciar un quiz, toca el ordenador en la lista: la aplicación se conecta a la sesión del quiz.

!!! note
    El servidor seleccionado en la aplicación debe ser el mismo que el seleccionado en Quiz Setup. Toca el botón de menú ![](../../assets/images/image390.webp){ .inline-icon width="23" } de la parte superior izquierda de la aplicación, toca ‘Settings’ y comprueba ‘Mobile server to connect to’. Para saber cómo elegir el servidor (o el Wi-Fi local) en Quiz Setup, consulta [Elegir el servidor](setting-up-the-system.md#elegir-el-servidor).

| Mobile server to connect to | Servidor en Quiz Setup |
|---|---|
| Central US | https://www.buzzerpad.com |
| Western Europe | https://www.buzzerpad.eu |
| Central Australia | https://www.buzzerpad.au |
| Local Wi-Fi | En Wi-Fi local (sin servidor) |

### Las pestañas de la aplicación

Una vez conectada al quiz en ejecución, la aplicación Director tiene 5 pestañas:

| ![](../../assets/images/image391.webp){ width="103" loading=lazy } | ![](../../assets/images/image392.webp){ width="114" loading=lazy } | ![](../../assets/images/image393.webp){ width="113" loading=lazy } | ![](../../assets/images/image394.webp){ width="116" loading=lazy } | ![](../../assets/images/image395.webp){ width="115" loading=lazy } |
|---|---|---|---|---|
| Control remoto | Iniciar, detener y controlar minijuegos | Navegar por las preguntas del quiz | Jugadores y puntuaciones | Sound Pad para reproducir efectos de sonido |

### Control remoto

La pestaña de control remoto controla el quiz. Tiene estos botones:

- **Leaderboard**: muestra la clasificación actual. Primero se muestran los 22 primeros; Up y Down recorren las puntuaciones. Los botones E, R y T muestran las pantallas de puntuación ampliadas (consulta [Pantallas de control de puntuaciones](../starting-a-quiz/the-leaderboard.md#score-control-screens)).
- **Response Grid**: muestra una cuadrícula que indica, para cada jugador, si acertó o falló la pregunta de opción múltiple actual, o si no respondió.
- **Chart**: muestra un gráfico con el número de votos de cada respuesta.
- **Round Scores**: muestra las puntuaciones de la ronda actual.
- **Round Winners**: muestra el ganador de cada ronda.
- **Pause/Resume**: pausa o reanuda la cuenta atrás.
- **Stop**: termina la pregunta actual mientras el reloj está en pausa.
- **Up/Down**: desplaza la clasificación cuando hay más de 22 jugadores.
- **Next**: pasa a la siguiente diapositiva, al siguiente paso de un minijuego o a la siguiente acción de fin de pregunta (consulta [Acciones de fin de pregunta](../../setup/end-of-question-actions.md)).
- **Right/Wrong**: juzga la respuesta hablada a una pregunta de fastest finger.
- **Volume**: cambia el volumen de reproducción de Quiz Show.

!!! note
    Los botones E, R y T y el control de volumen están disponibles en la aplicación para Android.

Cuando conectas la aplicación a Quiz Center, puedes filtrar la lista de quizzes.

### Minijuegos

La pestaña de minijuegos inicia minijuegos sobre la marcha. Selecciona un minijuego y pulsa el botón. Avanza por el minijuego con el botón de flecha.

### Preguntas

La pestaña de preguntas muestra todas las preguntas con sus respuestas correctas, sus notas y una miniatura de la diapositiva. Las diapositivas visitadas son amarillas; la pregunta actual es verde. En una diapositiva de Trivia Feud, la aplicación también muestra las respuestas de la encuesta.

La barra de herramientas inferior tiene estos botones:

- **Pause**: pausa y reanuda la cuenta atrás.
- **Stop**: termina una pregunta mientras el temporizador está en pausa.
- **Chart**: muestra un gráfico de respuestas de la pregunta actual.
- **Leaderboard**: muestra las puntuaciones intermedias actuales.
- **Current/List**: alterna entre los detalles de la pregunta actual y la lista de todas las preguntas.
- **Next** (flecha): pasa a la siguiente diapositiva.

Después de cada pregunta en la que todos responden, la aplicación muestra el número de jugadores que respondieron correctamente (verde), incorrectamente (rojo) y que no respondieron (azul).

![](../../assets/images/image396.webp){ width="189" loading=lazy }

### Jugadores

La pestaña de jugadores muestra todos los jugadores y sus puntuaciones. Los botones de la parte superior:

- Actualizar la página.
- Editar un jugador: nombre, puntuación, número de mando (para un mando físico).
- Añadir un jugador: nombre, puntuación, número de mando (para un mando físico).
- Desactivar un jugador.
- Eliminar un jugador.

### Sound Pad

La pestaña Sound Pad reproduce hasta 12 efectos de sonido distintos en Quiz Show. Los efectos de sonido vienen de una carpeta que defines en Quiz Setup (consulta [Configuración de los sonidos: la pestaña Sounds](../../setup/configuring-sounds-the-sounds-tab-page.md)).
