# La pestaña Media Player

Esta pestaña de Director muestra el reproductor multimedia de QuizXpress. Con el reproductor multimedia puedes:

- Lanzar un vídeo a pantalla completa en la pantalla principal

- Mostrar una imagen a pantalla completa en la pantalla principal

- Reproducir un archivo MP3

- Presentar una imagen o un vídeo promocional en los dispositivos móviles con ‘Mostrar en el móvil’ (archivos de hasta 5 MB, consulta [Promociones](../using-mobile-keypads/using-the-mobile-apps.md#promociones))

- Repetir/reanudar el vídeo de la diapositiva actual

- Repetir/reanudar el sonido de la diapositiva actual

- Ajustar el volumen del reproductor del quiz

- Mantener una lista de archivos multimedia

- Reproducir archivos con un solo clic desde el [panel de sonidos](#el-panel-de-sonidos)

Cuando añades archivos a la lista, en realidad se copian a la carpeta local de datos de la aplicación QuizXpress (ruta del Explorador %AppData%\QuizXpress\Media). Así se evitan problemas cuando los archivos originales se mueven, se eliminan, etc. Por eso, si eliminas un archivo de la lista, se elimina del almacenamiento de QuizXpress, pero el archivo original queda intacto.

![](../../assets/images/image454.webp){ width="605" loading=lazy }

## Buscar en la lista

Si tienes muchos archivos multimedia, usa el campo de búsqueda encima de la lista para encontrar uno rápidamente. Escribe parte del nombre de un archivo y la lista solo muestra los archivos que lo contienen; por ejemplo, 'chris' encuentra tanto 'Chris Rea - Driving home for christmas' como 'Band Aid 30 - Do They Know It's Christmas'. Da igual que uses mayúsculas o minúsculas. Pulsa Esc o borra el campo para volver a mostrar todos los archivos.

![Lista multimedia filtrada con el campo de búsqueda](../../assets/images/media-player-search.webp){ width="605" loading=lazy }

Mientras escribes en el campo de búsqueda, teclas como Espacio, 'C' y 'S' van al campo y no activan los atajos de Director. La búsqueda solo filtra la lista; el panel de sonidos conserva todos sus botones.

## El panel de sonidos

Junto a la lista, la pestaña Media Player tiene un panel de sonidos: una cuadrícula de botones de colores brillantes, como los launch pads que usan los DJ. Un clic en un botón reproduce su sonido, vídeo o imagen, de modo que las sintonías, los aplausos y la música de entrada siempre están a mano.

![Panel de sonidos con un botón en reproducción y otro en pausa](../../assets/images/media-player-sound-board.webp){ loading=lazy }

- El botón que se está reproduciendo se ilumina y muestra el tiempo restante y una barra de progreso. Un botón en pausa muestra un símbolo de pausa.
- Vuelve a hacer clic en un botón en reproducción para detenerlo.
- Los botones inactivos muestran la duración de su archivo.
- Haz clic en un botón vacío para elegir un archivo para él.
- Cuando el archivo de un botón ya no está en la carpeta multimedia, el botón lo indica.

Al hacer clic en un botón también se selecciona su archivo en la lista, de modo que los botones de reproducir, pausar, detener y rebobinar de la barra de herramientas actúan sobre ese archivo.

### Mostrar la lista, el panel de sonidos o ambos

Usa los botones ‘Lista’ y ‘Panel de sonidos’ a la derecha de la barra de herramientas para mostrar la lista, el panel de sonidos o ambos uno al lado del otro. Siempre se muestra al menos uno de ellos. Cuando se muestran los dos, arrastra el divisor entre ellos para dar más espacio a uno u otro. Director recuerda tu elección.

### Colocar archivos en los botones

La primera vez que abres el panel de sonidos, se llena automáticamente con tus archivos multimedia. Para organizarlo tú mismo:

- Arrastra un archivo de la lista a un botón.
- Arrastra archivos directamente desde el Explorador de Windows a un botón. Se añaden a la lista multimedia (se copian a la carpeta multimedia, igual que con ‘Añadir’) y se colocan en ese botón. Si sueltas varios archivos, los demás van a los siguientes botones vacíos.
- Arrastra un botón sobre otro para intercambiarlos.

Una vez que hayas cambiado el panel tú mismo, los archivos multimedia nuevos ya no se añaden a él automáticamente. Usa ‘Llenar los botones vacíos con archivos multimedia’ (ver más abajo) para añadirlos.

![Panel de sonidos junto a la lista, con el menú del botón](../../assets/images/media-player-sound-board-menu.webp){ loading=lazy }

### Opciones del botón y del panel

Haz clic con el botón derecho en un botón para:

- ‘Reproducir’ o ‘Detener’ el botón.
- ‘Archivo’: elegir qué archivo multimedia reproduce el botón. Además de tus archivos multimedia, un botón también puede controlar el sonido o el vídeo de la diapositiva actual (‘Sonido de la diapositiva’ y ‘Vídeo de la diapositiva’).
- ‘Etiqueta’: dar al botón un nombre corto, por ejemplo ‘Aplausos’ en lugar de un nombre de archivo largo. Déjala vacía para volver a mostrar el nombre del archivo.
- ‘Color’: elegir un color, o ‘Automático’ para colorear los botones por columna.
- ‘Vaciar botón’: quitar el archivo del botón. El archivo sigue en la lista multimedia.

El mismo menú, que también aparece al hacer clic con el botón derecho en el panel alrededor de los botones, tiene opciones para todo el panel:

- ‘Tamaño de la cuadrícula’: de 3 × 4 a 8 × 8 botones. Los botones conservan su lugar cuando cambias el tamaño.
- ‘Al hacer clic en un botón que suena’: elige si un clic en un botón en reproducción lo detiene (opción predeterminada), lo reinicia, o lo pausa y lo reanuda.
- ‘Llenar los botones vacíos con archivos multimedia’: coloca en los botones vacíos los archivos multimedia que aún no están en el panel.
- ‘Vaciar todos los botones’: vacía el panel. Tus archivos multimedia se conservan.

!!! note
    El panel de sonidos se guarda en este ordenador, junto a la carpeta multimedia (%AppData%\QuizXpress\SoundBoard.xml), así que seguirá ahí la próxima vez que hagas un show. Cuando eliminas un archivo de la lista multimedia, también se quita de sus botones.
