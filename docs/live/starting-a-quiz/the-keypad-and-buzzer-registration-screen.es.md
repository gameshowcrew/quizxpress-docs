# La pantalla de registro de mandos y pulsadores

La pantalla de registro averigua qué mandos o pulsadores participan en el quiz. Cada jugador pulsa una tecla para registrarse, así QuizXpress Live sabe cuántos jugadores hay. Necesita ese número para terminar una pregunta en cuanto todos han respondido.

Hay tres versiones de la pantalla de registro:

- La cuadrícula, para hasta 150 mandos.
- El contador, para más de 150 mandos.
- El carrusel de asignación de pulsadores Sony.

Los jugadores con un teléfono o una tableta quedan registrados al unirse; si tienen foto de perfil, se muestra en su casilla.

## La cuadrícula: hasta 150 mandos

Cada mando tiene su propio número, que QuizXpress Live usa para identificar al jugador (por ejemplo, mando 1: Equipo 1). Cuando hay hasta 150 mandos configurados en la [pestaña Buzzers](../../setup/configuring-your-hardware-the-buzzers-tab-page.md) de Quiz Setup, se muestra una cuadrícula con todos los números de mando.

Cuando se pulsa una tecla en un mando, aparece una marca de verificación en la cuadrícula, en su número.

El botón de la parte inferior de la pantalla inicia el quiz. Las capturas muestran la pantalla antes de que nadie se haya registrado y después de que todos se hayan registrado.

| ![](../../assets/images/image404.webp){ loading=lazy } | ![](../../assets/images/image405.webp){ loading=lazy } |
|---|---|

## El contador: más de 150 mandos

Con más de 150 mandos, una cuadrícula resulta difícil de leer. Por eso QuizXpress Live muestra en su lugar un contador con el número de mandos registrados. El botón de la parte inferior de la pantalla inicia el quiz.

## Pantalla de asignación de pulsadores Sony

Un pulsador Sony no tiene número propio, así que los nombres de equipo que introduces en Quiz Setup no se pueden vincular de antemano a un pulsador. La pantalla de asignación lo resuelve: muestra los nombres de los equipos uno a uno en un carrusel y, cuando un equipo ve su nombre al frente, pulsa su pulsador para registrarse.

![](../../assets/images/image403.webp){ width="605" loading=lazy }

En la parte inferior hay dos botones: la flecha redonda restablece la asignación para que empiece de nuevo, y el botón de la derecha inicia el quiz.

Con ‘Equipos anónimos’ marcado en la [pestaña Equipos](../../setup/setting-up-teams-the-teams-tab-page.md) de Quiz Setup, los pulsadores Sony usan la cuadrícula o el contador.

## Teclas

| Tecla | Qué hace |
|---|---|
| Espacio, Intro, B o AvPág | Inicia el quiz. |
| Esc o F5 | Restablece el registro, para que todos puedan registrarse de nuevo. |
| F1 | Registra de una vez todos los mandos configurados en Quiz Setup, útil para hacer pruebas. |

## Cuando se salta la pantalla de registro

La pantalla de registro no se muestra:

- si está marcado ‘Registrar automáticamente todos los teclados configurados y omitir la pantalla de registro’ en la [pestaña Avanzado](../../setup/other-settings-the-advanced-tab-page.md#registrar-automaticamente-todos-los-teclados-configurados-y-omitir-la-pantalla-de-registro) de Quiz Setup;
- con los sistemas de pulsadores ‘Teclado’ y ‘Puerto del juego’, que tienen una asignación fija;
- en modo headless y con un skin en papel.

En estos casos, todos los mandos configurados se registran automáticamente.
