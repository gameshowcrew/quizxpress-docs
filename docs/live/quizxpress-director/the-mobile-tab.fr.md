# L’onglet Mobile

L’onglet ‘Mobile’ affiche tous les appareils mobiles actuellement connectés. Il n’apparaît que lorsque les keypads mobiles sont activés dans Quiz Setup (voir [Configurer la prise en charge des keypads mobiles](../../setup/setting-up-mobile-keypad-support.md)).

![](../../assets/images/image455.webp){ loading=lazy }

## Barre d’outils

- **Rafraîchir** – recharger la liste des appareils connectés.
- **Sélectionnez Jingle** – laisser le joueur de l’appareil sélectionné choisir un jingle d’équipe. Sélectionnez exactement un appareil.
- **Envoyer le message** – envoyer un message texte au(x) joueur(s) sélectionné(s).
- **Exclure le joueur** – bloquer le joueur sélectionné pour qu’il ne puisse plus se connecter à la session en cours. Sélectionnez exactement un appareil.
- **Test de latence** – vérifier la qualité de connexion de tous les appareils (voir ci-dessous).
- **Jumeler avec télécommande** – afficher le QR code à scanner avec l’application Mobile Director (la télécommande de l’animateur), pour ajouter cet ordinateur à ceux qu’elle peut piloter. Voir [Application de télécommande – Mobile Director](../using-mobile-keypads/using-the-mobile-apps.md#application-de-telecommande-mobile-director).
- **Mettre à jour les billets** – renvoyer les billets au serveur. N’apparaît que lorsque vous [vendez des billets](../using-mobile-keypads/making-money-by-selling-tickets.md) pour la session.
- **État de la connexion** – un symbole Wi-Fi indique si Quiz Show est connecté au serveur mobile. Si ce n’est pas le cas, le texte à côté indique ‘En cours de connexion...’, ‘Reconnexion...’ ou ‘Déconnecté’.
- **PIN de la Session** – le PIN que les joueurs saisissent pour rejoindre le quiz (en mode serveur).
- **Réglages** – ouvrir la fenêtre ‘Paramètres pour les appareils mobiles’ (voir ci-dessous).
- **Chat** – ‘Ouvrir le chat pour tous’ ou ‘Fermer le chat pour tous’ (voir ci-dessous).
- **Fermer la session** – déconnecter tous les joueurs mobiles et fermer la session mobile. Leurs joueurs sont désactivés et les keypads mobiles restent coupés pour le reste du show. Comme c’est irréversible, Director vous demande de confirmer. Disponible uniquement lorsqu’un système de buzzers matériels est aussi configuré, pour que le show puisse continuer avec celui-ci.

## Test de latence

Le test de latence sert surtout en mode Wi-Fi local, pour vérifier que tous vos joueurs ont une connexion solide avec votre routeur. Il envoie un ping à tous les appareils et mesure le temps nécessaire pour recevoir une réponse. Ce temps est tracé derrière chaque appareil mobile dans un graphique comme celui-ci :

![](../../assets/images/image456.webp){ loading=lazy }

Lorsqu’un appareil est très lent ou déconnecté, le graphique devient rouge et vous pouvez demander au joueur de se rapprocher du point d’accès. Le test s’arrête de lui-même après 30 secondes ; cliquez de nouveau sur ‘Test de latence’ pour l’arrêter plus tôt. Ne lancez pas le test pendant votre quiz : il consomme de la bande passante Wi-Fi et de la capacité du serveur.

## Chat instantané

Pour discuter avec les joueurs, cliquez sur ‘Chat’ et choisissez ‘Ouvrir le chat pour tous’ :

![](../../assets/images/image457.webp){ width="171" loading=lazy }

Les joueurs voient alors un bouton de chat sur leur téléphone.

![](../../assets/images/image458.webp){ width="163" loading=lazy } ![](../../assets/images/image459.webp){ width="166" loading=lazy }

Avec ce bouton, les joueurs envoient des messages à l’animateur. Ils apparaissent dans l’onglet ‘Chat’ de Director, ajouté dès que vous ouvrez le chat ou qu’un joueur envoie un message. Vous voyez les messages par joueur et pouvez répondre à chacun individuellement avec ‘Envoyer’. Faites un clic droit sur un message pour le copier, ou pour copier toute la conversation.

![](../../assets/images/image460.webp){ width="416" loading=lazy }

Choisissez ‘Fermer le chat pour tous’ pour terminer le chat.

!!! note
    Le chat n’est disponible que pour les joueurs du site web buzzerpad (buzzer web), pas dans l’application Smart Buzzer.

## Réglages

Le bouton ‘Réglages’ ouvre la fenêtre ‘Paramètres pour les appareils mobiles’ :

![](../../assets/images/image461.webp){ width="332" loading=lazy }

### Messages

Des messages facultatifs envoyés aux appareils, qui aident les joueurs à comprendre ce qui se passe :

- ‘Envoyer une confirmation à l'appareil mobile lorsque le vote est reçu’ – renvoie à l’appareil chaque réponse reçue, par exemple ‘We received answer D’.
- ‘Envoyer un message lorsque la réponse n'est pas fournie ou n'est pas arrivée à temps’ – n’envoie un avertissement que si aucune réponse n’a été reçue, ou si la réponse n’a pas été traitée à temps (par exemple à cause de la latence du flux vidéo).
- ‘Envoyer un message lorsque des points sont gagnés ou perdus sur des questions ouvertes’
- ‘Montrez l'indicateur bon/mauvais après chaque question’ – l’appareil indique si le joueur a répondu correctement ou non.

### Indicateur de code PIN du jeu

Affichez le PIN du jeu sur l’écran du quiz pendant le quiz : ‘Invisible’, ‘En haut à gauche’, ‘En haut à droite’, ‘En bas à gauche’ ou ‘En bas à droite’. Cochez ‘Afficher l'adresse du serveur’ pour y ajouter l’adresse du site web des buzzers. L’indicateur ne sert pas en mode Wi-Fi, puisqu’aucun PIN n’y est utilisé. Il se présente ainsi :

![](../../assets/images/image462.webp){ width="310" loading=lazy }

### Paramètres de l’appareil mobile

- ‘Son muet’ – les keypads ne jouent aucun son.
- ‘Utiliser une disposition de clavier simple’ – le site web buzzerpad n’affiche qu’un keypad à 7 boutons (mode hérité).
- ‘Afficher les images’ – affiche aussi les images des diapositives sur les téléphones. Avec ‘Qualité d'image’, vous choisissez leur taille : ‘Par défaut’, ‘Moyenne’ ou ‘Basse’. Moyenne et Basse envoient des images plus petites, qui arrivent donc plus vite sur un réseau Wi-Fi chargé.

### Paramètres d’affichage du code QR

Choisissez vers quoi pointe le QR code sur l’écran du quiz : ‘Afficher l'URL du serveur’ (le buzzer web, tel que défini dans Quiz Setup) ou ‘Afficher le lien vers les magasins d'applications mobiles’ (l’application Smart Buzzer dans les boutiques d’applications iOS et Android).

- ‘URL personnalisée (facultatif)’ – une autre adresse à afficher dans le QR code et l’indicateur de PIN, à la place de l’adresse du serveur.
- ‘Extension d'URL’ – des paramètres supplémentaires ajoutés à l’URL du buzzer web, qui permettent de personnaliser le keypad web. Voir [Personnaliser le site web buzzerpad](../using-mobile-keypads/branding-the-buzzerpad-website.md).

### Server delay

Cette section est repliée tant qu’aucun délai n’est défini ; cliquez sur son titre pour l’ouvrir.

Le curseur (de 0 à 20 secondes) retarde toutes les commandes envoyées aux appareils mobiles, pour les synchroniser avec votre flux de diffusion. Laissez-le à 0 si vous ne diffusez pas en streaming. Par exemple, si la latence de votre flux YouTube est d’environ 3 secondes, réglez le délai sur 3 secondes : lorsque le compte à rebours démarre dans le flux YouTube des joueurs, il démarre aussi sur leur appareil. Sans ce délai, le compte à rebours de l’appareil démarrerait 3 secondes avant celui de YouTube, ce qui prête à confusion.

Lorsque ‘Prolonger le temps de réponse de … secondes’ est coché, le système continue d’accepter les réponses après la fin du compte à rebours, pendant la durée réglée avec le curseur. Cela compense la latence du flux : avec un délai de 5 secondes, les joueurs à l’autre bout du flux voient encore l’horloge tourner pendant 5 secondes alors qu’elle est déjà arrêtée dans le studio, et leurs réponses pendant ces 5 dernières secondes comptent toujours.

## Modifier la plage d’appareils mobiles pendant le quiz

Imaginons que vous ayez lancé un quiz en ligne pour 20 joueurs au maximum (plage d’appareils ‘1-20’), et que 10 minutes après le début de votre introduction, 15 autres joueurs veuillent participer. Inutile de redémarrer le quiz et de faire réinscrire tout le monde avec un nouveau PIN : vous pouvez modifier la plage d’appareils mobiles pendant que le quiz est en cours.

Dans l’onglet Mobile, cliquez sur ‘Réglages’, puis sur ‘Modifier la plage d'appareils’, et saisissez la ‘Nouvelle plage’ (par exemple ‘1-200’ ou ‘80,90-100’). Cliquez sur ‘Modifier maintenant’.

![](../../assets/images/image463.webp){ loading=lazy }

Director vérifie la nouvelle plage, demande une confirmation, puis met à jour le serveur. Il refuse une plage comptant plus d’appareils que votre licence ne le permet, ainsi qu’une plage qui chevauche celle de vos buzzers matériels. Lorsque vous réduisez la plage, par exemple de ‘1-50’ à ‘1-20’, Director liste les identifiants des appareils qui seront retirés : ces joueurs sont déconnectés et désactivés.

La nouvelle plage est conservée lorsque vous reprenez le quiz à partir d’un instantané, avec le même PIN.
