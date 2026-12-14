# Descripción general

Con QuizXpress Mobile, los jugadores usan su propio teléfono o tableta como mando. Pueden unirse a un quiz entrando en nuestro sitio web buzzerpad (se necesita conexión a internet) e introduciendo el PIN que aparece en pantalla.

Los jugadores también pueden jugar sin conexión a internet. En ese caso usan la aplicación QuizXpress Smart Buzzer, disponible para iOS y Android. Se conecta un router Wi-Fi al ordenador y todos los jugadores conectan su teléfono a él. Cuando inicias el quiz, los jugadores tocan ‘Join local Wifi game’ en la aplicación Smart Buzzer. La aplicación también puede unirse a un quiz por internet con un PIN.

## Configuraciones posibles

| Escenario | Los jugadores usan | Internet necesario | Router Wi-Fi necesario | Dispositivo móvil necesario | Aplicación móvil necesaria |
|---|---|---|---|---|---|
| 1 | Mandos inalámbricos de radiofrecuencia (RF) | No | No | No | No |
| 2 | Navegador web en buzzerpad.com | Sí | No | Sí | No |
| 3 | Aplicación Smart Buzzer en Wi-Fi local | No | Sí | Sí | Sí |
| 4 | Aplicación Smart Buzzer en buzzerpad.com con un PIN | Sí | No | Sí | Sí |

Cada escenario tiene sus ventajas e inconvenientes; cuál es el mejor depende de tu situación.

| Escenario | Ventajas | Inconvenientes |
|---|---|---|
| 1 Mandos RF inalámbricos | No depende de internet, del Wi-Fi ni de los teléfonos de los jugadores. Sencillo de usar para los jugadores. | Entrada limitada (solo de la A a la F y fastest finger). Tienes que repartir los mandos y recogerlos después. |
| 2 Navegador en buzzerpad.com | Los jugadores no tienen que instalar ninguna aplicación. Apto para grupos grandes de jugadores (hasta 2000). | Se necesita una conexión a internet. |
| 3 Aplicación en Wi-Fi local | Comunicación rápida y de baja latencia. Tipos de entrada ampliados. | Un router Wi-Fi estándar solo admite grupos pequeños de unos 50 jugadores. Si en el local no hay internet ni datos móviles, los jugadores deben descargar la aplicación de antemano. |
| 4 Aplicación por internet | Apto para grupos grandes. Tipos de entrada ampliados. No hace falta configurar un Wi-Fi local. | Se necesita una conexión a internet. |

## Lo que ven los jugadores en su teléfono

El mando móvil (tanto el sitio web buzzerpad como la aplicación Smart Buzzer) muestra la pregunta completa en el teléfono, incluidas las imágenes y los efectos de imagen. Además de la opción múltiple, admite tipos de pregunta que necesitan un teléfono:

- Preguntas numéricas, por ejemplo para pedir el resultado de una fórmula o un año histórico.
- Preguntas de texto libre, con una o varias respuestas.
- Preguntas de primera letra (de la A a la Z).
- Preguntas de emparejar (relacionar los elementos de dos listas) y preguntas de zona activa (tocar la zona correcta de una imagen), nuevas en 8.6.
- Preguntas de ordenación y preguntas con varias respuestas correctas: los jugadores primero ordenan o seleccionan las respuestas en su dispositivo y después envían el resultado de una sola vez.
- Votaciones de apuesta, de respuesta del público y de minijuegos, como opción múltiple.
- Trivia Feud, con varios campos de entrada.
- Cartones de Bingo, con un botón para cantar Bingo (consulta [Ronda de Bingo](../../studio/slide-and-game-formats/bingo-round.md)).
- Banners de texto e imágenes a pantalla completa entre las preguntas.

Otras funciones del mando móvil:

- Puntos de bonificación por rapidez para los tres jugadores más rápidos que respondan correctamente. También puedes limitar cuántas veces puede ganar puntos de bonificación un mismo jugador (‘Máx. por jugador:’ en el formulario del botón ‘Speed Bonus’, consulta [Pregunta](../../studio/slide-and-game-formats/question.md)).
- Información después de cada pregunta (acierto o fallo, puntos ganados), el gráfico de respuestas cuando lo muestras en pantalla, las puntuaciones intermedias (con grupos, también las de los grupos) y las puntuaciones finales, reveladas por pasos.
- Modo headless: presentas el quiz sin pantalla central y los jugadores lo juegan todo en su teléfono. El modo headless no es posible en combinación con mandos o pulsadores físicos: configura solo dispositivos móviles.
- Control remoto del quiz con la aplicación QuizXpress Director para iOS y Android, consulta [Aplicación de control remoto: Mobile Director](using-the-mobile-apps.md#aplicacion-de-control-remoto-mobile-director).

En el mando web, los jugadores también pueden añadir una foto de perfil, jugar comodines y chatear con el presentador. Consulta [Uso del mando móvil basado en web](using-the-web-based-mobile-keypad.md).

La aplicación Smart Buzzer añade:

- Unirse a un quiz en una red Wi-Fi local, sin internet.
- Tu propia imagen de marca: en Quiz Setup, ‘Personalización de la app’ define un logotipo en el pie, una imagen de bienvenida (que se muestra mientras los jugadores esperan la primera pregunta) y una imagen de fondo detrás de las preguntas. El mando web también muestra la imagen de bienvenida. La personalización no está disponible con una licencia QuizXpress Home. Consulta [Personalización de marca de la aplicación móvil](../../setup/setting-up-mobile-keypad-support.md#personalizacion-de-marca-de-la-aplicacion-movil).
- Sintonías de equipo elegidas por los jugadores. Si defines una carpeta de sintonías (consulta [Configuración de los sonidos: la pestaña Sounds](../../setup/configuring-sounds-the-sounds-tab-page.md)), los jugadores ven una lista de todos los fragmentos de sonido que contiene y cada jugador elige una sintonía. Quiz Show la reproduce:
    - con los puntos de bonificación: la sintonía del jugador que dio primero la respuesta correcta, cuando se muestra la pantalla de puntos de bonificación;
    - en una pregunta de fastest finger: la sintonía del jugador que pulsó primero, mientras su nombre aparece en pantalla;
    - con las puntuaciones intermedias: la sintonía del jugador que va primero, cuando se muestra la clasificación.

## Ejemplos

- Un DJ presenta un quiz en un pub sin cobertura 4G. Los clientes descargan la aplicación una vez y se conectan a un router Wi-Fi local para participar. El pub no tiene televisor, así que el DJ usa el modo headless. La aplicación muestra el logotipo y las imágenes del DJ, definidos con ‘Personalización de la app’.
- Una empresa de eventos presenta un quiz para un público numeroso. La empresa no quiere que el público instale una aplicación, así que la gente se une en buzzerpad.com con un PIN. El quiz se presenta en una pantalla enorme con vídeos, sonido e imágenes.
- Una empresa de eventos transmite un quiz por internet a miles de jugadores, con un PIN en modo servidor. Los jugadores compraron una entrada de antemano; la entrada se comprueba cuando un jugador se une a la partida (consulta [Ganar dinero vendiendo entradas](making-money-by-selling-tickets.md)).
