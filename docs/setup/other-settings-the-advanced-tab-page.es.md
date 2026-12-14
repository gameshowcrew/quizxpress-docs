# Otros ajustes – la pestaña Advanced

La pestaña Advanced contiene varios ajustes avanzados:

![La pestaña Avanzado de Quiz Setup](../assets/images/setup-advanced-tab.webp){ width="598" loading=lazy }

## Diapositivas a pantalla completa

Esta opción muestra cada diapositiva en modo de pantalla completa. De forma predeterminada, las diapositivas ‘flotan’ en la pantalla, con márgenes en todos los lados.

Al hacer clic en la opción de pantalla completa, las diapositivas se muestran a pantalla completa. El fondo se extiende para ocupar todo el escritorio, y el tamaño de los elementos de la diapositiva (pregunta, respuestas) también aumenta ligeramente.

!!! note

    Al hacer clic en la opción Diapositivas a pantalla completa, aparece una segunda opción, ‘Modo heredado’. Esta admite el antiguo ajuste de pantalla completa, que funcionaba de forma ligeramente distinta. Anteriormente, la opción de diapositivas a pantalla completa hacía que la barra del reloj se superpusiera al texto de la pregunta. Para solucionarlo, había que desplazar hacia abajo los elementos de las diapositivas (el texto de la pregunta y las respuestas) para adaptarse a la visualización a pantalla completa. Si tiene quizzes con un diseño pensado para la antigua opción de pantalla completa, marque la casilla ‘Modo heredado’.

## Mostrar la pantalla de cuenta atrás 3 - 2 - 1 '¡Quiz!'

Indica si se muestra una animación de cuenta atrás antes de que comience el quiz.

## Mostrar comentarios individuales durante la votación (&lt;20 jugadores)

Cuando esta opción está marcada, se mostrará cada voto individual en las preguntas en las que la votación está establecida en ‘True’. Si no está marcada, solo se mostrará un contador con el número total de votos recibidos. Consulta [La pantalla del quiz: voting (todos responden)](../live/starting-a-quiz/the-quiz-screen-voting-everybody-answers.md) para ver un ejemplo. Esto solo se aplica cuando hay menos de 20 jugadores.

## Mostrar la respuesta correcta en las diapositivas del quiz

Si está marcada (valor predeterminado), la respuesta correcta (indicada con una marca de verificación verde) se muestra cuando se evalúa una pregunta de opción múltiple. Si no está marcada, la respuesta correcta no se muestra, de modo que usted mismo puede decir al público cuál es la respuesta correcta. Como alternativa, puede utilizar una forma para anular este comportamiento predeterminado e indicar usted mismo la respuesta correcta; por ejemplo, mostrando una gran flecha roja que apunte a la respuesta correcta.

## Aleatorizar preguntas

Cuando está marcada, las preguntas de un quiz se muestran en orden aleatorio. Cuando hay rondas, se mezclan las preguntas dentro de cada ronda. Indicando un porcentaje, puede indicar a QuizXpress que muestre solo una parte de las preguntas (en orden aleatorio). La forma en que se mezclan las diapositivas se controla con la opción ‘Shuffle mode’, que puede establecer por diapositiva.

## Mostrar el menú del presentador después de 5 segundos

Al ejecutar un concurso en QuizXpress Live, hay varios comandos disponibles en diferentes momentos; por ejemplo, mostrar gráficos, avanzar a la siguiente diapositiva, mostrar resúmenes de puntuaciones o juzgar preguntas. Todos estos comandos tienen teclas de acceso rápido en el teclado (o pueden manejarse con un mando a distancia del presentador del quiz).

Para guiar a los usuarios principiantes, durante un quiz puede mostrarse el menú del presentador, que muestra todos los comandos disponibles a medida que son aplicables. Como el público también lo vería, está pensado para practicar: cuando pruebas un quiz desde Studio, el menú se muestra, pero cuando inicias un espectáculo real con esta opción activada, el comprobador de inicio te avisa y desactiva el menú. En modo headless el menú nunca se muestra.

## Abrir QuizXpress Director al iniciar

