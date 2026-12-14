# Configuración de la compatibilidad con mandos móviles

QuizXpress permite utilizar teléfonos móviles y tabletas como dispositivos de entrada. Los jugadores pueden conectarse mediante un navegador web estándar o utilizar nuestra aplicación Smart Buzzer para Android e iOS. Debe disponer de una licencia que admita mandos móviles antes de poder activar esta función.

Para habilitar la compatibilidad con mandos móviles, marque primero la casilla ‘Enable mobile keypad support’. A continuación verá tres secciones para configurar:

## Modo de servidor

Hay dos formas de ejecutar el sistema con mandos móviles:

1)  Mediante uno de nuestros servidores en la nube (se requiere internet para usted y para sus jugadores, que pueden participar desde cualquier lugar del mundo)

2)  Mediante un router Wi-Fi local conectado a su portátil (no se requiere internet, pero todos los jugadores deben estar en un mismo lugar físico para conectarse a su router)

![La pestaña Mobile de Quiz Setup](../assets/images/setup-mobile-tab.webp){ width="455" loading=lazy }

Hay varias opciones:

- **Modo headless** – Utilícela cuando no haya una pantalla externa o proyector disponible y desee que los jugadores jueguen únicamente con su móvil. Tenga en cuenta que en este caso no se admiten los minijuegos ni las preguntas de vídeo. Al jugar en modo headless, solo se mostrará la pantalla de Director en el equipo con un reproductor de quiz integrado (consulte [QuizXpress Director](../live/quizxpress-director/index.md) para obtener más información sobre Director).

- **Mostrar imágenes en el dispositivo móvil** – Indica si las imágenes también se envían a la aplicación Smart Buzzer / aplicación de navegador buzzerpad (nota: durante el quiz puede activar o desactivar esto en los Mobile Settings de Director).

- **Habilitar la sala de espera** – cuando está activada, todos los jugadores móviles pasan inmediatamente a ‘disabled’ tras registrarse y no pueden participar en el quiz, aunque su dispositivo mostrará las preguntas. El anfitrión debe habilitar primero a cada jugador en Director. Utilícela, por ejemplo, cuando los jugadores deban pagar una entrada antes de poder participar.

- **Habilitar la moderación de los nombres de equipo** – cuando está habilitada, el servidor buzzerpad analiza los nombres de los jugadores en busca de palabras malsonantes de una lista predefinida (actualmente solo en neerlandés, inglés y francés) y las sustituye por ‘#####’.

- **Permitir imágenes de perfil** – los jugadores pueden añadir una imagen de perfil al unirse. Quiz Show la muestra en los marcadores, en el panel de fastest finger y en la pantalla de bonificación.

## Recopilación de datos con campos personalizados

El sistema permite recopilar datos de cada usuario en una pantalla que aparece después de conectarse al quiz. Los campos que se van a recopilar pueden configurarse aquí, en Quiz Setup, y los datos capturados estarán disponibles después del quiz en el archivo de salida de Analyzer.

![El cuadro de diálogo Editar los campos personalizados](../assets/images/setup-custom-fields-dialog.webp){ width="449" loading=lazy }

Haz clic en ‘Editar los campos de recogida de datos...’ para abrir la lista de campos. Para añadir un campo, haz clic en ‘Añadir’ e introduce los detalles en la ventana emergente de campo personalizado. ‘Editar’, ‘Quitar’, ‘Arriba’ y ‘Abajo’ modifican la lista.

![Añadir un campo personalizado](../assets/images/setup-custom-field-dialog.webp){ width="296" loading=lazy }

Cuando el usuario se conecta, se le presenta una pantalla de entrada de datos, como en el siguiente ejemplo:

![](../assets/images/image327.webp){ width="211" loading=lazy }

## Servidor y prueba de conectividad

