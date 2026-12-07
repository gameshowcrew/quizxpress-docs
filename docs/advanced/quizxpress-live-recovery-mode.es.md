# Modo de recuperación de QuizXpress Live

Para evitar la pérdida de datos o tener que reiniciar el quiz en caso de fallo del sistema, QuizXpress Live dispone de un mecanismo de recuperación integrado. Después de cada pregunta completada, el sistema guarda todo su estado interno en el disco en un archivo de instantánea, incluyendo las puntuaciones, los datos de asignación de pulsadores, la pregunta actual, etc.

El archivo de instantánea se elimina si la aplicación finaliza *con normalidad*. Si el sistema finaliza *de forma anómala* por algún motivo, el archivo permanece y se detecta la próxima vez que se inicia QuizXpress Live. Entonces le mostrará una pregunta:

![Cuadro de diálogo de recuperación de la instantánea](../assets/images/snapshot-recovery-dialog.webp){ width="410" loading=lazy }

Cuando responde ‘Yes’, el sistema vuelve a cargar la instantánea y usted puede continuar donde lo dejó. Si responde ‘No’, el sistema se inicia con normalidad y la instantánea se elimina. ‘Cancel’ cierra QuizXpress Live y conserva la instantánea, de modo que puede decidirlo más tarde. Si el quiz utiliza mandos móviles, la pregunta muestra también el PIN y el servidor de la sesión que se continuará. Así, pase lo que pase, no tiene que molestar a su público repitiendo parte del quiz.

!!! note

    este modo de recuperación no está activo cuando inicia el quiz desde QuizXpress Studio en modo de prueba. Cuando ejecute el quiz ante un público real, se recomienda por tanto iniciarlo haciendo doble clic en el archivo .qx, iniciando Quiz Show.exe y seleccionando un archivo manualmente, o iniciando el quiz con ‘Run Production’ desde QuizXpress Studio.

## Continuar en otro ordenador con una memoria USB

La instantánea se guarda en el ordenador que ejecuta el quiz, lo que no sirve de nada si es ese ordenador el que se avería. Por eso, QuizXpress Live también puede mantener una copia de la instantánea en una memoria USB. Si el ordenador falla, pase la memoria a un segundo ordenador y continúe allí el quiz, con las puntuaciones tal como estaban.

### Preparar la memoria USB

1. Cree una carpeta llamada ‘QuizXpress’ en la raíz de una memoria USB (por ejemplo, ‘E:\QuizXpress’).
2. Conecte la memoria al ordenador que ejecuta el quiz y déjela conectada durante el espectáculo.

Eso es todo: no hay que activar ningún ajuste. Cada vez que QuizXpress Live guarda una instantánea, también la copia en esta carpeta. Incluso puede conectar la memoria con el quiz en marcha; la copia se hace entonces en la siguiente pregunta. Para comprobar que funciona, mire en la carpeta después de la primera pregunta: debe contener un archivo con el nombre de su quiz que termina en ‘.qxsnapshot’.

!!! note
    Utilice una memoria USB normal. Windows suele tratar los discos duros y SSD externos como unidades fijas, y QuizXpress Live las omite. Conecte una sola memoria con una carpeta ‘QuizXpress’.

### Preparar el segundo ordenador

Haga esto antes del evento:

- Instale la misma versión de QuizXpress y asegúrese de que esté [activada](../installation/licensing.md).
- Copie en él el archivo del quiz. Debe ser una copia exacta con **exactamente el mismo nombre de archivo**, porque la instantánea se busca por el nombre del quiz. Si su quiz utiliza sonidos o vídeos vinculados, cópielos también, o utilice un [quiz empaquetado](../studio/other-functionality/packing-and-unpacking-a-quiz.md) en ambos ordenadores.
- Transfiera sus ajustes con los botones Export e Import de [QuizXpress Setup](../setup/index.md).

En la memoria USB solo se guarda la instantánea, no el quiz en sí. Por supuesto, puede poner una copia del quiz en la misma memoria.

### Cuando falla el ordenador

1. Retire la memoria USB del ordenador averiado y conéctela al segundo ordenador. Si utiliza pulsadores o mandos con un receptor, traslade también el receptor.
2. Inicie el quiz en el segundo ordenador haciendo doble clic en el archivo .qx o con ‘Run Production’ en QuizXpress Studio.
3. QuizXpress Live encuentra la instantánea en la memoria y le pregunta si desea continuar desde la ejecución anterior. Responda ‘Yes’.

El quiz continúa en la pregunta en la que se detuvo. Deje la memoria conectada: ahora es el segundo ordenador el que mantiene actualizada la instantánea.

!!! warning
    No responda ‘No’ por error: eso elimina la instantánea de la memoria USB.

### Jugadores con mandos móviles

Los jugadores con teléfono o tableta no tienen que hacer nada. El segundo ordenador continúa la misma sesión en el servidor: el PIN sigue siendo el mismo, los teléfonos siguen conectados y cada uno conserva su puntuación. Para que funcione:

- El segundo ordenador debe estar conectado a Internet, con los mandos móviles habilitados y el servidor Wi-Fi local desactivado en QuizXpress Setup. La dirección del servidor y el rango de números de dispositivo se toman de la instantánea.
- La licencia del segundo ordenador debe permitir el mismo número de mandos móviles.
- El quiz debe haberse iniciado hace menos de cuatro horas.
- Deje cerrado el quiz en el ordenador averiado. Si continúa allí la ejecución anterior, ese ordenador le quita la sesión al segundo.

!!! note
    Con el servidor Wi-Fi local, la sesión se pierde junto con el ordenador en el que se ejecutaba, por lo que los jugadores tienen que volver a unirse. Lo mismo ocurre si no se cumple alguna de las condiciones anteriores: el quiz recibe entonces un PIN nuevo. Las puntuaciones pertenecen a los números de mando, que se reparten de nuevo en el orden en que se unen los jugadores, por lo que un jugador puede acabar con la puntuación de otra persona. Antes de dejar que los jugadores se unan, abra la [vista Teams](../live/quizxpress-director/the-teams-view.md) en QuizXpress Director y haga una foto de los nombres y las puntuaciones. Después, corrija las puntuaciones con ‘Edit Scores’ donde sea necesario.

Los mandos y pulsadores físicos conservan su propio número, por lo que sus puntuaciones siempre son correctas.

### Después del espectáculo

Cuando el quiz termina con normalidad, la instantánea también se elimina de la memoria USB. El ordenador averiado puede conservar su propia instantánea: si la próxima vez que inicie este quiz en él le pregunta si desea continuar la ejecución anterior, responda ‘No’. Las instantáneas del ordenador caducan a los cuatro días. Una instantánea en una memoria USB no caduca, así que elimine los archivos ‘.qxsnapshot’ antiguos de la memoria antes de su próximo evento.
