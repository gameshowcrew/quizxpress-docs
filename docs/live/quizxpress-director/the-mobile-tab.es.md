# La pestaña Mobile

La pestaña ‘Mobile’ muestra todos los dispositivos móviles conectados en este momento. Solo se muestra cuando los teclados móviles están activados en Quiz Setup (consulta [Configurar la compatibilidad con teclados móviles](../../setup/setting-up-mobile-keypad-support.md)).

![](../../assets/images/image455.webp){ loading=lazy }

## Barra de herramientas

- **Actualizar**: vuelve a cargar la lista de dispositivos conectados.
- **Seleccionar sintonía**: permite que el jugador del dispositivo seleccionado elija una sintonía de equipo. Selecciona exactamente un dispositivo.
- **Enviar mensaje**: envía un mensaje de texto al jugador o jugadores seleccionados.
- **Añadir el jugador a la lista negra**: bloquea al jugador seleccionado para que ya no pueda conectarse a la sesión actual. Selecciona exactamente un dispositivo.
- **Prueba de latencia**: comprueba la calidad de la conexión de todos los dispositivos (ver más abajo).
- **Emparejar con el mando del presentador**: muestra el código QR que debes escanear con la aplicación Mobile Director (el mando a distancia del presentador) para añadir este ordenador a los ordenadores que puede controlar. Consulta [Aplicación de control remoto: Mobile Director](../using-mobile-keypads/using-the-mobile-apps.md#aplicacion-de-control-remoto-mobile-director).
- **Actualizar los tickets**: vuelve a enviar los tickets al servidor. Solo se muestra cuando [vendes tickets](../using-mobile-keypads/making-money-by-selling-tickets.md) para la sesión.
- **Estado de la conexión**: un símbolo de Wi-Fi indica si Quiz Show está conectado al servidor móvil. Si no lo está, el texto de al lado dice ‘Conectando...’, ‘Reconectando...’ o ‘Desconectado’.
- **PIN de la sesión**: el PIN que introducen los jugadores para unirse (cuando se ejecuta en modo servidor).
- **Configuración**: abre la ventana ‘Configuración de dispositivos móviles’ (ver más abajo).
- **Chat**: ‘Abrir el chat para todos’ o ‘Cerrar el chat para todos’ (ver más abajo).
- **Cerrar la sesión**: desconecta a todos los jugadores móviles y cierra la sesión móvil. Sus jugadores se deshabilitan y los teclados móviles quedan desactivados durante el resto del show. No se puede deshacer, así que Director te pide que lo confirmes. Solo está disponible cuando también hay configurado un sistema de pulsadores físico, para que el show pueda continuar con él.

## Prueba de latencia

La prueba de latencia se usa sobre todo en el modo Wi-Fi local, para comprobar si todos tus jugadores tienen una conexión sólida con tu router. Envía un ping a todos los dispositivos y mide el tiempo que tarda en llegar la respuesta. El resultado se representa detrás de cada dispositivo móvil en un gráfico como este:

![](../../assets/images/image456.webp){ loading=lazy }

Cuando un dispositivo es muy lento o está desconectado, el gráfico se pone en rojo y puedes avisar al jugador de que se acerque al punto de acceso. La prueba se detiene sola al cabo de 30 segundos; haz clic otra vez en ‘Prueba de latencia’ para detenerla antes. No ejecutes la prueba durante el quiz: consume ancho de banda Wi-Fi y capacidad del servidor.

## Chat instantáneo

Para chatear con los jugadores, haz clic en ‘Chat’ y elige ‘Abrir el chat para todos’:

![](../../assets/images/image457.webp){ width="171" loading=lazy }

Los jugadores ven entonces un botón de chat en su teléfono.

![](../../assets/images/image458.webp){ width="163" loading=lazy } ![](../../assets/images/image459.webp){ width="166" loading=lazy }

Con el botón de chat, los jugadores envían mensajes de chat al presentador del quiz. Aparecen en la pestaña ‘Chat’ de Director, que se añade en cuanto abres el chat o un jugador envía un mensaje. Ves los mensajes por jugador y puedes responder a cada jugador individualmente con ‘Enviar’. Haz clic con el botón derecho en un mensaje para copiarlo, o para copiar toda la conversación.

![](../../assets/images/image460.webp){ width="416" loading=lazy }

Elige ‘Cerrar el chat para todos’ para terminar el chat.

!!! note
    El chat solo está disponible para los jugadores del sitio web buzzerpad (pulsador web), no en la aplicación Smart Buzzer.

## Configuración

El botón ‘Configuración’ abre la ventana ‘Configuración de dispositivos móviles’:

![](../../assets/images/image461.webp){ width="332" loading=lazy }

### Mensajes

Mensajes opcionales a los dispositivos que ayudan a los jugadores a entender lo que pasa:

- ‘Enviar confirmación al dispositivo móvil cuando se reciba el voto’: confirma al dispositivo cada respuesta recibida, por ejemplo ‘Hemos recibido la respuesta D.’.
- ‘Enviar un mensaje cuando no se dé la respuesta o no llegue a tiempo’: solo envía un aviso cuando no se ha recibido ninguna respuesta o la respuesta no se procesó a tiempo (por ejemplo, por la latencia de la transmisión de vídeo).
- ‘Enviar un mensaje cuando se ganen o pierdan puntos en preguntas abiertas’
- ‘Mostrar el indicador de acierto/fallo después de cada pregunta’: el dispositivo muestra si el jugador ha respondido correcta o incorrectamente.

### Indicador del PIN de la partida

Muestra el PIN de la partida en la pantalla del quiz durante el quiz: ‘Oculto’, ‘Arriba a la izquierda’, ‘Arriba a la derecha’, ‘Abajo a la izquierda’ o ‘Abajo a la derecha’. Marca ‘Mostrar la dirección del servidor (URL)’ para mostrar también la dirección del sitio web del pulsador. El indicador no se usa en el modo Wi-Fi, ya que en ese modo no hay PIN. Tiene este aspecto:

![](../../assets/images/image462.webp){ width="310" loading=lazy }

### Configuración del dispositivo móvil

- ‘Silenciar el sonido’: los teclados no reproducen sonidos.
- ‘Usar una disposición de teclado sencilla’: el sitio web buzzerpad solo muestra un teclado de 7 botones (modo heredado).
- ‘Mostrar imágenes’: muestra también las imágenes de las diapositivas en los teléfonos. Con ‘Calidad de imagen’ eliges su tamaño: ‘Predeterminada’, ‘Media’ o ‘Baja’. Media y Baja envían imágenes más pequeñas, que llegan antes en una red Wi-Fi saturada.

### Configuración del código QR

Elige adónde apunta el código QR de la pantalla del quiz: ‘Mostrar la URL del servidor’ (el pulsador web, según lo configurado en Quiz Setup) o ‘Mostrar el enlace a las tiendas de aplicaciones móviles’ (la aplicación Smart Buzzer en las tiendas de aplicaciones de iOS y Android).

- ‘URL personalizada (opcional)’: otra dirección que se muestra en el código QR y en el indicador del PIN, en lugar de la dirección del servidor.
- ‘Extensión de la URL (parámetros)’: parámetros adicionales que se añaden a la URL del pulsador web y que sirven para personalizar la imagen de marca del teclado web. Consulta [Personalizar la marca del sitio web buzzerpad](../using-mobile-keypads/branding-the-buzzerpad-website.md).

### Retardo del servidor

Esta sección está plegada a menos que haya un retardo configurado; haz clic en su título para abrirla.

El control deslizante (de 0 a 20 segundos) retrasa todos los comandos enviados a los dispositivos móviles, para sincronizarlos con tu transmisión. Déjalo en 0 cuando no estés transmitiendo. Por ejemplo, si la latencia de tu transmisión de YouTube es de unos 3 segundos, ajusta el retardo a 3 segundos: cuando la cuenta atrás empieza en la transmisión de YouTube de los jugadores, también empieza en su dispositivo. Sin el retardo, la cuenta atrás del dispositivo empezaría 3 segundos antes que el temporizador en YouTube, lo que resulta confuso.

Con ‘Ampliar el tiempo de respuesta en … segundos’ marcado, el sistema sigue aceptando respuestas después de que termine la cuenta atrás, durante el tiempo configurado con el control deslizante. Así se compensa la latencia de la transmisión: con un retardo de 5 segundos, los jugadores al otro lado de la transmisión siguen viendo correr el reloj 5 segundos después de que se haya detenido en el estudio, y sus respuestas de esos últimos 5 segundos siguen contando.

## Cambiar el intervalo de dispositivos móviles durante el quiz

Imagina que has lanzado un quiz en línea para hasta 20 jugadores (intervalo de dispositivos ‘1-20’) y, 10 minutos después de empezar tu introducción, otros 15 jugadores quieren unirse. No hace falta que reinicies el quiz y hagas que todos se registren de nuevo con un PIN nuevo: puedes cambiar el intervalo de dispositivos móviles mientras el quiz está en marcha.

En la pestaña Mobile, haz clic en ‘Configuración’, luego en ‘Cambiar intervalo de dispositivos’, e introduce el ‘Intervalo nuevo’ (por ejemplo ‘1-200’ o ‘80,90-100’). Haz clic en ‘Cambiar ahora’.

![](../../assets/images/image463.webp){ loading=lazy }

Director comprueba el nuevo intervalo, pide confirmación y actualiza el servidor. Rechaza un intervalo con más dispositivos de los que permite tu licencia, y un intervalo que se solape con el de tus pulsadores físicos. Si reduces el intervalo, por ejemplo de ‘1-50’ a ‘1-20’, Director muestra los ID de dispositivo que quedarán fuera: esos jugadores se desconectan y se deshabilitan.

El nuevo intervalo se conserva cuando continúas el quiz desde una instantánea, con el mismo PIN.
