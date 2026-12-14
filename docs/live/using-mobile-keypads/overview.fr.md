# Présentation

Avec QuizXpress Mobile, les joueurs utilisent leur propre téléphone ou tablette comme keypad. Ils rejoignent un quiz en se rendant sur notre site web buzzerpad (connexion internet requise) et en saisissant le code PIN affiché à l'écran.

Les joueurs peuvent aussi jouer sans connexion internet. Ils utilisent alors l'application QuizXpress Smart Buzzer, disponible pour iOS et Android. Un routeur Wi-Fi est branché à l'ordinateur et tous les joueurs y connectent leur téléphone. Une fois le quiz démarré, les joueurs appuient sur ‘Join local Wifi game’ dans l'application Smart Buzzer. L'application peut aussi rejoindre un quiz via internet avec un code PIN.

## Configurations possibles

| Scénario | Les joueurs utilisent | Internet requis | Routeur Wi-Fi requis | Appareil mobile requis | Application mobile requise |
|---|---|---|---|---|---|
| 1 | Keypads sans fil à radiofréquence (RF) | Non | Non | Non | Non |
| 2 | Navigateur web sur buzzerpad.com | Oui | Non | Oui | Non |
| 3 | Application Smart Buzzer sur Wi-Fi local | Non | Oui | Oui | Oui |
| 4 | Application Smart Buzzer sur buzzerpad.com avec un code PIN | Oui | Non | Oui | Oui |

Chaque scénario a ses avantages et ses inconvénients ; le meilleur choix dépend de votre situation.

| Scénario | Avantages | Inconvénients |
|---|---|---|
| 1 Keypads RF sans fil | Aucune dépendance vis-à-vis d'internet, du Wi-Fi ou des téléphones des joueurs. Simple à utiliser pour les joueurs. | Saisie limitée (uniquement A à F et fastest finger). Vous devez distribuer les keypads puis les récupérer. |
| 2 Navigateur sur buzzerpad.com | Les joueurs n'ont pas besoin d'installer d'application. Convient aux grands groupes de joueurs (jusqu'à 2000). | Une connexion internet est requise. |
| 3 Application sur Wi-Fi local | Communication rapide à faible latence. Types de saisie étendus. | Un routeur Wi-Fi standard ne prend en charge que de petits groupes d'environ 50 joueurs. S'il n'y a ni internet ni données mobiles sur place, les joueurs doivent télécharger l'application à l'avance. |
| 4 Application via internet | Convient aux grands groupes. Types de saisie étendus. Aucune configuration Wi-Fi locale nécessaire. | Une connexion internet est requise. |

## Ce que les joueurs voient sur leur téléphone

Le keypad mobile (le site web buzzerpad comme l'application Smart Buzzer) affiche la question complète sur le téléphone, y compris les images et les effets d'image. En plus du choix multiple, il prend en charge des types de questions qui nécessitent un téléphone :

- Questions numériques, par exemple pour demander le résultat d'une formule ou une année historique.
- Questions à texte libre, avec une ou plusieurs réponses.
- Questions sur la première lettre (A à Z).
- Questions d'association (relier les éléments de deux listes) et questions hotspot (toucher la bonne zone d'une image), nouveautés de la version 8.6.
- Questions d'ordre et questions à plusieurs bonnes réponses : les joueurs ordonnent ou sélectionnent d'abord les réponses sur leur appareil, puis envoient le résultat en une seule fois.
- Votes des questions à mise, des sondages du public et des mini-jeux, sous forme de choix multiple.
- Trivia Feud, avec plusieurs champs de saisie.
- Cartes de Bingo, avec un bouton pour réclamer le Bingo (voir [Manche de Bingo](../../studio/slide-and-game-formats/bingo-round.md)).
- Bandeaux de texte et images plein écran entre les questions.

Autres fonctionnalités du keypad mobile :

- Points bonus de rapidité pour les trois joueurs les plus rapides à répondre correctement. Vous pouvez aussi limiter le nombre de fois qu'un même joueur peut gagner des points bonus (‘Max. par joueur’ dans la fenêtre du bouton ‘Prime de Vitesse’, voir [Question](../../studio/slide-and-game-formats/question.md)).
- Un retour après chaque question (juste ou faux, points gagnés), le graphique des réponses lorsque vous l'affichez à l'écran, les scores intermédiaires (avec des groupes, aussi les scores des groupes) et les scores finaux, révélés par étapes.
- Mode headless : vous présentez le quiz sans écran central et les joueurs jouent entièrement sur leur téléphone. Le mode headless n'est pas possible en combinaison avec des keypads ou buzzers physiques : configurez uniquement des appareils mobiles.
- Contrôle à distance du quiz avec l'application QuizXpress Director pour iOS et Android, voir [Application de télécommande – Mobile Director](using-the-mobile-apps.md#application-de-telecommande-mobile-director).

Sur le keypad web, les joueurs peuvent aussi ajouter une photo de profil, jouer des jokers et discuter avec l'animateur. Voir [Utiliser le keypad mobile web](using-the-web-based-mobile-keypad.md).

L'application Smart Buzzer ajoute :

- La possibilité de rejoindre un quiz sur un réseau Wi-Fi local, sans internet.
- Votre propre image de marque : dans Quiz Setup, ‘App Design’ définit un logo de pied de page, une image d'accueil (affichée pendant que les joueurs attendent la première question) et une image de fond derrière les questions. Le keypad web affiche aussi l'image d'accueil. L'image de marque n'est pas disponible avec une licence QuizXpress Home. Voir [Personnaliser l'image de marque de l'application mobile](../../setup/setting-up-mobile-keypad-support.md#personnaliser-limage-de-marque-de-lapplication-mobile).
- Des jingles d'équipe choisis par les joueurs. Si vous avez défini un dossier de jingles (voir [Configurer les sons – l'onglet Sounds](../../setup/configuring-sounds-the-sounds-tab-page.md)), les joueurs voient la liste de tous les fragments sonores qu'il contient et chacun choisit un jingle. Quiz Show le joue :
    - avec les points bonus : le jingle du joueur qui a été le premier à donner la bonne réponse, lorsque l'écran des points bonus s'affiche ;
    - sur une question fastest finger : le jingle du joueur qui a appuyé en premier, pendant que son nom apparaît à l'écran ;
    - avec les scores intermédiaires : le jingle du joueur classé premier, lorsque le classement s'affiche.

## Exemples

- Un DJ présente un quiz dans un pub local sans couverture 4G. Les clients téléchargent l'application une seule fois et se connectent à un routeur Wi-Fi local pour jouer. Le pub n'a pas de téléviseur, le DJ utilise donc le mode headless. L'application affiche le logo et les images du DJ, définis avec ‘App Design’.
- Une société événementielle présente un quiz devant un large public. Elle ne veut pas que le public installe une application ; les participants rejoignent donc le quiz sur buzzerpad.com avec un code PIN. Le quiz est présenté sur un immense écran avec des vidéos, du son et des images.
- Une société événementielle diffuse un quiz sur internet pour des milliers de joueurs, avec un code PIN en mode serveur. Les joueurs ont acheté un billet à l'avance ; le billet est vérifié lorsqu'un joueur rejoint la partie (voir [Gagner de l'argent en vendant des billets](making-money-by-selling-tickets.md)).
