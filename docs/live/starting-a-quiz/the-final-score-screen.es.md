# La pantalla de puntuación final

Cuando ha terminado la última diapositiva, llega el momento de anunciar los resultados finales. El marcador final que se usa se configura en la [pestaña Marcadores](../../setup/scoreboards-tab.md#marcador-final) de Quiz Setup: la pantalla de puntuación final ‘Clásico’ o el ‘Marcador de revelado’.

## Clásico

Suena un redoble y se muestran uno a uno los tres mejores equipos.

![](../../assets/images/image434.webp){ loading=lazy }

Los botones de la parte inferior de la pantalla te permiten recorrer la lista de puntuaciones: avanzar o retroceder una pantalla, o ir directamente a la primera o a la última pantalla. La flecha giratoria desplaza la lista automáticamente cada pocos segundos. El botón con la cruz cierra QuizXpress Live (o coloca el ratón en la parte superior derecha de la pantalla).

Cuando QuizXpress Director está abierto, estos botones no se muestran. Usa en su lugar los botones de Director, el teclado o el mando a distancia.

| Tecla | Qué hace |
|---|---|
| Espacio | Siguiente: muestra la siguiente pantalla de la lista. |
| AvPág / RePág | Una pantalla adelante o atrás. |
| Inicio / Fin | La primera o la última pantalla. |
| G / I | Las puntuaciones por grupo o las individuales, cuando los jugadores están divididos en grupos. |

Para crear más suspense, marca ‘Mostrar los tres primeros equipos en el orden 3-2-1 pulsando Siguiente en la pantalla de puntuación final’ en la [pestaña Marcadores](../../setup/scoreboards-tab.md#marcador-final) de Quiz Setup (solo disponible para el marcador Clásico):

![](../../assets/images/image435.webp){ width="341" loading=lazy }

Al principio no se muestra ninguna puntuación. Cada pulsación de ‘Siguiente’ en el mando a distancia, de ‘Siguiente’ en Director o de la barra espaciadora revela el tercer puesto, después el segundo, luego el primero y, por último, el resto de la lista.

### Grupos

Cuando los jugadores están divididos en grupos (consulta [Demográfica](the-quiz-screen-voting-everybody-answers.md#demographic)), la pantalla de puntuación final muestra primero las puntuaciones por grupo. Cambia entre las puntuaciones por grupo y las individuales con los dos botones situados más a la izquierda en la parte inferior: el botón con ‘dos cabezas’ muestra las puntuaciones por grupo, y el botón con ‘una persona’/‘dos personas’ alterna entre las puntuaciones individuales y por grupo.

![](../../assets/images/image436.webp){ loading=lazy }

## Marcador de revelado

El Marcador de revelado crea suspense revelando la clasificación puesto a puesto, desde abajo hasta el ganador. Puede desplazarse solo o esperarte en cada puesto, y puede mostrar los tres primeros en un podio a pantalla completa. Estas opciones se configuran en la [pestaña Marcadores](../../setup/scoreboards-tab.md#ajustes-del-marcador-de-revelado) de Quiz Setup.

| Tecla | Qué hace |
|---|---|
| Espacio | Revela el siguiente puesto. |
| Retroceso | Vuelve a empezar la revelación desde el principio. |
| Intro | Reanuda el desplazamiento automático después de haberlo detenido. |

| | |
|---|---|
| ![Marcador de revelado: puestos 6 a 4](../../assets/images/revealing-scoreboard.webp){ loading=lazy } | ![Marcador de revelado: los tres primeros a pantalla completa](../../assets/images/revealing-scoreboard-top3.webp){ loading=lazy } |

Cuando los jugadores están divididos en grupos, el Marcador de revelado muestra primero los totales de los grupos. Los botones ‘Clasificación por grupos’ y ‘Clasificación individual’ de QuizXpress Director cambian entre ambos.

## Terminar o reiniciar automáticamente

En los dos marcadores finales, el quiz puede terminar o reiniciarse solo:

- ‘Reiniciar automáticamente el quiz’ en la [pestaña Avanzado](../../setup/other-settings-the-advanced-tab-page.md#reiniciar-automaticamente-el-quiz) de Quiz Setup reinicia el quiz después del tiempo configurado.
- Las opciones de línea de comandos `-autoexit` (junto con `-autorun`) y `-autorewind` cierran QuizXpress Live o reinician el quiz. Consulta [Opciones de línea de comandos](../command-line-options.md).
