# Uso de dispositivos físicos

Una instalación completa de QuizXpress con hardware podría tener este aspecto:

![](../assets/images/image349.webp){ width="514" loading=lazy }

En esta instalación se usan todos los elementos de hardware compatibles con QuizXpress: mandos/pulsadores, pulseras Galaxy y marcadores. Como ves, se usa un receptor distinto para cada tipo de dispositivo.

El sistema de pulsadores que usas y los números de los mandos que participan se configuran en la [pestaña Buzzers](../setup/configuring-your-hardware-the-buzzers-tab-page.md) de Quiz Setup. Para comprobar que cada mando o pulsador funciona, y para comprobar las pilas de los pulsadores de cúpula de QuizXpress, usa [Buzzer Test](../setup/testing-your-buzzer-setup.md).

## Uso de los mandos, pulsadores y postes pulsadores de QuizXpress

Los dos tipos de mando de QuizXpress, el normal y el Plus, tienen seis botones y un botón de fastest finger. Cuando se presenta una pregunta, al pulsar uno de los botones se enciende la luz roja indicadora de transmisión, arriba a la derecha del mando: el mando está enviando su elección al receptor inalámbrico conectado al ordenador que ejecuta QuizXpress Live. Mientras la luz roja sigue encendiéndose, el mando está intentando enviar la elección al receptor. Cuando parpadea la luz verde de arriba a la izquierda, la señal se ha procesado correctamente. Si la transmisión no tuvo éxito, el LED rojo parpadea varias veces.

### QuizXpress Device Programmer

Los mandos de QuizXpress se emparejan con un único receptor, y cada receptor tiene un número de serie único (si quieres pedir un receptor de repuesto, asegúrate de indicar el número de serie). QuizXpress Device Programmer empareja un mando con el receptor conectado y le asigna un número. Lo encuentras en el menú Inicio de Windows como ‘QuizXpress Device Programmer’, y en QuizXpress Studio en ‘Externos’, en el grupo ‘Herramientas’ de la pestaña ‘Home’.

| ![](../assets/images/image350.webp){ width="287" loading=lazy } | ![](../assets/images/image351.webp){ width="288" loading=lazy } |
|---|---|

Para empezar, conecta el receptor al ordenador y elige el tipo de receptor en la lista desplegable de receptores (por ejemplo ‘Receptor básico’, ‘Receptor Plus’, ‘Receptor de pulsadores’ o ‘Receptor Torch’). Introduce el rango de números que vas a programar y pulsa ‘Conectar’. Aparece una marca de verificación verde cuando la conexión con el receptor se ha realizado correctamente.

El nombre del botón que programa un dispositivo depende del tipo de receptor: ‘Asignar teclado’, ‘Configurar el pulsador’ o ‘Set Torch’.

### Mandos y mando a distancia

Puedes programar el número (id) de un solo mando, o de forma semiautomática el de un conjunto completo de mandos (aún tienes que pulsar los botones de la ‘mano’ y ‘B’ en cada mando). Para programar un solo mando, introduce el número en el campo ‘Teclado que asignar:’, haz clic en ‘Asignar teclado’ y, en un plazo de 4 segundos, pulsa a la vez los botones de la ‘mano’ y ‘B’ del mando (mira la imagen de la derecha).

Al asignar el número de un mando, este también se empareja con el receptor conectado.

Para emparejar el mando a distancia de QuizXpress, haz clic en ‘Configurar el mando’ y pulsa a la vez los botones Power y Up del mando a distancia.

### Pulsadores

Para programar los pulsadores de QuizXpress, haz clic en ‘Configurar el pulsador’. Se enciende la luz amarilla del receptor. Ahora pulsa a la vez el botón B y el botón grande, y mantén pulsado el botón grande hasta que parpadee. Cuando parpadee, espera a que se apague la luz amarilla y después pulsa el pulsador. El número del pulsador aparece ahora en el programador.

