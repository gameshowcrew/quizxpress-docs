# La vista Jugadores / equipos

La pestaña ‘Jugadores / equipos’ ofrece una visión general de todos los jugadores/equipos activos en el sistema. Ves su nombre, el grupo (opcional) al que pertenecen, el mando asignado, la puntuación, la última respuesta, el tiempo total empleado en responder y si un jugador está habilitado. Los jugadores se clasifican por puntuación; si las puntuaciones son iguales, decide el tiempo total empleado en todas las preguntas. Haz clic en el encabezado de una columna para ordenar por esa columna.

![](../../assets/images/image443.webp){ width="592" loading=lazy }

Dos columnas solo aparecen cuando se usan:

- **Avatar**: la foto de perfil que un jugador eligió en un pulsador móvil o web. Señala una foto para verla más grande, con un botón ‘Rechazar el avatar’ debajo.
- **Ticket**: el ticket de cada jugador, cuando [vendes tickets](../using-mobile-keypads/making-money-by-selling-tickets.md) para la sesión.

## Encontrar a un jugador

Con muchos jugadores, usa los campos de búsqueda encima de la lista: ‘Buscar jugadores…’ filtra por el nombre y ‘Buscar grupos…’ por el grupo. Escribe parte del texto; da igual que uses mayúsculas o minúsculas. Para tener más control, escribe una expresión regular entre barras: por ejemplo, `/^[^0-9]*$/` encuentra nombres sin número. Mientras hay un filtro activo, la barra muestra cuántos jugadores se ven, por ejemplo ‘3 de 20’. Pulsa Esc o haz clic en el botón de borrar para volver a mostrar todos los jugadores.

## Barra de herramientas

- **Actualizar**: vuelve a cargar la lista.
- **Deshabilitar** / **Habilitar**: deshabilita o habilita el jugador o jugadores seleccionados. Un jugador deshabilitado no puede responder, pero sigue apareciendo en las vistas de puntuaciones.
- **Deshabilitar los demás**: deshabilita a todos los demás jugadores, para que solo puedan responder los seleccionados.
- **Editar equipo**: edita el jugador seleccionado en la ventana ‘Editar los datos del jugador/equipo’ (ver más abajo). Hacer doble clic en un jugador hace lo mismo. Con varios jugadores seleccionados, abre ‘Editar los datos de varios jugadores/equipos’ (ver más abajo).
- **Añadir equipo**: añade un nuevo jugador/equipo durante el quiz, en la misma ventana. Resulta útil cuando se incorpora un jugador nuevo con el show del quiz ya en marcha. Si el mando está fuera del intervalo de la configuración actual del receptor (por ejemplo, el mando 105 cuando tu configuración de mandos es ‘1-100’), Director ofrece ampliar el intervalo; el receptor se reinicia entonces.
- **Eliminar equipo**: elimina el jugador/equipo seleccionado. A diferencia de deshabilitar, esto quita al jugador de forma definitiva: ya no aparece en las vistas de puntuaciones.
- **Deshacer la última pregunta**: deshace los cambios de puntuación de la última pregunta, por ejemplo cuando el quiz contiene un error.
- **Editar puntuaciones**: edita las puntuaciones de todos los jugadores en una tabla:

    ![](../../assets/images/image446.webp){ width="229" loading=lazy }

- **Restablecer puntuaciones**: pone a 0 todas las puntuaciones y el tiempo total empleado.
- **Importar puntuaciones**: importa los jugadores, sus puntuaciones y, opcionalmente, sus mandos de una sesión anterior. Solo está disponible en la pantalla de bienvenida. Después de la importación, se omite la pantalla de registro de mandos.
- **Mostrar el cartón de bingo**: durante una ronda de Bingo, muestra el cartón de Bingo del jugador seleccionado. Las casillas jugadas se marcan en verde; no puedes ver qué casillas ha marcado el jugador.

    ![](../../assets/images/image445.webp){ width="201" loading=lazy }

## Editar un jugador

La ventana ‘Editar los datos del jugador/equipo’ tiene el ‘Nombre’, el ‘Grupo’, el ‘Teclado’ y la ‘Puntuación’ del jugador, los números de ‘Dispositivo Galaxy’ y ‘Marcador’ (solo disponibles cuando los dispositivos Galaxy o los marcadores inalámbricos están activados) y las ‘Notas’ (las notas introducidas para el equipo en Quiz Setup). El mando de un jugador móvil no se puede cambiar.

![](../../assets/images/image444.webp){ width="355" loading=lazy }

## Editar varios jugadores a la vez

Selecciona varios jugadores con Mayús+clic y/o Ctrl+clic y luego haz clic en ‘Editar equipo’ para abrir ‘Editar los datos de varios jugadores/equipos’:

![](../../assets/images/image447.webp){ width="478" loading=lazy }

Introduce un nombre de grupo (o selecciona un grupo existente de la lista) para poner a los jugadores seleccionados en un grupo, o rellena ‘Puntos que añadir’ para sumar o restar puntos a todos ellos.

## Menú contextual

Haz clic con el botón derecho en un jugador para ver estos comandos:

- **Habilitar**, **Deshabilitar**, **Deshabilitar los demás**, **Habilitar todo** (habilita a todos los jugadores).
- **Editar**, **Eliminar**.
- **Añadir puntos** / **Restar puntos**: cada uno con un submenú de valores predefinidos (1, 2, 5, 10, 25, 50, 100), útil para actividades fuera del quiz. Después de usar un valor, también se ofrece directamente en la parte superior del menú (por ejemplo ‘Añadir 5 puntos’), como acceso directo.
- **Añadir puntos & animar** / **Restar puntos & animar**: lo mismo, con una gran marca de verificación verde o una gran cruz roja en el centro de la pantalla del quiz.
- **Votar**: mientras una pregunta de opción múltiple está en cuenta atrás, introduce una respuesta para el jugador, por ejemplo para hacer pruebas.
- **¡Pulsa!**, **Pulsación & correcta**, **Pulsación & incorrecta**: mientras una pregunta abierta (de pulsación más rápida) está en cuenta atrás, deja que el jugador pulse y, opcionalmente, valora la respuesta en el acto.
- **Broma amable de la IA** / **Broma mordaz de la IA**: si te apetece divertirte, deja que la IA se burle públicamente de un jugador después de que haya dado una respuesta incorrecta, con suavidad o con toda la mala uva de la que es capaz una IA. La broma tiene en cuenta la pregunta, el nombre del jugador y la respuesta incorrecta, y se lee en voz alta con una voz generada por IA.
- **Rechazar el avatar**: quita la foto de perfil del jugador. El jugador puede elegir una nueva.
- **Bloquear el avatar**: quita la foto de perfil e ignora las nuevas de este jugador.

!!! note
    La broma de la IA requiere 5 créditos de IA (disponibles en nuestra tienda) y una conexión a Internet que funcione.
