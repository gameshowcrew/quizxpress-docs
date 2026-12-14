# Opciones de línea de comandos

Puedes iniciar QuizXpress Live (‘Quiz Show.exe’ en la carpeta de programa de QuizXpress) desde una ventana de comandos, un archivo por lotes o un acceso directo, con el archivo del quiz y una o más opciones. Escribe las opciones exactamente como se muestran, en minúsculas y cada una precedida de un guion. Pon entre comillas dobles un valor que contenga espacios.

Por ejemplo, para iniciar un quiz a pantalla completa en una ventana sin borde:

```
"Quiz Show.exe" -windowed -borderless "C:\My quizzes\quiz1.qx"
```

## Iniciar el show

| Opción | Qué hace |
|---|---|
| `-quickstart` | Omite la pantalla de bienvenida y la pantalla de cuenta atrás. |
| `-startwith=<n>` | Inicia el quiz en la diapositiva número n, contando desde 1. Por ejemplo, `-startwith=5` empieza en la 5.ª diapositiva. |
| `-settingsfile=<file>` | Carga la configuración de este archivo en lugar de la configuración actual de Quiz Setup. Úsala para cambiar fácilmente entre configuraciones, por ejemplo configuraciones de equipos, guardadas con el botón ‘Exportar’ de [Quiz Setup](../setup/index.md). |
| `-preferredskin=<name>` | La skin que se usa cuando la skin de Quiz Setup está en ‘Que elija Quiz Show’. Studio pasa la skin preferida del quiz. Una skin elegida en Quiz Setup siempre tiene prioridad. |
| `-language=<0, 1 or 2>` | Para un quiz en dos idiomas: 0 muestra ambos idiomas, 1 solo el idioma principal y 2 solo el idioma secundario. Anula ‘Idioma mostrado’ de la [pestaña Pantallas](../setup/customizing-the-look-the-screens-tab-page.md) de Quiz Setup. |
| `-nosnapshot` | No escribe ninguna instantánea de recuperación y no ofrece continuar desde una anterior. Consulta [Modo de recuperación](../advanced/quizxpress-live-recovery-mode.md). |
| `-production` | Inicia el quiz como una ejecución de producción, igual que ‘Ejecutar en producción’ de Studio. |
| `-keepconnections` | Cuando el quiz se reinicia, no se avisa a los teléfonos de los jugadores de que el quiz se reinicia, así que siguen conectados. |

## Ventana y pantalla

| Opción | Qué hace |
|---|---|
| `-windowed` | Inicia en una ventana normal, para que puedas seguir usando otras aplicaciones. |
| `-borderless` | Junto con `-windowed`: una ventana sin borde ni barra de título que ocupa toda la pantalla, de modo que parece pantalla completa. También puedes cambiar a este modo con la tecla M durante el show. |
| `-location=<x;y;width;height>` | Inicia en una ventana sin borde en esta posición y con este tamaño, en píxeles. Por ejemplo, `-location=0;0;1920;1080`. |
| `-screen=<name>` | Inicia en este monitor, por ejemplo `-screen=DISPLAY2`. |
| `-forcedirectoron=<x;y;width;height>` | Abre QuizXpress Director al inicio, sin borde, en esta posición y con este tamaño. |
| `-nosplash` | No muestra la pantalla de presentación mientras QuizXpress Live se inicia. |
| `-nomirror` | No muestra el reflejo en la pantalla de bienvenida. |
| `-showfps` | Muestra el número de fotogramas por segundo, para medir el rendimiento. |
| `-preload` | Carga todas las imágenes, sonidos y vídeos del quiz al inicio, en lugar de cuando se necesitan. Úsala solo si notas retrasos durante el quiz: necesita mucha memoria, por lo que no es adecuada para quizzes grandes. |

## Ejecuciones desatendidas

| Opción | Qué hace |
|---|---|
| `-autorun` | Simula un público: jugadores virtuales responden a todas las preguntas y el quiz avanza solo, para que puedas comprobar todo el quiz sin manejarlo. |
| `-autoexit` | Junto con `-autorun`: cierra QuizXpress Live después de la pantalla de puntuación final. |
| `-autorewind` | Vuelve a iniciar el quiz desde la pantalla de bienvenida después de la pantalla de puntuación final. |
| `-replay=<file>` | Vuelve a reproducir el quiz con las respuestas grabadas en este archivo de resultados (el archivo XML que usa el [Analyzer](../analyzer/index.md)). Implica `-autorun`. |
| `-silent` | No reproduce ningún sonido. |
| `-suppressdialogs` | No muestra ningún cuadro de diálogo: ni el comprobador de inicio (sus mensajes van al archivo de registro), ni la pregunta de continuar desde una instantánea, ni otros mensajes. Para ejecuciones sin nadie delante del ordenador. |
| `-suppresswillexpiredialog` | No muestra el mensaje de que tu licencia está a punto de caducar. |
| `-scorefile=<file>` | Escribe los resultados en este archivo CSV al final del quiz: las respuestas, puntuaciones y tiempos de cada equipo. En las preguntas de respuesta múltiple se cuenta cada respuesta elegida. |
| `-singleuser=<name>` | Inicia QuizXpress Live para un solo jugador con este nombre. QuizXpress Solo usa esta opción. |
