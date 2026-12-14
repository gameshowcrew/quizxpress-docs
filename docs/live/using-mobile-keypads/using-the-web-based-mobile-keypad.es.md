# Uso del mando móvil basado en web

El mando web es para quizzes en los que tienes internet y no quieres que tus jugadores instalen la aplicación Smart Buzzer. Los jugadores se unen con cualquier navegador web en su teléfono o tableta.

## Unirse a un quiz

1. En Quiz Setup elegiste el servidor (‘Configurar proxy / servidor’ en la pestaña Mobile), por ejemplo https://www.buzzerpad.com. Consulta [Elegir el servidor](setting-up-the-system.md#elegir-el-servidor).
2. Cuando empieza el quiz, Quiz Show muestra en pantalla la dirección del servidor y un PIN de 5 dígitos.
3. Los jugadores van a esa dirección, introducen el PIN en ‘PIN DE JUEGO’ y su nombre en ‘NOMBRE’, y tocan ‘GO’.

Los jugadores también pueden escanear un código QR en lugar de escribir la dirección. Pulsa Q en Quiz Show, haz clic en ‘Mostrar el código QR’ en QuizXpress Director o elige ‘Mostrar u ocultar el código QR’ en el menú contextual de la pantalla del quiz. El código QR abre el sitio web buzzerpad con el PIN ya rellenado: el campo del PIN queda oculto y los jugadores solo introducen su nombre.

![](../../assets/images/image356.webp){ loading=lazy }

Lo que muestra el código QR se define en la Configuración de dispositivos móviles de QuizXpress Director (pestaña Mobile, ‘Configuración’), en ‘Configuración del código QR’: ‘Mostrar la URL del servidor’ muestra el código del mando web y ‘Mostrar el enlace a las tiendas de aplicaciones móviles’ un código que lleva a la aplicación Smart Buzzer. ‘URL personalizada (opcional)’ sustituye la dirección del servidor, por ejemplo por tu propio enlace corto, y ‘Extensión de la URL (parámetros)’ añade parámetros para personalizar el mando web (consulta [Personalizar la imagen del sitio web buzzerpad](branding-the-buzzerpad-website.md)).

En un teléfono, la pantalla de inicio de sesión también tiene un enlace ‘Instala nuestra app’, que abre la aplicación Smart Buzzer en el App Store o en Google Play.

El mando web usa el idioma del navegador: inglés, neerlandés, francés, alemán, italiano, español, portugués, coreano, letón, polaco, ruso o turco. Con otros idiomas aparece en inglés.

### Foto de perfil

En buzzerpad.com, buzzerpad.eu y buzzerpad.au, la pantalla de inicio de sesión tiene un botón redondo para una foto de perfil. Al tocarlo aparecen ‘Seleccionar’ (una imagen del teléfono), ‘Tomar foto’ (con la cámara, si el teléfono tiene una) y ‘Borrar’. La foto solo se envía al quiz si marcaste ‘Permitir imágenes de perfil’ en Quiz Setup. Quiz Show la muestra entonces en los marcadores, en el panel de fastest finger y en la pantalla de bonificación. Si la foto se rechaza, el jugador ve ‘Su foto de perfil fue rechazada.’ Los sitios web personalizados con dominio propio no tienen este botón.

### Formulario de recopilación de datos