Para programar los pulsadores Galaxy RGB de QuizXpress, sigue los mismos pasos, pero pulsa C y el botón grande en lugar de B y el botón grande, hasta que el pulsador parpadee.

Los pulsadores emiten su propio sonido. Para oír solo los sonidos del ordenador, consulta ‘Desactivar el sonido en los pulsadores (hardware)’ en la [pestaña Sonido](../setup/configuring-sounds-the-sounds-tab-page.md) de Quiz Setup. Las luces de los pulsadores Galaxy RGB y de las Torches se controlan desde la [pestaña Galaxy](quizxpress-director/the-galaxy-tab.md) de QuizXpress Director.

### Torches

Para programar las QuizXpress Torches, elige ‘Receptor Torch’, introduce el número en el campo ‘Torch to set:’ y haz clic en ‘Set Torch’.

### Postes pulsadores Sparkle y mesa de quiz Luminous

Los postes pulsadores Sparkle y la mesa de quiz Luminous usan el mismo receptor que los pulsadores de QuizXpress.

Para programar un poste pulsador Sparkle:

1. Apaga el pulsador.
2. Haz clic en ‘Configurar el pulsador’ en Device Programmer.
3. Pulsa el botón del pulsador del Sparkle y vuelve a encender el Sparkle.
4. Parpadea, para indicar que está programado con el número que muestra el programador.

![](../assets/images/image352.webp){ width="106" loading=lazy }

Para programar una mesa de quiz Luminous:

1. Apaga el Luminous.
2. Haz clic en ‘Configurar el pulsador’ en Device Programmer.
3. Pulsa el pequeño botón negro situado junto al botón de encendido/apagado del Luminous y vuelve a encender el Luminous.
4. Parpadea, para indicar que está programado con el número que muestra el programador.

## Uso de los mandos de Fleetwood Reply Systems

| ![](../assets/images/image353.webp){ width="193" loading=lazy } | Los mandos Fleetwood Reply Mini tienen cinco botones. Cuando se muestra una pregunta, al pulsar uno de los botones se enciende la luz indicadora de transmisión en la parte superior del mando: el mando está enviando su elección al receptor inalámbrico conectado al ordenador que ejecuta QuizXpress Live. Si la luz se pone roja, la respuesta no se ha recibido y el participante debe intentarlo de nuevo. Si la luz se pone verde, la señal se ha procesado correctamente. |
|---|---|

## Uso de los pulsadores Sony

Los pulsadores Sony Buzz!™ existen en dos versiones: con cable e inalámbricos. Tienen cuatro botones de colores, para las respuestas de opción múltiple A (azul), B (naranja), C (verde) y D (amarillo), y un botón rojo grande que puede iluminarse.

En QuizXpress Live, las respuestas de opción múltiple tienen los mismos colores que los cuatro botones del pulsador.

| ![](../assets/images/image354.webp){ width="65" loading=lazy } | Cuando se muestra una pregunta en QuizXpress Live, se iluminan los botones rojos de todos los pulsadores (excepto los de los jugadores ya eliminados de la partida): los pulsadores esperan una entrada. |
|---|---|

En una pregunta de opción múltiple, ya sea de [votación](starting-a-quiz/the-quiz-screen-voting-everybody-answers.md) o de [fastest finger](starting-a-quiz/the-quiz-screen-voting-everybody-answers.md#fastest-finger), el jugador pulsa uno de los botones de colores para responder. En una pregunta abierta (que siempre es fastest finger), hay que pulsar el botón rojo para responder.

En una pregunta de fastest finger, empieza a parpadear la luz roja del jugador que pulsó primero. En una pregunta abierta, el jugador dice su respuesta al presentador, que la juzga. En una pregunta de opción múltiple, el jugador ya ha respondido con uno de los botones de colores, y QuizXpress Live juzga la respuesta y suma o resta puntos.

Si la respuesta era incorrecta, la cuenta atrás continúa. El jugador que respondió incorrectamente ya no puede responder a la pregunta actual, así que su pulsador no se ilumina hasta que se muestra la siguiente pregunta.