Cuando esta opción está marcada, Director se abre inmediatamente al iniciarse QX Live. Si no está marcada, aún puede abrir Director en cualquier momento con la tecla ‘D’ *(nota: esta opción solo está disponible en la edición Ultimate)*.

## Avanzar automáticamente a la siguiente pregunta

Con esta opción, puede hacer que Live avance a la siguiente pregunta sin intervención. Así, si tiene una serie de preguntas de opción múltiple para ejecutar ante su público sin estar presente, esta es la opción que debe utilizar. Con ‘Retardo (s)’ estableces el tiempo entre preguntas.

## Deshabilitar automáticamente a los jugadores que no responden

Cuando está habilitada, el sistema deshabilita automáticamente a los jugadores que no han respondido a varias preguntas seguidas (lo que significa que probablemente han abandonado el quiz). Indica el número de preguntas detrás de ‘Después’.

## Registrar automáticamente todos los teclados configurados y omitir la pantalla de registro

Normalmente, el público debe registrarse al principio de una sesión. De este modo, el sistema sabe qué mandos participan y puede finalizar una pregunta una vez recibidas todas las respuestas. Si este proceso de registro resulta incómodo, puede activar este indicador y el sistema omitirá la pantalla de registro y registrará todos los mandos configurados. Por ejemplo, si ha establecido la configuración del dispositivo en ‘1-100’, se registrarán todos los mandos del 1 al 100.

## Permitir que el 'siguiente en la cola' responda a las preguntas de pulsación más rápida tras una respuesta incorrecta

Cuando está habilitada, el sistema permite de forma secuencial que todos los jugadores que respondieron a una pregunta abierta (en los 2 segundos siguientes a la primera respuesta) den una respuesta, hasta que se dé una respuesta correcta. Si no está habilitada, solo el primer jugador puede responder, tras lo cual el sistema vuelve a ceder la palabra a todos los jugadores (excepto a los que ya dieron una respuesta incorrecta).

## Reiniciar automáticamente el quiz

Esta opción permite que el quiz se reinicie automáticamente unos segundos (‘Retardo (s)’) después de llegar a la pantalla de puntuación final, lo que le permite crear un quiz autónomo que no necesita la presencia de un presentador del quiz.

## Resaltar la respuesta correcta en el gráfico de respuestas

Si no desea que la respuesta correcta aparezca resaltada en el gráfico de respuestas, desactive este ajuste. Esto puede ser útil, por ejemplo, cuando primero desea comprobar con el público cuántas respuestas hubo para cada opción, sin resaltar la correcta.

## Ejecutar siempre la cuenta atrás durante todo el tiempo

Si desea que el reloj corra durante todo el tiempo especificado, independientemente de si todos ya han respondido, marque esta opción (cuando la opción está desactivada, el reloj se detiene en cuanto todos han respondido). Si prefiere un tiempo de cuenta atrás constante, marque esta opción.

## Permitir que los jugadores revisen su respuesta

Al marcar esta opción, los jugadores pueden revisar su respuesta mientras el reloj de cuenta atrás está en marcha. Una diapositiva puede anular este ajuste en Studio, así que puedes permitir o prohibir revisar la respuesta solo en una pregunta.

## No mostrar los puntos en pantalla durante la pregunta

De forma predeterminada, el sistema muestra los puntos ganados o perdidos en las preguntas de fastest finger. Para crear más suspense, puede activar este indicador de modo que los puntos de un jugador no se conozcan hasta que se muestre la clasificación.

## Usar el botón ? del mando para alternar con Microsoft PowerPoint

Para los usuarios que deseen combinar QuizXpress con presentaciones de PowerPoint, esta función le permite alternar entre la pantalla de PowerPoint y QuizXpress mediante el botón ‘?’ del mando a distancia del presentador.

## Quitar el panel superior al responder para evitar solapamientos

En determinadas situaciones (pregunta abierta, votación con respuesta individual), la diapositiva se desplaza hacia arriba cuando un jugador pulsa, lo que hace que se superponga con el panel superior. Este ajuste hace que el panel superior desaparezca temporalmente para evitar la superposición.

!!! note

    La opción para mostrar uno a uno los tres primeros en la pantalla de puntuación final se ha trasladado a la [pestaña Marcadores](scoreboards-tab.md).
