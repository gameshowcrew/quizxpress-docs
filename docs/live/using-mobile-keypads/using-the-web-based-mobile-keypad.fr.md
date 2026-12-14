# Utiliser le keypad mobile web

Le keypad web est destiné aux quiz où vous disposez d'internet et ne voulez pas que vos joueurs installent l'application Smart Buzzer. Les joueurs rejoignent le quiz avec n'importe quel navigateur web sur leur téléphone ou leur tablette.

## Rejoindre un quiz

1. Dans Quiz Setup, vous avez choisi le serveur (‘Configurer le proxy/serveur’ dans l'onglet Mobile), par exemple https://www.buzzerpad.com. Voir [Choisir le serveur](setting-up-the-system.md#choisir-le-serveur).
2. Au démarrage du quiz, Quiz Show affiche à l'écran l'adresse du serveur et un code PIN à 5 chiffres.
3. Les joueurs se rendent à cette adresse, saisissent le code PIN à ‘CODE PIN DU JEU’ et leur nom à ‘NOM’, puis appuient sur ‘GO’.

Les joueurs peuvent aussi scanner un QR code au lieu de taper l'adresse. Appuyez sur Q dans Quiz Show, cliquez sur ‘Afficher le code QR’ dans QuizXpress Director, ou choisissez ‘Afficher/masquer le code QR’ dans le menu contextuel (clic droit) de l'écran du quiz. Le QR code ouvre le site buzzerpad avec le code PIN déjà renseigné : le champ du code PIN est masqué et les joueurs n'ont plus qu'à saisir leur nom.

![](../../assets/images/image356.webp){ loading=lazy }

Le contenu du QR code se règle dans les paramètres mobiles de QuizXpress Director (onglet Mobile, ‘Réglages’), sous ‘Paramètres d'affichage du code QR’ : ‘Afficher l'URL du serveur’ affiche le code du keypad web et ‘Afficher le lien vers les magasins d'applications mobiles’ un code qui mène à l'application Smart Buzzer. ‘URL personnalisée (facultatif)’ remplace l'adresse du serveur, par exemple par votre propre lien court, et ‘Extension d'URL’ ajoute des paramètres pour personnaliser l'apparence du keypad web (voir [Personnaliser l'apparence du site web buzzerpad](branding-the-buzzerpad-website.md)).

Sur un téléphone, l'écran de connexion comporte aussi un lien ‘Installez notre appli’, qui ouvre l'application Smart Buzzer dans l'App Store ou Google Play.

Le keypad web utilise la langue du navigateur : anglais, néerlandais, français, allemand, italien, espagnol, portugais, coréen, letton, polonais, russe ou turc. Pour les autres langues, il s'affiche en anglais.

### Photo de profil

Sur buzzerpad.com, buzzerpad.eu et buzzerpad.au, l'écran de connexion comporte un bouton rond pour une photo de profil. En appuyant dessus, le joueur peut choisir ‘Sélectionner’ (une photo du téléphone), ‘Prendre une photo’ (avec l'appareil photo, si le téléphone en a un) et ‘Effacer’. La photo n'est envoyée au quiz que si vous avez coché ‘Autoriser les photos de profil’ dans Quiz Setup. Quiz Show l'affiche alors sur les tableaux de scores, dans le panneau fastest finger et sur l'écran des bonus. Si la photo est refusée, le joueur voit ‘Votre photo de profil a été rejetée.’ Les sites personnalisés sur leur propre domaine n'ont pas ce bouton.

### Formulaire de collecte de données