Si configuraste campos de recopilación de datos en Quiz Setup (consulta [Recopilación de datos con campos personalizados](../../setup/setting-up-mobile-keypad-support.md#recopilacion-de-datos-con-campos-personalizados)), los jugadores reciben un formulario justo después de unirse. Los campos pueden contener texto, un número, una fecha, una dirección de correo electrónico, un número de teléfono o un interruptor sí/no. Los campos obligatorios están marcados con *. Los jugadores marcan una casilla para consentir la recopilación de sus datos; si lo envían sin marcarla, se les pide primero su consentimiento. ‘OMITIR’ solo aparece cuando ningún campo es obligatorio. El formulario se muestra una vez por quiz: un jugador que vuelve a unirse con el mismo PIN no lo ve de nuevo, y el navegador recuerda las respuestas para el siguiente quiz.

### Elegir un grupo

Si definiste grupos en Quiz Setup (consulta [Jugar en grupos](../../setup/setting-up-mobile-keypad-support.md#jugar-en-grupos)), los jugadores ven ‘Por favor seleccione su equipo’ después de tocar ‘GO’ y eligen su grupo de la lista. En un quiz con entradas, introducen la entrada en la misma ventana, ‘Ticket y equipo’. El grupo aparece detrás del nombre del jugador, en la parte superior del mando.

### Entradas

En un quiz con entradas, los jugadores ven ‘Boleto requerido’ después de tocar ‘GO’ e introducen el código de su entrada. Consulta [Ganar dinero vendiendo entradas](making-money-by-selling-tickets.md).

## Jugar

En la parte superior derecha del mando, los jugadores ven el número de su mando y, debajo, el PIN del quiz.

Algunas pantallas del mando web:

| ![](../../assets/images/image357.webp){ width="142" loading=lazy } | ![](../../assets/images/image358.webp){ width="141" loading=lazy } | ![](../../assets/images/image359.webp){ width="141" loading=lazy } |
|---|---|---|
| Pantalla de inicio de sesión | Mando web simple | Pregunta numérica |
| ![](../../assets/images/image360.webp){ width="161" loading=lazy } | ![](../../assets/images/image361.webp){ width="159" loading=lazy } | ![](../../assets/images/image362.webp){ width="158" loading=lazy } |
| Promoción | Pregunta de ordenación | Pregunta con imagen |
| ![](../../assets/images/image363.webp){ width="163" loading=lazy } | ![](../../assets/images/image364.webp){ width="158" loading=lazy } | ![](../../assets/images/image365.webp){ width="154" loading=lazy } |
| Efecto de imagen | Pregunta de texto con imagen | Pregunta de opción múltiple con imágenes |

Además de estas, el mando web tiene pantallas para:

- **Preguntas de emparejar**: los jugadores tocan un elemento de una columna y después su pareja en la otra; una línea une la pareja. ‘ENVIAR’ se habilita cuando todos los elementos tienen pareja; ‘DESPEJAR’ vuelve a empezar.
- **Preguntas de zona activa**: los jugadores tocan la zona de la imagen y después ‘ENVIAR’.
- **Bingo**: el cartón de Bingo del jugador, en el que marca los números cantados, con un botón ‘BINGO!’ para cantar Bingo. Si el presentador lo pide, los jugadores confirman antes la reclamación. Consulta [Ronda de Bingo](../../studio/slide-and-game-formats/bingo-round.md).
- **Thumbs up/thumbs down**: cuando el presentador pide a los demás jugadores que juzguen una respuesta de fastest finger, votan ‘Sí’ o ‘No’ (consulta [Thumbs Up/Thumbs Down](using-the-mobile-apps.md#thumbs-upthumbs-down)).
- **Promociones**: imágenes que envías desde la pestaña Media Player de QuizXpress Director con ‘Mostrar en el móvil’ (consulta [Promociones](using-the-mobile-apps.md#promociones)), y la imagen de bienvenida de la [Personalización de la app](../../setup/setting-up-mobile-keypad-support.md#personalizacion-de-marca-de-la-aplicacion-movil) mientras los jugadores esperan la primera pregunta.
- **Gráfico de respuestas**: cuando muestras en pantalla el gráfico de las respuestas, los teléfonos también lo muestran.
- **Puntuaciones**: las puntuaciones intermedias y las finales, reveladas por pasos.

### Comodines

Si el quiz tiene comodines (consulta [Comodines](../../studio/other-functionality/jokers.md)), aparece un botón de comodín en la parte inferior derecha de la pantalla de la pregunta. Los jugadores lo tocan y eligen el comodín que quieren jugar.

### Chat

Cuando abres un chat desde la pestaña Mobile de QuizXpress Director, aparece un botón de chat en los teléfonos de los jugadores, para que puedan enviarte mensajes. Consulta [Chat instantáneo](../quizxpress-director/the-mobile-tab.md#chat-instantaneo).

## Salir y volver

El navegador recuerda el PIN, el nombre y un ID de usuario. Un jugador que cierra la página, o cuyo teléfono pierde la conexión, vuelve al mismo mando con la misma puntuación abriendo de nuevo el sitio web y tocando ‘GO’. El botón Atrás del navegador pregunta antes ‘¿Dejar el cuestionario?’, como recordatorio de que el jugador puede volver en cualquier momento.

Esto solo funciona cuando el navegador puede guardar datos. La pantalla de inicio de sesión avisa de que la navegación privada o de incógnito no es compatible: en esos modos los datos se borran al cerrar el navegador y el jugador puede perder sus puntos.

Cuando la conexión es lenta, el mando muestra ‘Conexión lenta detectada. Si está conectado a Wi-Fi, acérquese a su enrutador.’

!!! note
    También ofrecemos alojar el mando web en tu propio dominio, con la imagen de marca de tu empresa. Ponte en contacto con nosotros para obtener más información.
