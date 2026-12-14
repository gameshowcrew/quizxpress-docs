# Configuración del hardware – la pestaña Buzzers

QuizXpress está diseñado para funcionar con distintos tipos de dispositivos de entrada. A continuación se describen los dispositivos que se pueden configurar en la pestaña ‘Buzzers’ de Quiz Setup.

También es posible utilizar dispositivos móviles con QuizXpress. Los dispositivos móviles pueden usarse como extensión de su sistema de pulsadores o de mandos existente. Puede obtener más información sobre la compatibilidad con mandos móviles en [Configuración de la compatibilidad con mandos móviles](setting-up-mobile-keypad-support.md).

Al iniciar Quiz Setup por primera vez después de instalar QuizXpress, el sistema de pulsadores seleccionado es ‘Ninguno’. Antes de ejecutar un quiz en QuizXpress Live, es necesario elegir un sistema de pulsadores en Quiz Setup. Quiz Setup te lo recuerda la primera vez que lo inicias, como se muestra a continuación.

![La pestaña Buzzers sin ningún sistema de pulsadores seleccionado](../assets/images/setup-buzzers-none-tab.webp){ width="460" loading=lazy }

El menú del presentador (el resumen de los comandos disponibles) se puede mostrar durante un quiz mientras aprendes a manejar QuizXpress. Esto se configura con ‘Mostrar el menú del presentador después de 5 segundos’ en la [pestaña Avanzado](other-settings-the-advanced-tab-page.md#mostrar-el-menu-del-presentador-despues-de-5-segundos).

!!! note

    Después de seleccionar la configuración de hardware, puedes hacer clic en el botón ‘Probar’ para probar la conectividad de los dispositivos conectados. Si la conexión se establece correctamente, se muestra una marca de verificación verde junto a cada dispositivo conectado con éxito.

## Sistemas de pulsadores de opción múltiple

QuizXpress admite varios sistemas de pulsadores de opción múltiple, que se enumeran en esta sección. Tenga en cuenta que la disponibilidad de botones de opción múltiple habilita dos funciones en QuizXpress:

- La posibilidad de que las personas respondan a una pregunta de opción múltiple (votación o respuesta del público).

- La posibilidad de que QuizXpress juzgue automáticamente las respuestas de opción múltiple en una pregunta de ‘fastest finger’ (el primero en pulsar responde). Tenga en cuenta que es opcional: también puede dejar que el presentador del quiz juzgue las respuestas dadas. Esto se puede establecer en QuizXpress Studio mediante el indicador ‘auto judge’ de una diapositiva del quiz.

### Mandos básicos de QuizXpress

Los mandos de este sistema tienen seis botones de opción múltiple y un botón de fastest finger. La estación base se conecta al PC mediante un cable USB, tiene un alcance de 100 metros/350 pies y puede leer hasta 100 mandos por segundo. QuizXpress puede utilizarse con hasta 400 mandos a la vez.

El sistema de mandos de QuizXpress incluye un mando a distancia del presentador del quiz que este puede utilizar para manejar el quiz.

Cada mando de QuizXpress tiene un identificador único preprogramado. Al utilizar mandos de QuizXpress, introduzca los identificadores de los dispositivos utilizados en el quiz en el campo ‘Keypads:’ de Quiz Setup. Por ejemplo, si utiliza los mandos del 1 al 10, introduzca el intervalo ‘1-10’. Si utiliza los mandos 1, 2, 3, 4 y 6, introduzca el texto ‘1,2,3,4,6’.

Consulte [Mandos y pulsadores QuizXpress](../hardware-installation/quizxpress-keypads-and-buzzers.md) para obtener más información sobre la instalación del sistema de mandos de QuizXpress.

!!! note

    Al jugar el quiz, no es necesario utilizar todos los mandos indicados en Quiz Setup. Antes de iniciar el quiz, se muestra una pantalla de registro de mandos. Los jugadores participantes se dan a conocer pulsando una tecla de su mando durante esta pantalla de registro.

### Mandos QuizXpress Plus

![](../assets/images/image309.webp){ width="173" loading=lazy }

El sistema de mandos QuizXpress Plus es similar a los mandos básicos de QuizXpress, pero tiene un mayor alcance, es cuatro veces más rápido y puede gestionar hasta 2000 mandos con un solo receptor. Con el sistema Plus se obtiene un alcance de unos 350 metros, gracias a las 4 antenas del receptor, y una velocidad de sondeo de 400 mandos por segundo (el sistema básico realiza 100 mandos por segundo).

### Pulsadores QuizXpress

![](../assets/images/image310.webp){ width="154" loading=lazy }

Con los pulsadores QuizXpress se obtiene una combinación de un botón grande tipo slammer y 4 botones de opción múltiple. El botón tiene una luz que parpadea cuando el pulsador es el primero en ser accionado. Los pulsadores son inalámbricos y tienen un alcance de 60 metros. Funcionan con 2 pilas Duracell D.

Los pulsadores también emiten un sonido propio. Si solo quieres oír los sonidos del ordenador, marca ‘Desactivar el sonido en los pulsadores (hardware)’ en la [pestaña Sonido](configuring-sounds-the-sounds-tab-page.md).

### Pulsadores QuizXpress Galaxy RGB

Los pulsadores QuizXpress Galaxy RGB son pulsadores inalámbricos, interactivos y recargables, con un botón de fastest finger y 4 botones de opción múltiple en 64 colores.

Ofrecen respuesta visual sobre diversos acontecimientos del quiz, como:

- Indicar quién acertó (verde) o falló (rojo) al final de una pregunta.

- Mostrar las elecciones de los jugadores iluminando el color de la respuesta seleccionada.

- El más rápido en pulsar parpadea y bloquea a los demás (los colores son personalizables).

- Seleccionar al azar uno o varios pulsadores (la luz se desplaza entre el público; por ejemplo, para elegir a un ganador o participante).

- Asignar un color a cada pulsador durante los descansos o hacer que parpadeen.

Puede configurar varias opciones de los pulsadores Galaxy en la pestaña Galaxy de QuizXpress Director (véase [La pestaña Galaxy](../live/quizxpress-director/the-galaxy-tab.md)).

### Linternas QuizXpress

¡Ilumine a su público con el pulsador QuizXpress Torch! El pulsador de linterna recargable tiene un botón de fastest finger, 4 botones de opción múltiple y luces LED internas compatibles con 128 colores posibles. Puede utilizar hasta 3000 linternas.

Los pulsadores Torch pueden:

- ofrecer respuesta visual: quién acertó, quién falló, quién no respondió

- mostrar las elecciones realizadas por el público.

- mostrar quién pulsó primero en una pregunta de fastest finger

- cambiar de color una vez realizada una elección

- utilizarse para mostrar luces aleatorias (fijas o al ritmo de la música): ¡ideal durante los descansos!

- utilizarse para elegir a alguien del público o seleccionar a un afortunado ganador (o ganadores)

Básicamente, las linternas son un dispositivo Galaxy (véase [Dispositivos inalámbricos QuizXpress Galaxy RGB](#dispositivos-inalambricos-quizxpress-galaxy-rgb)) y un pulsador en uno. Puede configurar varias opciones de las linternas en la pestaña Galaxy de QuizXpress Director (véase [La pestaña Galaxy](../live/quizxpress-director/the-galaxy-tab.md)).

### Pulsadores de Fleetwood Reply Systems

![](../assets/images/image311.webp){ width="169" loading=lazy }

Fleetwood Reply Systems ofrece una variedad de herramientas portátiles e interactivas de respuesta del público y de votación electrónica que se utilizan habitualmente en reuniones, formación, toma de decisiones y aplicaciones de investigación.

QuizXpress funciona con los mandos inalámbricos Reply® Mini Model CRS5000 y Reply Worldwide, junto con una estación base CRS940/CRS941. La estación base se conecta al PC mediante un cable USB. QuizXpress puede utilizarse con hasta 250 mandos a la vez.

Cada pulsador de Reply Systems tiene un identificador único preprogramado (a diferencia de los pulsadores Sony). Al utilizar pulsadores de Reply Systems, añada los identificadores de los pulsadores utilizados en el quiz al campo ‘Keypads:’. Por ejemplo, si utiliza los mandos del 1 al 10, introduzca el intervalo ‘1-10’. Si utiliza los mandos 1, 2, 4 y 6, introduzca el texto ‘1,2,4,6’. Establezca también el canal de la estación base seleccionando el canal correcto en la lista desplegable ‘Channel’.

Si hay una red wifi activa en la sala, usa ‘Evitar wifi’ para mantener el sistema Reply alejado de los canales wifi en uso: elige el canal o los canales wifi (1, 6, 11 o una combinación) que usa la red, o ‘Ninguno’.

![La configuración de CRS940 para los pulsadores Fleetwood Reply](../assets/images/setup-buzzers-reply-settings.webp){ width="450" loading=lazy }

Consulte [Pulsadores Fleetwood Reply](../hardware-installation/fleetwood-reply-buzzers.md) para obtener más información sobre la instalación del sistema Reply.

!!! note

    Al jugar el quiz, no es necesario utilizar todos los pulsadores indicados en Quiz Setup. Antes de iniciar el quiz, se muestra una pantalla de registro de pulsadores. Los jugadores participantes se dan a conocer pulsando una tecla de su pulsador durante esta pantalla de registro.

### Mandos virtuales

QuizXpress incluye un mando virtual basado en software que puede ejecutarse en el mismo equipo o en otros equipos de la red. Se conecta a QuizXpress Live mediante una conexión TCP/IP. Cada mando virtual tiene un identificador de mando que puede cambiar al instante.

![Tres mandos virtuales](../assets/images/setup-virtual-keypads.webp){ width="360" loading=lazy }

!!! note

    Al iniciar Live con mandos virtuales configurados, es posible que Windows le pida confirmación para abrir un puerto en el firewall local.

Con el mando virtual es muy fácil probar su quiz, incluso si no dispone de hardware real.

### Pulsadores Sony Buzz™

![](../assets/images/image313.webp){ width="150" align=left loading=lazy }QuizXpress también funciona con los pulsadores Sony Buzz™. El sistema funciona tanto con la versión con cable como con la inalámbrica de estos pulsadores.

Tenga en cuenta que la versión inalámbrica de estos pulsadores está diseñada para funcionar en un radio máximo aproximado de 10 metros (26 pies). La edición QuizXpress Home funciona con un máximo de 12 unidades Sony Buzz inalámbricas. La edición QuizXpress Pro no tiene límite, aunque en la práctica no se han utilizado más de 16, debido a limitaciones prácticas (un receptor por cada 4 pulsadores y limitaciones de distancia).

Se utiliza un receptor USB por cada 4 pulsadores Sony inalámbricos, por lo que debe tener en cuenta que necesitará suficientes puertos USB disponibles. Además, dado que el alcance de los pulsadores es limitado, procure distribuir los receptores estratégicamente dentro de la sala del quiz, si es posible. Este tipo de dispositivo ya no se fabrica y solo está disponible en el mercado de segunda mano.

### QuizXpress Luminous y Sparkle

| ![](../assets/images/image314.webp){ width="238" loading=lazy } | ![](../assets/images/image315.webp){ width="232" loading=lazy } |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Mesas de escenario iluminadas QuizXpress Luminous                                                                                                                      | Postes pulsadores QuizXpress Sparkle                                                                                                                                  |

Los Luminous y Sparkle funcionan igual que los pulsadores QuizXpress, por lo que ese es el tipo de dispositivo que debe seleccionar en Quiz Setup. Tenga en cuenta que el poste pulsador Sparkle no tiene botones de opción múltiple, por lo que puede utilizarlo con *preguntas abiertas* o con preguntas de opción múltiple configuradas en ‘manual judgment’ (en este caso el jugador indica verbalmente al presentador del quiz cuál de las respuestas de opción múltiple es la correcta, y el presentador juzga la respuesta dada). La mesa de escenario sincroniza automáticamente sus luces con el pulsador emparejado.

## Sistemas de pulsadores de un solo botón

Además de los pulsadores con botones de opción múltiple, QuizXpress también admite pulsadores de un solo botón (a veces denominados ‘slammers’). Con estos botones, el énfasis recae realmente en el aspecto de fastest finger del juego: quien pulsa primero responde. En este caso, el presentador del quiz siempre juzga la respuesta (el juicio automático no es posible, ya que no hay botones de opción múltiple).

### Pulsadores cubo QuizXpress

| ![](../assets/images/image316.webp){ width="146" loading=lazy } | Los cubos pulsadores son dispositivos recargables con un potente LED RGB y un solo botón. Con este tipo de pulsador solo se pueden ejecutar preguntas de tipo fastest finger, ya que no hay botones de opción múltiple. Muy adecuados para las finales. Para utilizar este tipo de pulsador, simplemente seleccione ‘QuizXpress Buzzers’ como tipo de dispositivo. |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

Los cubos tienen tres colores diferentes. La siguiente tabla enumera los colores de los pulsadores y su significado:

| Color            | Significado                          |
|------------------|--------------------------------------|
| Verde            | Listo, el pulsador se puede accionar |
| Rojo             | Fuera del juego/pregunta             |
| Azul (parpadeante)  | Primera persona que pulsó         |
| Verde (parpadeante) | Se dio la respuesta correcta      |
| Rojo (parpadeante)  | Se dio una respuesta incorrecta   |

### Game Port

QuizXpress también admite dispositivos estándar de puerto de juegos (joysticks u otros controladores). Cada botón de un controlador de puerto de juegos estándar puede actuar como pulsador. Esta interfaz es especialmente útil para crear instalaciones interactivas personalizadas, por ejemplo en un museo. Póngase en contacto con nosotros para obtener más información o asistencia.

### Keyboard

| ![](../assets/images/image317.webp){ width="182" loading=lazy } | Además de los sistemas de pulsadores descritos anteriormente, también puede utilizar el teclado para pulsar. Las teclas 1, 2, 3, 4, 5, 6, 7, 8, 9 y 0 corresponden a 10 pulsadores que pueden participar. Cuando no hay pulsadores disponibles, utilizar el teclado es una buena alternativa. También puede usar esta opción con otros dispositivos pulsadores que envían pulsaciones de teclas a la aplicación. |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

## Dispositivos inalámbricos QuizXpress Galaxy RGB

| ![](../assets/images/image318.webp){ width="133" loading=lazy }![](../assets/images/image319.webp){ width="122" loading=lazy }![](../assets/images/image320.webp){ width="115" loading=lazy }![](../assets/images/image321.webp){ width="118" loading=lazy } | Los dispositivos Galaxy RGB (pulseras recargables o bombillas de mesa llamadas Spheres) están totalmente integrados con QuizXpress y mejoran la experiencia general del concurso. Cuando están habilitados, QuizXpress ofrece respuesta visual a los jugadores, por ejemplo si su respuesta fue recibida por el sistema, si su última respuesta fue correcta o incorrecta, y si siguen en el juego durante last-man-standing, etc. Para habilitar la compatibilidad con Galaxy, conecte el receptor Galaxy adicional a un puerto USB de su PC y marque la casilla ‘Enable Galaxy devices’ en Quiz Setup. |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

Los dispositivos Galaxy contienen luces LED RGB, lo que significa que pueden adoptar cualquier color. A continuación se ofrece un resumen de los colores utilizados durante un concurso.

| Evento durante el concurso          | Color                                                                          |
|-------------------------------------|--------------------------------------------------------------------------------|
| Pantalla de inicio de QuizXpress    | Se muestran colores aleatorios                                                 |
| Pantalla de registro – aún sin registrar | Azul                                                                      |
| Pantalla de registro – registrado   | Verde                                                                          |
| Pregunta – el reloj inicia la cuenta atrás | Azul                                                                    |
| Pregunta – voto recibido            | Morado                                                                         |
| Pregunta – respuesta incorrecta     | Rojo                                                                           |
| Pregunta – respuesta correcta       | Verde                                                                          |
| Last man standing – fuera del juego | Rojo; permanece en rojo hasta que termina la ronda de last-man-standing        |
| Pantalla de puntuación final        | Ganador: oro; 2<sup>º</sup> puesto: plata; 3<sup>er</sup> puesto: bronce       |

## Marcadores inalámbricos QuizXpress

| ![](../assets/images/image322.webp){ width="117" loading=lazy }![](../assets/images/image323.webp){ width="112" loading=lazy } | Con los marcadores inalámbricos, los jugadores reciben respuesta inmediata sobre su puntuación actual. El marcador puede mostrar valores de -99 a 999. Para habilitar los marcadores, conecte el receptor de marcadores a un puerto USB de su PC y marque la casilla ‘Enable wireless scoreboard’ en Quiz Setup. |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