Si vous avez configuré des champs de collecte de données dans Quiz Setup (voir [Collecte de données avec des champs personnalisés](../../setup/setting-up-mobile-keypad-support.md#collecte-de-donnees-avec-des-champs-personnalises)), les joueurs reçoivent un formulaire juste après avoir rejoint le quiz. Les champs peuvent contenir un texte, un nombre, une date, une adresse e-mail, un numéro de téléphone ou un interrupteur oui/non. Les champs obligatoires sont marqués d'un *. Les joueurs cochent une case pour consentir à la collecte de leurs données ; s'ils envoient le formulaire sans la cocher, il leur est d'abord demandé de donner leur consentement. ‘PASSER’ n'apparaît que si aucun champ n'est obligatoire. Le formulaire ne s'affiche qu'une fois par quiz : un joueur qui rejoint à nouveau le quiz avec le même code PIN ne le revoit pas, et le navigateur mémorise les réponses pour le quiz suivant.

### Choisir un groupe

Si vous avez défini des groupes dans Quiz Setup (voir [Jouer en groupes](../../setup/setting-up-mobile-keypad-support.md#jouer-en-groupes)), les joueurs voient ‘Veuillez sélectionner votre équipe’ après avoir appuyé sur ‘GO’ et choisissent leur groupe dans la liste. Dans un quiz avec billets, ils saisissent le billet dans la même fenêtre, ‘Billet et équipe’. Le groupe s'affiche après le nom du joueur en haut du keypad.

### Billets

Dans un quiz avec billets, les joueurs voient ‘Billet requis’ après avoir appuyé sur ‘GO’ et saisissent leur code de billet. Voir [Gagner de l'argent en vendant des billets](making-money-by-selling-tickets.md).

## Jouer

En haut à droite du keypad, les joueurs voient le numéro de leur keypad et, en dessous, le code PIN du quiz.

Quelques écrans du keypad web :

| ![](../../assets/images/image357.webp){ width="142" loading=lazy } | ![](../../assets/images/image358.webp){ width="141" loading=lazy } | ![](../../assets/images/image359.webp){ width="141" loading=lazy } |
|---|---|---|
| Écran de connexion | Keypad web simple | Question numérique |
| ![](../../assets/images/image360.webp){ width="161" loading=lazy } | ![](../../assets/images/image361.webp){ width="159" loading=lazy } | ![](../../assets/images/image362.webp){ width="158" loading=lazy } |
| Promotion | Question d'ordre | Question image |
| ![](../../assets/images/image363.webp){ width="163" loading=lazy } | ![](../../assets/images/image364.webp){ width="158" loading=lazy } | ![](../../assets/images/image365.webp){ width="154" loading=lazy } |
| Effet d'image | Question texte avec image | Question à choix multiples avec images |

Le keypad web a aussi des écrans pour :

- **Les questions d'association** : les joueurs touchent un élément dans une colonne puis l'élément correspondant dans l'autre ; une ligne relie la paire. ‘SOUMETTRE’ est activé dès que chaque élément a une correspondance, ‘DÉGAGER’ permet de recommencer.
- **Les questions hotspot** : les joueurs touchent la zone sur l'image, puis ‘SOUMETTRE’.
- **Le Bingo** : la carte de Bingo du joueur, sur laquelle il marque les numéros tirés, avec un bouton ‘BINGO!’ pour réclamer. Si l'animateur le demande, les joueurs confirment d'abord leur réclamation. Voir [Manche de Bingo](../../studio/slide-and-game-formats/bingo-round.md).
- **Thumbs up/thumbs down** : lorsque l'animateur demande aux autres joueurs de juger une réponse fastest finger, ils votent ‘Ouais’ ou ‘Non’ (voir [Thumbs Up/Thumbs Down](using-the-mobile-apps.md#thumbs-upthumbs-down)).
- **Les promotions** : les images que vous envoyez depuis l'onglet Lecteur Media de QuizXpress Director avec ‘Afficher sur mobile’ (voir [Promotions](using-the-mobile-apps.md#promotions)), et l'image d'accueil de l'[App Design](../../setup/setting-up-mobile-keypad-support.md#personnaliser-limage-de-marque-de-lapplication-mobile) pendant que les joueurs attendent la première question.
- **Le graphique des réponses** : lorsque vous affichez à l'écran le graphique des réponses, les téléphones l'affichent aussi.
- **Les scores** : les scores intermédiaires et les scores finaux, révélés par étapes.

### Jokers

Si le quiz comporte des jokers (voir [Jokers](../../studio/other-functionality/jokers.md)), un bouton joker apparaît en bas à droite de l'écran de la question. Les joueurs appuient dessus et choisissent le joker à jouer.

### Discussion

Lorsque vous ouvrez une discussion depuis l'onglet Mobile de QuizXpress Director, un bouton de discussion apparaît sur les téléphones des joueurs, pour qu'ils puissent vous envoyer des messages. Voir [Discussion instantanée](../quizxpress-director/the-mobile-tab.md#chat-instantane).

## Quitter le quiz et revenir

Le navigateur mémorise le code PIN, le nom et un identifiant d'utilisateur. Un joueur qui ferme la page, ou dont le téléphone perd la connexion, revient sur le même keypad avec le même score en rouvrant le site et en appuyant sur ‘GO’. Le bouton Retour du navigateur demande d'abord ‘Quitter le quiz ?’, pour rappeler au joueur qu'il peut revenir à tout moment.

Cela ne fonctionne que si le navigateur peut stocker des données. L'écran de connexion avertit que la navigation privée n'est pas prise en charge : dans ce mode, les données sont effacées à la fermeture du navigateur et le joueur risque de perdre ses points.

Lorsque la connexion est lente, le keypad affiche ‘Connexion lente détectée. Si vous êtes en Wi-Fi, veuillez vous rapprocher de votre routeur.’

!!! note
    Nous proposons aussi d'héberger le keypad web sur votre propre domaine, aux couleurs de votre entreprise. Contactez-nous pour plus d'informations.
