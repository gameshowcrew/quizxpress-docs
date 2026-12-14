# Personnaliser l'apparence du site web buzzerpad

Il existe trois façons de donner votre propre style au site web buzzerpad (le keypad web) :

1. **Votre propre domaine.** Nous pouvons enregistrer un nom de domaine pour vous et y héberger une version du site à votre image. Contactez-nous à info@gameshowcrew.com pour les détails et les tarifs.
2. **Paramètres d'URL.** Vous ajoutez des paramètres au lien vers le site (voir le tableau ci-dessous). Faites un lien vers celui-ci depuis votre propre site web, pour que vos joueurs n'aient pas à manipuler le long lien, ou masquez les paramètres avec un raccourcisseur de liens tel que https://tinyurl.com/.
3. **Un iFrame.** Vous intégrez le site dans un iFrame sur votre propre page et transmettez les paramètres dans le lien de l'iFrame. Cela vous permet aussi d'afficher votre flux de diffusion (par exemple YouTube) sur la même page. Si vous avez besoin de plus d'informations à ce sujet, contactez-nous à info@gameshowcrew.com.

L'image d'accueil définie avec ‘App Design’ dans Quiz Setup s'affiche aussi sur le keypad web, pendant que les joueurs attendent la première question (voir [Personnaliser l'image de marque de l'application mobile](../../setup/setting-up-mobile-keypad-support.md#personnaliser-limage-de-marque-de-lapplication-mobile)). L'image de marque n'est pas disponible avec une licence QuizXpress Home.

## Le QR code

Lorsque vous affichez un QR code à l'écran (appuyez sur Q dans Quiz Show), les joueurs qui le scannent arrivent sur le keypad web avec le code PIN déjà renseigné. Pour personnaliser aussi cette page, ajoutez vos paramètres au QR code dans QuizXpress Director : dans l'onglet Mobile, cliquez sur ‘Réglages’ et saisissez les paramètres sous ‘Paramètres d'affichage du code QR’ à ‘Extension d'URL’, sans le `?` initial (par exemple `compact=1&themecolor=E46C0A`). ‘URL personnalisée (facultatif)’ remplace l'adresse du serveur dans le QR code, par exemple par l'adresse de votre propre page ou d'un lien court. Voir [L’onglet Mobile](../quizxpress-director/the-mobile-tab.md#reglages).

## Personnaliser avec des paramètres d'URL

Voici les paramètres acceptés par le site :

| Nom | Description | Exemple |
|---|---|---|
| name | Le nom du joueur. | name=John |
| fname | Le nom du joueur ; le champ du nom ne peut pas être modifié. | fname=Peter |
| themecolor | La couleur principale du site, en hexadécimal sans `#`. Désactive aussi l'animation pulsée de l'écran de connexion. | themecolor=FE5602 |
| logincolor | La couleur de fond de la zone de connexion, en hexadécimal sans `#`. | logincolor=FFFFFF |
| loginbordercolor | La couleur de bordure de la zone de connexion, en hexadécimal sans `#`. | loginbordercolor=E46C0A |
| about | Le texte « à propos » de l'écran de connexion. Encodez les espaces et autres caractères spéciaux (une espace s'écrit `%20`). | about=About%20QuizXpress |
| abouturl | L'adresse web vers laquelle pointe le texte « à propos ». Masque aussi le lien ‘Installez notre appli’. | abouturl=https://www.quizxpress.com |
| gotext | Le texte du bouton GO (à encoder comme le texte « à propos »). | gotext=ENTER |
| compact | Passez 1 pour un écran de connexion plus compact. | compact=1 |
| logo | L'adresse web complète de votre propre logo, commençant par `http://` ou `https://`. Le logo doit faire 120 pixels de haut, avec un fond transparent. Toute autre valeur supprime le logo. | logo=https://www.quizxpress.com/logo.png |
| pin | Le code PIN, pour que le joueur n'ait pas à le saisir. Le champ du code PIN est alors masqué. | pin=12345 |
| ticket | Le code du billet (voir [Gagner de l'argent en vendant des billets](making-money-by-selling-tickets.md)). | ticket=AG1234F |
| tickets | Passez 1 pour afficher un champ ‘TICKET’ sur l'écran de connexion, afin que les joueurs y saisissent leur billet plutôt que dans une fenêtre après avoir appuyé sur GO. Ne s'utilise pas avec *ticket*. | tickets=1 |
| uid | Une identité d'utilisateur fixe sous forme de GUID (format hexadécimal XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX). | uid=aed6373a-db53-499d-9428-a7ad22289272 |
| connect | Passez 1, avec *pin* et *fname* (ou *name*), pour se connecter automatiquement. | pin=12345&fname=Player1&connect=1 |

Par exemple :

[https://buzzerpad.eu/?compact=1&logo=https://quizxpress.com/files/quiztime.png&themecolor=E46C0A&about=About%20Quiz%20Time](https://buzzerpad.eu/?compact=1&logo=https://quizxpress.com/files/quiztime.png&themecolor=E46C0A&about=About%20Quiz%20Time)

Le rendu est le suivant :

![](../../assets/images/image397.webp){ width="286" loading=lazy }

Le logo « Quiz Time » a été téléversé sur le site quizxpress.com pour pouvoir servir de logo personnalisé. Hébergez votre logo sur votre propre site web.
