# Modo de recuperación de QuizXpress Live

Para evitar la pérdida de datos o tener que reiniciar el quiz en caso de fallo del sistema, QuizXpress Live dispone de un mecanismo de recuperación integrado. Después de cada pregunta completada, el sistema guarda todo su estado interno en el disco en un archivo de instantánea, incluyendo las puntuaciones, los datos de asignación de pulsadores, la pregunta actual, etc.

El archivo de instantánea se elimina si la aplicación finaliza *con normalidad*. Si el sistema finaliza *de forma anómala* por algún motivo, el archivo permanece y se detecta la próxima vez que se inicia QuizXpress Live. Entonces te hace una pregunta:

![Cuadro de diálogo de recuperación de la instantánea](../assets/images/snapshot-recovery-dialog.webp){ width="410" loading=lazy }

Si respondes ‘Sí’, el sistema vuelve a cargar la instantánea y puedes continuar donde lo dejaste. Si respondes ‘No’, el sistema se inicia con normalidad y elimina la instantánea. ‘Cancelar’ cierra QuizXpress Live y conserva la instantánea, de modo que aún puedes decidirlo más tarde. Si el quiz usa mandos móviles, la pregunta muestra también el PIN y el servidor de la sesión que se continuará. Así, pase lo que pase, no tienes que molestar a tu público repitiendo parte del quiz.

!!! note
    El modo de recuperación no está activo cuando pruebas tu quiz desde QuizXpress Studio (‘Test’ o ‘Probar la pregunta actual’): una ejecución de prueba no escribe ninguna instantánea. Ante un público real, inicia el quiz con ‘Ejecutar en producción’ en QuizXpress Studio, haciendo doble clic en el archivo .qx, o iniciando QuizXpress Live y seleccionando el archivo.

## Sin la pregunta

Dos [opciones de línea de comandos](../live/command-line-options.md) cambian este comportamiento:

- `-nosnapshot` no escribe ninguna instantánea ni busca una, así que la pregunta nunca aparece.
- `-suppressdialogs` no hace la pregunta e inicia el quiz desde el principio.

Una skin personalizada también puede responder la pregunta por ti, con el ajuste `load-snapshot` de su elemento `behaviour`: `Prompt` hace la pregunta (el valor predeterminado), `Restore` continúa siempre desde la instantánea y `Discard` empieza siempre desde el principio y elimina la instantánea. Por ejemplo:

```xml
<behaviour load-snapshot="Restore" />
```

Consulta [Skinning](skinning/index.md) para saber cómo crear una skin personalizada.

## Continuar en otro ordenador con una memoria USB

La instantánea se guarda en el ordenador que ejecuta el quiz, lo que no sirve de nada si es ese ordenador el que se avería. Por eso, QuizXpress Live también puede mantener una copia de la instantánea en una memoria USB. Si el ordenador falla, pasas la memoria a un segundo ordenador y continúas allí el quiz, con las puntuaciones tal como estaban.

### Preparar la memoria USB

1. Crea una carpeta llamada ‘QuizXpress’ en la raíz de una memoria USB (por ejemplo, ‘E:\QuizXpress’).
2. Conecta la memoria al ordenador que ejecuta el quiz y déjala conectada durante el show.

Eso es todo: no hay que activar ningún ajuste. Cada vez que QuizXpress Live guarda una instantánea, también la copia en esta carpeta. Incluso puedes conectar la memoria con el quiz en marcha; la copia se hace entonces en la siguiente pregunta. Para comprobar que funciona, mira en la carpeta después de la primera pregunta: debe contener un archivo con el nombre de tu quiz que termina en ‘.qxsnapshot’.

!!! note
    Usa una memoria USB normal. Windows suele tratar los discos duros y SSD externos como unidades fijas, y QuizXpress Live las omite. Conecta una sola memoria con una carpeta ‘QuizXpress’.

### Preparar el segundo ordenador

Haz esto antes del evento:

- Instala la misma versión de QuizXpress y asegúrate de que esté [activada](../installation/licensing.md).
- Copia en él el archivo del quiz. Debe ser una copia exacta con **exactamente el mismo nombre de archivo**, porque la instantánea se busca por el nombre del quiz. Si tu quiz usa sonidos o vídeos vinculados, cópialos también, o usa un [quiz empaquetado](../studio/other-functionality/packing-and-unpacking-a-quiz.md) en ambos ordenadores.
- Transfiere tus ajustes con los botones ‘Exportar’ e ‘Importar’ de [QuizXpress Setup](../setup/index.md).

En la memoria USB solo se guarda la instantánea, no el quiz en sí. Por supuesto, puedes poner una copia del quiz en la misma memoria.

### Cuando falla el ordenador

1. Retira la memoria USB del ordenador averiado y conéctala al segundo ordenador. Si usas pulsadores o mandos con un receptor, traslada también el receptor.
2. Inicia el quiz en el segundo ordenador haciendo doble clic en el archivo .qx o con ‘Ejecutar en producción’ en QuizXpress Studio.
3. QuizXpress Live encuentra la instantánea en la memoria y te pregunta si quieres continuar desde la ejecución anterior. Responde ‘Sí’.

El quiz continúa en la pregunta en la que se detuvo. Deja la memoria conectada: ahora es el segundo ordenador el que mantiene actualizada la instantánea.

!!! warning
    No respondas ‘No’ por error: eso elimina la instantánea de la memoria USB.

### Jugadores con mandos móviles

Los jugadores con teléfono o tableta no tienen que hacer nada. El segundo ordenador continúa la misma sesión en el servidor: el PIN sigue siendo el mismo, los teléfonos siguen conectados y cada uno conserva su puntuación. Para que funcione:

- El segundo ordenador debe estar conectado a internet, con los mandos móviles habilitados y el servidor Wi-Fi local desactivado en QuizXpress Setup. La dirección del servidor y el rango de números de dispositivo se toman de la instantánea.
- La licencia del segundo ordenador debe permitir el mismo número de mandos móviles.
- El quiz debe haberse iniciado hace menos de cuatro horas.
- Deja cerrado el quiz en el ordenador averiado. Si continúas allí la ejecución anterior, ese ordenador le quita la sesión al segundo.

!!! note
    Con el servidor Wi-Fi local, la sesión se pierde junto con el ordenador en el que se ejecutaba, así que los jugadores tienen que volver a unirse. Lo mismo ocurre si no se cumple alguna de las condiciones anteriores: el quiz recibe entonces un PIN nuevo. Las puntuaciones pertenecen a los números de mando, que se reparten de nuevo en el orden en que se unen los jugadores, por lo que un jugador puede acabar con la puntuación de otra persona. Antes de dejar que los jugadores se unan, abre la [vista Jugadores / equipos](../live/quizxpress-director/the-teams-view.md) en QuizXpress Director y haz una foto de los nombres y las puntuaciones. Después, corrige las puntuaciones con ‘Editar puntuaciones’ donde haga falta.

Los mandos y pulsadores físicos conservan su propio número, así que sus puntuaciones siempre son correctas.

### Después del show

Cuando el quiz termina con normalidad, la instantánea también se elimina de la memoria USB. El ordenador averiado puede conservar su propia instantánea: si la próxima vez que inicies este quiz en él te pregunta si quieres continuar la ejecución anterior, responde ‘No’. Las instantáneas del ordenador caducan a los cuatro días. Una instantánea en una memoria USB no caduca, así que elimina los archivos ‘.qxsnapshot’ antiguos de la memoria antes de tu próximo evento.
