# Personalizar la imagen del sitio web buzzerpad

Hay tres maneras de dar tu propia apariencia al sitio web buzzerpad (el mando web):

1. **Tu propio dominio.** Podemos registrar un dominio para ti y ejecutar en él una versión personalizada del sitio web. Ponte en contacto con nosotros en info@gameshowcrew.com para conocer los detalles y los precios.
2. **Parámetros de URL.** Añades parámetros al enlace del sitio web (consulta la tabla de abajo). Enlázalo desde tu propio sitio web, para que tus jugadores no tengan que lidiar con el enlace largo, u oculta los parámetros con un acortador de enlaces como https://tinyurl.com/.
3. **Un iFrame.** Incrustas el sitio web en un iFrame de tu propia página y pasas los parámetros en el enlace del iFrame. Así también puedes mostrar tu emisión (por ejemplo, de YouTube) en la misma página. Si necesitas más información al respecto, ponte en contacto con nosotros en info@gameshowcrew.com.

La imagen de bienvenida de la personalización de la app en Quiz Setup también se muestra en el mando web, mientras los jugadores esperan la primera pregunta (consulta [Personalización de marca de la aplicación móvil](../../setup/setting-up-mobile-keypad-support.md#personalizacion-de-marca-de-la-aplicacion-movil)). La personalización no está disponible con una licencia QuizXpress Home.

## El código QR

Cuando muestras un código QR en pantalla (pulsa Q en Quiz Show), los jugadores que lo escanean llegan al mando web con el PIN rellenado. Para personalizar también esa página, añade tus parámetros al código QR en QuizXpress Director: en la pestaña Mobile, haz clic en ‘Configuración’ e introduce los parámetros en ‘Configuración del código QR’, en ‘Extensión de la URL (parámetros)’, sin el `?` inicial (por ejemplo `compact=1&themecolor=E46C0A`). ‘URL personalizada (opcional)’ sustituye la dirección del servidor en el código QR, por ejemplo por la dirección de tu propia página o de tu enlace corto. Consulta [La pestaña Mobile](../quizxpress-director/the-mobile-tab.md#configuracion).

## Personalización con parámetros de URL

Estos son los parámetros que acepta el sitio web:

| Nombre | Descripción | Ejemplo |
|---|---|---|
| name | El nombre del jugador. | name=John |
| fname | El nombre del jugador; el campo del nombre no se puede cambiar. | fname=Peter |
| themecolor | El color principal del sitio, en hexadecimal sin `#`. También desactiva la animación pulsante de la pantalla de inicio de sesión. | themecolor=FE5602 |
| logincolor | El color de fondo del cuadro de inicio de sesión, en hexadecimal sin `#`. | logincolor=FFFFFF |
| loginbordercolor | El color del borde del cuadro de inicio de sesión, en hexadecimal sin `#`. | loginbordercolor=E46C0A |
| about | El texto “acerca de” de la pantalla de inicio de sesión. Codifica los espacios y otros caracteres especiales (un espacio es `%20`). | about=About%20QuizXpress |
| abouturl | La dirección web a la que enlaza el texto “acerca de”. También oculta el enlace ‘Instala nuestra app’. | abouturl=https://www.quizxpress.com |
| gotext | El texto del botón GO (codifícalo como el texto “acerca de”). | gotext=ENTER |
| compact | Pasa 1 para una pantalla de inicio de sesión más compacta. | compact=1 |
| logo | La dirección web completa de tu propio logotipo, empezando por `http://` o `https://`. Haz el logotipo de 120 píxeles de alto, con fondo transparente. Cualquier otro valor quita el logotipo. | logo=https://www.quizxpress.com/logo.png |
| pin | El PIN, para que el jugador no tenga que introducirlo. El campo del PIN queda entonces oculto. | pin=12345 |
| ticket | El código de la entrada (consulta [Ganar dinero vendiendo entradas](making-money-by-selling-tickets.md)). | ticket=AG1234F |
| tickets | Pasa 1 para mostrar un campo ‘TICKET’ en la pantalla de inicio de sesión, de modo que los jugadores introduzcan ahí su entrada en lugar de en una ventana emergente después de tocar GO. No se usa junto con *ticket*. | tickets=1 |
| uid | Una identidad de usuario fija como GUID (formato hexadecimal XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX). | uid=aed6373a-db53-499d-9428-a7ad22289272 |
| connect | Pasa 1, junto con *pin* y *fname* (o *name*), para iniciar sesión automáticamente. | pin=12345&fname=Player1&connect=1 |

Por ejemplo:

[https://buzzerpad.eu/?compact=1&logo=https://quizxpress.com/files/quiztime.png&themecolor=E46C0A&about=About%20Quiz%20Time](https://buzzerpad.eu/?compact=1&logo=https://quizxpress.com/files/quiztime.png&themecolor=E46C0A&about=About%20Quiz%20Time)

Tiene este aspecto:

![](../../assets/images/image397.webp){ width="286" loading=lazy }

El logotipo ‘Quiz Time’ se subió al sitio web quizxpress.com para poder usarlo como logotipo personalizado. Guarda tu logotipo en tu propio sitio web.
