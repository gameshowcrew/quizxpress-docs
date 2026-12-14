# Resultados de Analyzer – la pestaña Analyzer

Durante cada quiz y al final, QuizXpress Live guarda los resultados (jugadores, respuestas y puntuaciones) en un archivo de resultados, que abres con [Analyzer](../analyzer/index.md). En la pestaña Analyzer eliges dónde se guarda ese archivo y qué información adicional contiene.

![La pestaña Analyzer de Quiz Setup](../assets/images/setup-analyzer-tab.webp){ width="605" loading=lazy }

**Ubicación alternativa del archivo de salida** – la carpeta donde se guardan los archivos de resultados. Haz clic en ‘Examinar’ para elegir una carpeta; solo puedes elegir una carpeta en la que tengas permiso de escritura. ‘Predeterminado’ vuelve a la carpeta estándar, `%APPDATA%\QuizXpress\Scores`. Si la carpeta elegida no existe en este ordenador (por ejemplo, después de importar la configuración de otro ordenador), el campo se vuelve rojo y QuizXpress usa la carpeta estándar.

**Prefijo del archivo de salida** – texto que se pone delante del nombre de cada archivo de resultados. El nombre se compone del prefijo, el nombre del quiz y la fecha y la hora, así que un prefijo como ‘PubQuiz-’ o el nombre de un local permite distinguir fácilmente los archivos.

**Metadatos de Analyzer** – tres campos libres, de ‘Campo 1’ a ‘Campo 3’, que se guardan en cada archivo de resultados. Úsalos para información que las puntuaciones no dicen, por ejemplo el evento, el lugar o el cliente.

**Incluir la geolocalización (dónde se jugó el quiz)** – guarda la ubicación del ordenador en el archivo de resultados. Para ello se necesitan los servicios de ubicación de Windows: si están desactivados, Quiz Setup te lo indica al marcar la opción.