Al utilizar el modo ‘Servidor remoto’, puedes seleccionar el servidor que aloja tu sesión de quiz haciendo clic en el botón ‘Configurar proxy / servidor’. El servidor predeterminado es [www.buzzerpad.com](http://www.buzzerpad.com). Este servidor está situado en el centro-sur de EE. UU. Si te encuentras en Europa, puede que prefieras cambiar a [www.buzzerpad.eu](http://www.buzzerpad.eu) para obtener una menor latencia.

En el mismo cuadro de diálogo puedes marcar ‘Conectar mediante servidor proxy’ cuando tu red solo llega a internet a través de un proxy, e introducir su URL, nombre de usuario y contraseña.

Haz clic en ‘Prueba de conectividad’ para comprobar la conexión con el servidor antes de que empiece el quiz. La prueba muestra el servidor, el estado de la conexión, la latencia y el último error, si lo hay. Un gráfico que se desplaza muestra los tiempos de ping del último minuto; el tiempo durante el que la conexión estuvo caída se marca en rojo. Deja la prueba abierta un rato para ver si la conexión es estable.

## Sección de mandos móviles

Aquí se configura el intervalo de mandos que pueden conectarse a su quiz. También puedes cambiar el intervalo durante el quiz, en la pestaña Mobile de [QuizXpress Director](../live/quizxpress-director/the-mobile-tab.md). De forma predeterminada, al habilitar la compatibilidad con mandos móviles, el campo ‘Intervalo de dispositivos móviles’ se rellena con los identificadores del 1 hasta el número máximo de jugadores permitido por su licencia.

Si dispone de un kit de pulsadores o mandos, puede ampliarlo con jugadores que juegan con mandos móviles. En este caso, al habilitar la compatibilidad con mandos móviles, aparece un ‘Intervalo de dispositivos móviles’ que comienza con el identificador de mando o pulsador más alto definido en la pestaña Buzzers. El número máximo en este caso es el permitido por su licencia.

Ejemplo: en la pestaña Buzzers, indica que juega con los mandos QuizXpress 1-20. En la pestaña Mobile, habilita la compatibilidad con mandos móviles. Si tiene una licencia Ultimate 50 (que permite hasta 50 jugadores), el campo ‘Intervalo de dispositivos móviles’ se rellenará con 21-50.

### Jugar en grupos

Cuando desee que su público compita en grupos utilizando dispositivos móviles, debe predefinir una lista de grupos. Cuando un jugador se conecta a su quiz, se le solicita en su dispositivo que seleccione el grupo por el que jugará.

Al hacer clic en el botón ‘Grupos’, aparece un formulario donde puede configurar los grupos y su comportamiento:

![El cuadro de diálogo Grupos móviles](../assets/images/setup-mobile-groups-dialog.webp){ width="298" loading=lazy }

Añade y quita grupos con ‘Agregar grupo’ y ‘Quitar grupo’, o haz clic en ‘Importar grupos’ para leer los nombres de los grupos desde un archivo de Excel (primera columna de la primera hoja) o un archivo de texto (un nombre por línea). En la sección inferior se define el comportamiento para las preguntas de fastest finger y de votación (consulta [Agrupación de mandos](setting-up-teams-the-teams-tab-page.md#agrupacion-de-mandos) para ver las opciones). Con ‘Permitir que los jugadores cambien de grupo’ marcada, un jugador que vuelve a unirse después de que haya empezado el quiz puede elegir otro grupo; desmárcala para mantener a los jugadores en el grupo que eligieron antes de la primera pregunta. ‘Mostrar la respuesta del grupo en tiempo real’ muestra en pantalla las respuestas por grupo mientras corre el reloj.

### Personalización de marca de la aplicación móvil

Al jugar con la aplicación QuizXpress Smart Buzzer, haz clic en ‘Personalización de la app’ para configurar tu propia marca: los colores, la imagen de bienvenida (que se muestra mientras los jugadores esperan la primera pregunta), la imagen de fondo detrás de las preguntas y el logotipo del pie de página. ‘Exportar’ guarda una marca en un archivo e ‘Importar’ la vuelve a leer, por ejemplo en otro ordenador; ‘Restablecer’ vuelve a la marca de QuizXpress:

![El cuadro de diálogo de diseño de marca de la aplicación móvil](../assets/images/setup-app-branding-dialog.webp){ width="400" loading=lazy }

## Sección de mando a distancia móvil del anfitrión

En esta sección se presenta el código QR utilizado para conectar la aplicación de control remoto con su equipo.

La aplicación para controlar el quiz en curso está disponible para Android e iOS. Puede encontrarlas aquí:

| Mobile Director para Android | <https://play.google.com/store/apps/details?id=com.gameshowcrew.quizxpressdirector> |
|-----------------------------|-------------------------------------------------------------------------------------|
| Mobile Director para iOS     | <https://apps.apple.com/us/app/quizxpress-director/id1493187163>                    |

En la aplicación de mando a distancia móvil puede registrar varios equipos para controlarlos. Estos equipos se muestran por su ‘Location name’, que se puede establecer en la sección Mobile remote. El nombre predeterminado es el nombre del equipo.

Para conectar el mando a distancia móvil del presentador al equipo, abra la aplicación Virtual remote y haga clic en el botón ‘más’. Se abre un lector de códigos QR en su dispositivo móvil. Escanee el código QR que se muestra en la sección Mobile remote, y el nombre introducido en el campo ‘Location name’ se añadirá a la lista de equipos de la aplicación de mando a distancia móvil.

‘Código nuevo’ sustituye el código QR por uno nuevo. Hazlo cuando alguien que ya no deba controlar tu quiz haya escaneado el código: todas las aplicaciones de control remoto registradas con el código antiguo tendrán que escanear el nuevo.

!!! warning

    Tenga en cuenta que la aplicación tiene un ajuste de servidor que debe corresponder al servidor que seleccionó en Quiz Setup. Además, si utiliza Wi-Fi, debe cambiar el ajuste de la aplicación a ‘Wi-Fi’.

## Otras opciones – Waiting room

Si ejecuta un quiz con QuizXpress Mobile y desea tener más control sobre quién entra en el juego, puede utilizar el ajuste ‘Waiting Room’. Cuando este ajuste está activo, los jugadores que entran en el juego están inactivos de forma predeterminada.

Para dejar entrar a los jugadores en el juego, habilítelos explícitamente en la pestaña Teams de QuizXpress Director. Un ejemplo es un quiz de bar en el que los jugadores deben pagar una pequeña cuota para participar: al recibir el pago de un jugador, el anfitrión puede habilitar a ese jugador.
