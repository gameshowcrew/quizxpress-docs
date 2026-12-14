# Configuración del sistema

Los mandos móviles funcionan en uno de dos modos: a través de uno de nuestros servidores en internet (modo servidor) o en una red Wi-Fi local sin internet (modo Wi-Fi independiente). El modo y todos los demás ajustes se eligen en Quiz Setup, consulta [Configuración de la compatibilidad con mandos móviles](../../setup/setting-up-mobile-keypad-support.md).

## Modo servidor

En modo servidor, Quiz Show y los teléfonos de los jugadores se conectan a un servidor buzzerpad en internet. Los jugadores pueden unirse con un navegador o con la aplicación Smart Buzzer, consulta [Uso del mando móvil basado en web](using-the-web-based-mobile-keypad.md) y [Uso de las aplicaciones móviles de QuizXpress](using-the-mobile-apps.md).

### Elegir el servidor

Elige el servidor más cercano a ti y a tus jugadores, para obtener la mejor velocidad y para que su ventana de mantenimiento quede fuera de tu quiz. En Quiz Setup, haz clic en ‘Configurar proxy / servidor’ en la pestaña Mobile y elige el servidor en ‘Servidor que se usará:’:

| Servidor | Ubicación |
|---|---|
| https://www.buzzerpad.com | Centro de EE. UU. (el predeterminado) |
| https://www.buzzerpad.eu | Europa Occidental |
| https://www.buzzerpad.au | Centro de Australia |

En el mismo cuadro de diálogo, marca ‘Conectar mediante servidor proxy’ cuando tu red solo llegue a internet a través de un proxy. Los jugadores van al servidor que elegiste, y la aplicación de control remoto debe usar el mismo servidor (consulta [Aplicación de control remoto: Mobile Director](using-the-mobile-apps.md#aplicacion-de-control-remoto-mobile-director)).

### Una conexión a internet fiable

El modo servidor necesita una **conexión a internet fiable** con una velocidad aceptable. QuizXpress envía pocos datos en comparación, por ejemplo, con una transmisión de vídeo, pero una conexión poco fiable o caídas fuertes de velocidad afectan mucho al quiz. Si además transmites tu quiz, la transmisión de vídeo añade sus propios requisitos. Conecta tu ordenador al router con un cable para tener una conexión más constante y fiable.

Antes del quiz, ejecuta la ‘Prueba de conectividad’ en Quiz Setup: muestra en un gráfico los tiempos de ping del último minuto, con el tiempo en que la conexión estuvo caída marcado en rojo (consulta [Servidor y prueba de conectividad](../../setup/setting-up-mobile-keypad-support.md#servidor-y-prueba-de-conectividad)).

Cuando la conexión con el servidor se cae durante el quiz, Quiz Show muestra un pequeño aviso en la esquina inferior derecha de la pantalla, con una breve explicación y un indicador giratorio, mientras vuelve a conectarse. El mando web muestra ‘Reconexión ...’ en la parte superior y vuelve a conectarse solo.

### Cuando llegan más jugadores

Puedes cambiar el intervalo de dispositivos móviles mientras se juega el quiz: en QuizXpress Director, abre la pestaña Mobile, haz clic en ‘Configuración’ y después en ‘Cambiar intervalo de dispositivos’ (consulta [La pestaña Mobile](../quizxpress-director/the-mobile-tab.md#configuracion)).

### Cuando falla el ordenador

Si falla el ordenador que ejecuta el quiz, puedes continuar el quiz en otro ordenador a partir de la instantánea guardada en una memoria USB. En modo servidor la sesión también continúa: el PIN sigue siendo el mismo, los teléfonos siguen conectados y los jugadores conservan su puntuación. Consulta [Continuar en otro ordenador con una memoria USB](../../advanced/quizxpress-live-recovery-mode.md#jugadores-con-mandos-moviles). Esto no funciona en modo Wi-Fi independiente, donde la sesión se detiene con el ordenador que ha fallado.

## Modo Wi-Fi independiente

En una configuración Wi-Fi independiente, conectas tu portátil a un router con un cable de red. El router es el punto de acceso Wi-Fi local para los teléfonos de los jugadores, para tu dispositivo con la aplicación de control remoto y para tu portátil:

![](../../assets/images/image355.webp){ width="604" loading=lazy }

El portátil obtiene una dirección IP del router y no necesita conexión a internet. Un router estándar y decente admite hasta unos 50 jugadores; también hay routers que gestionan más conexiones. Los teléfonos y tabletas deben conectarse al mismo router. En la aplicación Smart Buzzer, el botón ‘Join local Wifi game’ se habilita en cuanto el teléfono encuentra el quiz en ejecución. Los jugadores necesitan la aplicación para este modo: el mando web no funciona en Wi-Fi local.

En una red Wi-Fi saturada, las imágenes tardan más en llegar a los teléfonos. Pon ‘Calidad de imagen’ en ‘Media’ o ‘Baja’ en la Configuración de dispositivos móviles de QuizXpress Director (pestaña Mobile, ‘Configuración’) para enviar imágenes más pequeñas, que llegan antes.

!!! note
    Algunos antivirus incluyen cortafuegos muy estrictos que necesitan una configuración especial para permitir el tráfico de red de QuizXpress. Añade una excepción que permita todo el tráfico del programa *qxserver.exe* de la carpeta de instalación de QuizXpress. Con el cortafuegos estándar de Windows esto no es necesario.
