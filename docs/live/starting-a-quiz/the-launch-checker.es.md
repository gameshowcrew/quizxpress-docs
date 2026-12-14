# El comprobador de inicio

Cada vez que se inicia un quiz, QuizXpress Live comprueba primero el quiz, los ajustes y el ordenador, para evitar sorpresas durante el show. Si todo está bien, no ves nada. Si se detectan problemas, la ventana del comprobador de inicio los enumera, con la diapositiva a la que se refieren (o ‘-’ para el quiz en su conjunto). Los mensajes reales pueden diferir del ejemplo:

![](../../assets/images/image401.webp){ width="591" loading=lazy }

## Qué se comprueba

Entre otras cosas, se comprueba:

- **Archivos**: los sonidos y vídeos vinculados, la música, el logotipo, el vídeo de bienvenida, las imágenes y carpetas de la presentación configuradas en Quiz Setup, y la carpeta de puntuaciones.
- **El quiz**: una ronda Trivia Board, Trivia Ladder o Bingo junto con ‘Aleatorizar preguntas’ en Quiz Setup, la diapositiva que sigue a una apuesta, una pregunta ‘Texto’ o ‘Letra’ sin respuesta correcta, una pregunta cuyo tipo de entrada no puede responder el sistema de pulsadores, fuentes y estilos que faltan, y un quiz en dos idiomas que no está en 4:3.
- **La licencia**: el sistema de pulsadores, los mandos móviles y el Bingo seleccionados en Quiz Setup deben estar cubiertos por tu licencia.
- **El ordenador**: la reproducción de sonido, el volumen de QuizXpress Live en el Mezclador de volumen de Windows (silenciado o muy bajo), el espacio libre en disco, una conexión a internet cuando se usan mandos móviles a través de internet, una red local para el servidor Wi-Fi local, y voces de texto a voz que no están instaladas.
- **Ajustes**: el [menú del presentador](../controlling-the-quiz.md#quizmaster-help-menu). Si está activado en Quiz Setup, el comprobador de inicio te avisa y lo desactiva para este show, porque el público lo vería. Aun así puedes abrirlo con F1. En una ejecución de prueba desde Studio, el menú sigue activado.

## Ignorar, Salir o Editar el tema

Cada problema tiene un icono que indica su gravedad:

- **Advertencia** o **Error**: puedes continuar con ‘Ignorar’, o parar con ‘Salir’ para corregir primero el problema. Continuar mientras hay advertencias o errores puede provocar problemas o un comportamiento inesperado durante el show.
- **Fatal**: el quiz no se puede reproducir, así que ‘Ignorar’ está desactivado y solo puedes elegir ‘Salir’. Esto ocurre, por ejemplo, cuando el sistema de pulsadores o los mandos móviles no están cubiertos por tu licencia, cuando ‘Aleatorizar preguntas’ está activado en un quiz con una ronda Trivia Board, Trivia Ladder o Bingo, o cuando un skin personalizado hace referencia a una carpeta que no existe.

Si usas un skin personalizado, el botón ‘Editar el tema’ abre el archivo del skin en el Bloc de notas, para que puedas corregirlo enseguida. Consulta [Skinning](../../advanced/skinning/index.md).

!!! note
    Con la opción de línea de comandos `-suppressdialogs` no se muestra la ventana del comprobador de inicio: los problemas se escriben en el archivo de registro y el quiz se inicia. Consulta [Opciones de línea de comandos](../command-line-options.md).
