# Ganar dinero vendiendo entradas

Con las entradas electrónicas, solo los jugadores con un código de entrada válido pueden unirse a tu quiz. Funciona con el mando web de buzzerpad y con la aplicación Smart Buzzer, por ejemplo para ganar dinero con quizzes (en línea).

La venta de las entradas corre de tu cuenta. Varios plugins de tienda web te permiten vender entradas en tu propia tienda web, o puedes usar una plataforma de venta de entradas en línea como <https://www.tickettailor.com/>. QuizXpress solo necesita un archivo de texto sin formato con los códigos de las entradas.

## El archivo de entradas

1. Crea un archivo de texto llamado *tickets.txt* en la misma carpeta que tu quiz. (Si Windows oculta las extensiones de archivo y el archivo acaba llamándose *tickets.txt.txt*, también funciona).
2. Pon una entrada en cada línea. Las mayúsculas y minúsculas no importan.
3. Inicia Quiz Show: envía las entradas al servidor cuando empieza el quiz.

Una línea puede tener hasta tres partes, separadas por una coma, un punto y coma o un espacio:

| Línea | Significado |
|---|---|
| `AG1234F` | Una entrada para un jugador. |
| `AG1234F, 5` | Una entrada que pueden usar 5 jugadores a la vez. |
| `AG1234F, 5, Marketing` | Una entrada para 5 jugadores, que se colocan en el grupo ‘Marketing’. |

Las líneas que empiezan por `//` son comentarios, y las líneas vacías se omiten. Como un espacio también separa las partes, los nombres de grupo del archivo de entradas no pueden contener espacios: una línea con más de tres partes se omite.

Ejemplo:

```
// tickets sold on 12 December
AG1234F
BK5521Q, 2
TEAM01, 6, Marketing
TEAM02, 6, Sales
```

Una entrada solo puede usarla un jugador a la vez (o el número de jugadores indicado en su línea), así que los jugadores no pueden compartir entradas. Un jugador que sale y vuelve a unirse con el mismo teléfono conserva su entrada.

## Grupos a partir de las entradas

Una entrada con grupo coloca al jugador en ese grupo automáticamente, así que no tiene que elegir uno. Esto se usa cuando no has definido grupos en Quiz Setup. Si definiste grupos (consulta [Jugar en grupos](../../setup/setting-up-mobile-keypad-support.md#jugar-en-grupos)), los jugadores eligen ellos mismos su grupo, en la misma ventana en la que introducen su entrada.

## Lo que ven los jugadores

Cuando un jugador toca ‘GO’, el teléfono le pide la entrada: ‘Boleto requerido’, *Este cuestionario requiere un ticket de acceso. Por favor ingrese su boleto:*. Con grupos, la ventana se llama ‘Ticket y equipo’ y también contiene la lista de grupos.

- Una entrada que no está en el archivo da *Este boleto no es válido. Asegúrese de haber ingresado el boleto correcto.* Tras demasiados intentos fallidos, el jugador tiene que esperar antes de volver a intentarlo.
- Una entrada que ya están usando tantos jugadores como se permite da *Este ticket ya está en uso por*, seguido del nombre del jugador y del número de su mando.

También puedes poner la entrada en el enlace al mando web (`ticket=AG1234F`) o mostrar un campo de entrada en la pantalla de inicio de sesión (`tickets=1`). Consulta [Personalizar la imagen del sitio web buzzerpad](branding-the-buzzerpad-website.md#personalizacion-con-parametros-de-url).

La entrada que usó cada jugador aparece en la columna ‘Ticket’ de la [vista Jugadores / equipos](../quizxpress-director/the-teams-view.md) de QuizXpress Director, y también está en los resultados del Analyzer.

## Actualizar las entradas durante el quiz

Puedes añadir entradas mientras se juega el quiz, por ejemplo cuando vendes entradas en el último momento:

1. Guarda la nueva versión de *tickets.txt*.
2. En QuizXpress Director, abre la pestaña Mobile y haz clic en ‘Actualizar los tickets’.

Quiz Show informa: ‘Se han subido *n* tickets al servidor.’
