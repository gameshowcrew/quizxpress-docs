# Utiliser les applications mobiles QuizXpress

QuizXpress Mobile propose deux applications, toutes deux disponibles pour Android et iOS :

- **QuizXpress Smart Buzzer**, l'application des joueurs. Avant votre premier quiz, demandez à vos joueurs d'installer l'application gratuite depuis la boutique d'applications de leur téléphone : il leur suffit de rechercher *QuizXpress Smart Buzzer*, de l'installer, et le tour est joué.
- **QuizXpress Director**, l'application de l'animateur. Elle vous permet de contrôler le quiz (afficher la question suivante, révéler la réponse, afficher les scores intermédiaires ou des graphiques), de gérer les équipes (modifier les scores ou les noms d'équipe), de lancer des mini-jeux, de jouer des sons depuis un sound pad, et bien plus.

![](../../assets/images/image366.webp){ width="226" loading=lazy }

## Application QuizXpress Smart Buzzer

Au démarrage de l'application, les joueurs saisissent leur nom et choisissent comment rejoindre la partie :

![](../../assets/images/image367.webp){ width="177" loading=lazy }

- ‘Join game with PIN’ : pour un quiz via internet. Les joueurs saisissent le code PIN que Quiz Show affiche à l'écran.
- ‘Join local Wifi game’ : pour un quiz sur un réseau Wi-Fi local (voir [Mode Wi-Fi autonome](setting-up-the-system.md#mode-wi-fi-autonome)). Le bouton est activé dès que le téléphone trouve le quiz en cours sur le réseau Wi-Fi auquel il est connecté.
- ‘Join by QR scan’ : les joueurs scannent le QR code que Quiz Show affiche à l'écran.

Une fois que les joueurs ont rejoint la partie, l'application affiche l'image d'accueil de votre image de marque (voir [Personnaliser l'image de marque de l'application mobile](../../setup/setting-up-mobile-keypad-support.md#personnaliser-limage-de-marque-de-lapplication-mobile)).

Si vous avez défini un dossier de jingles dans Quiz Setup, les joueurs voient la liste de tous les fragments sonores qu'il contient et chacun choisit un jingle. Quiz Show le joue :

- avec les points bonus : le jingle du joueur qui a été le premier à donner la bonne réponse, lorsque l'écran des points bonus s'affiche ;
- sur une question fastest finger : le jingle du joueur qui a appuyé en premier, pendant que son nom apparaît à l'écran ;
- avec les scores intermédiaires : le jingle du joueur classé premier, lorsque le classement s'affiche.

!!! note
    En tant qu'animateur, vous pouvez à tout moment laisser un joueur choisir un jingle avec ‘Sélectionnez Jingle’ dans l'onglet Mobile de QuizXpress Director.

### Types de questions

Le Smart Buzzer prend en charge toute une série de types de questions :

| ![](../../assets/images/image368.webp){ width="96" loading=lazy } | ![](../../assets/images/image369.webp){ width="96" loading=lazy } | ![](../../assets/images/image370.webp){ width="96" loading=lazy } | ![](../../assets/images/image371.webp){ width="96" loading=lazy } | ![](../../assets/images/image372.webp){ width="95" loading=lazy } |
|---|---|---|---|---|
| Fastest finger | Choix multiple : normal, d'ordre, à plusieurs réponses, éliminatoire | Première lettre | Texte libre | Numérique |
| ![](../../assets/images/image373.webp){ width="98" loading=lazy } | ![](../../assets/images/image374.webp){ width="99" loading=lazy } | ![](../../assets/images/image375.webp){ width="100" loading=lazy } | ![](../../assets/images/image376.webp){ width="100" loading=lazy } | ![](../../assets/images/image377.webp){ width="98" loading=lazy } |
| Choix multiple avec image | Choix multiple avec effet d'image | Fastest finger avec image | Choix multiple avec réponses en images : normal, d'ordre, à plusieurs réponses | Numérique ou première lettre avec image |

L'écran ‘Première lettre’ montre les éléments d'un écran de question :

- En haut à gauche, le numéro du keypad du joueur.
- En haut à droite, le nom du joueur.
- La barre supérieure, avec le numéro de la question (par exemple la première question sur 21), un trophée avec le nombre de points à gagner (approximatif ; si les points diminuent avec le temps, ce nombre baisse) et une horloge qui décompte les secondes restantes. Pendant les 5 dernières secondes, l'horloge clignote.
- En dessous, la grille de lettres pour répondre à la question.

L'application permet aussi de jouer au Bingo : Bingo normal et Trivia Bingo à partir de la version 1.6 de l'application, motifs de Bingo personnalisés à partir de la version 1.8. Voir [Manche de Bingo](../../studio/slide-and-game-formats/bingo-round.md).

### Retour et scores

Après chaque question, le Smart Buzzer indique si le joueur a eu juste ou faux, et s'il a gagné des points bonus :

| ![](../../assets/images/image378.webp){ width="109" loading=lazy } | ![](../../assets/images/image381.webp){ width="109" loading=lazy } | ![](../../assets/images/image382.webp){ width="109" loading=lazy } |
|---|---|---|
| Réponse correcte | Animation des points bonus | Points bonus gagnés |

Sur une question fastest finger avec un nombre limité de tentatives, le téléphone d'un joueur qui a épuisé ses tentatives devient gris après la dernière mauvaise réponse. Lorsque plus personne ne peut buzzer, la question se termine aussi sur les téléphones.

Les scores s'affichent aussi sur le téléphone. Les scores finaux arrivent en deux ou trois étapes : d'abord une annonce, puis la place du joueur dans le top 3 (s'il en fait partie), et enfin son propre score et son rang.

| ![](../../assets/images/image383.webp){ width="136" loading=lazy } | ![](../../assets/images/image384.webp){ width="137" loading=lazy } | ![](../../assets/images/image385.webp){ width="137" loading=lazy } | ![](../../assets/images/image386.webp){ width="137" loading=lazy } |
|---|---|---|---|
| Scores intermédiaires | Annonce des scores finaux | Place dans le top 3 | Score, rang et top 3 |

### Application ou keypad web

Les joueurs ont besoin de l'application pour jouer sur un Wi-Fi local, et seule l'application leur permet de choisir un jingle. Pour un quiz via internet, le keypad web sur buzzerpad fonctionne tout aussi bien, sans rien installer (voir [Utiliser le keypad mobile web](using-the-web-based-mobile-keypad.md)). Demandez aux joueurs qui utilisent l'application d'installer la dernière version depuis la boutique d'applications.

## Promotions

L'application Smart Buzzer comme le keypad web peuvent afficher des images « promotionnelles » pendant le quiz ou pendant une pause. Vous les envoyez depuis l'onglet Lecteur Media de QuizXpress Director (voir [L’onglet Lecteur Media](../quizxpress-director/the-media-player-tab.md)). Ajoutez d'abord votre image à la liste des médias, puis sélectionnez-la et cliquez sur ‘Afficher sur mobile’ dans la barre d'outils.

![](../../assets/images/image387.webp){ width="526" loading=lazy }

## Thumbs Up/Thumbs Down

Dans ce mode de jeu, les joueurs gagnent des points supplémentaires en jugeant la réponse orale d'un autre joueur à une question ouverte. Il est conçu pour les situations où vous pouvez parler directement avec les joueurs (donc pas pour un quiz diffusé en streaming). Le déroulement est le suivant :

1. Une question fastest finger est présentée aux joueurs. Un buzzer apparaît sur tous les téléphones.
2. Un joueur pense connaître la réponse et buzze ; tous les autres sont bloqués.
3. Sur l'écran Director ou dans l'application Director, une fenêtre de jugement apparaît avec les boutons ‘Wrong’, ‘Poll’ et ‘Right’.

    ![](../../assets/images/image388.webp){ width="145" loading=lazy }

4. Vous écoutez la réponse du joueur. Vous pouvez la juger tout de suite, ou appuyer sur ‘Poll’ pour laisser les autres joueurs voter selon qu'*eux* pensent que la réponse est juste.
5. Sur les téléphones des autres joueurs, un sondage Thumbs Up/Thumbs Down apparaît pendant 10 secondes (sur le keypad web avec les boutons ‘Ouais’ et ‘Non’). Les joueurs votent, ou s'abstiennent, auquel cas ils ne peuvent pas perdre de points.
6. Vous jugez la réponse avec ‘Right’ ou ‘Wrong’. Le joueur qui a buzzé gagne ou perd des points (selon les paramètres de la question). Les autres joueurs gagnent ou perdent 50 % des points de la question, selon qu'ils ont bien jugé la réponse ou non.

Ainsi, tous les joueurs restent impliqués dans une manche fastest finger : pas seulement le joueur le plus rapide, tout le monde peut gagner des points.

## Application de télécommande – Mobile Director

Pour contrôler le quiz depuis votre tablette ou votre téléphone, utilisez l'application QuizXpress Director pour iOS et Android.

### Enregistrer votre ordinateur

Vous enregistrez une seule fois chaque ordinateur que vous voulez contrôler :

1. Dans l'application, appuyez sur le bouton jaune « plus » en bas à droite. Un lecteur de QR code s'ouvre.
2. Scannez le QR code de l'ordinateur. Vous le trouvez dans Quiz Setup, dans l'onglet Mobile sous ‘Hôte mobile distant’ (voir [Section Mobile host remote](../../setup/setting-up-mobile-keypad-support.md#section-mobile-host-remote)), et pendant le quiz dans QuizXpress Director, avec ‘Jumeler avec télécommande’ dans l'onglet Mobile.
3. L'ordinateur apparaît dans la liste de l'application avec son ‘Nom de la localisation’ défini dans Quiz Setup (par défaut le nom de l'ordinateur).

‘Nouveau code’ dans Quiz Setup remplace le QR code. Chaque application qui avait enregistré l'ancien code doit alors scanner le nouveau.

Après avoir démarré un quiz, appuyez sur l'ordinateur dans la liste : l'application se connecte à la session du quiz.

!!! note
    Le serveur sélectionné dans l'application doit être le même que celui sélectionné dans Quiz Setup. Appuyez sur le bouton de menu ![](../../assets/images/image390.webp){ .inline-icon width="23" } en haut à gauche de l'application, appuyez sur ‘Settings’ et vérifiez ‘Mobile server to connect to’. Pour savoir comment choisir le serveur (ou le Wi-Fi local) dans Quiz Setup, voir [Choisir le serveur](setting-up-the-system.md#choisir-le-serveur).

| Mobile server to connect to | Serveur dans Quiz Setup |
|---|---|
| Central US | https://www.buzzerpad.com |
| Western Europe | https://www.buzzerpad.eu |
| Central Australia | https://www.buzzerpad.au |
| Local Wi-Fi | Sur le Wi-Fi local (sans serveur) |

### Les onglets de l'application

Une fois connectée au quiz en cours, l'application Director comporte 5 onglets :

| ![](../../assets/images/image391.webp){ width="103" loading=lazy } | ![](../../assets/images/image392.webp){ width="114" loading=lazy } | ![](../../assets/images/image393.webp){ width="113" loading=lazy } | ![](../../assets/images/image394.webp){ width="116" loading=lazy } | ![](../../assets/images/image395.webp){ width="115" loading=lazy } |
|---|---|---|---|---|
| Télécommande | Démarrer, arrêter et contrôler les mini-jeux | Naviguer dans les questions du quiz | Joueurs et scores | Sound Pad pour jouer des effets sonores |

### Télécommande

L'onglet de télécommande contrôle le quiz. Il comporte les boutons suivants :

- **Leaderboard** : affiche le classement actuel. Les 22 premiers s'affichent d'abord ; Up et Down font défiler les scores. Les boutons E, R et T affichent les écrans de score étendus (voir [Écrans de contrôle des scores](../starting-a-quiz/the-leaderboard.md#score-control-screens)).
- **Response Grid** : affiche une grille indiquant, pour chaque joueur, s'il a répondu juste ou faux à la question à choix multiples en cours, ou s'il n'a pas répondu.
- **Chart** : affiche un graphique avec le nombre de votes pour chaque réponse.
- **Round Scores** : affiche les scores de la manche en cours.
- **Round Winners** : affiche le vainqueur de chaque manche.
- **Pause/Resume** : met en pause ou reprend le compte à rebours.
- **Stop** : termine la question en cours pendant que l'horloge est en pause.
- **Up/Down** : fait défiler le classement lorsqu'il y a plus de 22 joueurs.
- **Next** : passe à la diapositive suivante, à l'étape suivante d'un mini-jeu ou à l'action de fin de question suivante (voir [Actions de fin de question](../../setup/end-of-question-actions.md)).
- **Right/Wrong** : juge la réponse orale à une question fastest finger.
- **Volume** : modifie le volume de lecture de Quiz Show.

!!! note
    Les boutons E, R et T et le réglage du volume sont disponibles dans l'application Android.

Lorsque vous connectez l'application à Quiz Center, vous pouvez filtrer la liste des quiz.

### Mini-jeux

L'onglet des mini-jeux lance des mini-jeux à la volée. Sélectionnez un mini-jeu et appuyez sur le bouton. Avancez dans le mini-jeu avec le bouton fléché.

### Questions

L'onglet des questions affiche toutes les questions avec leurs bonnes réponses, leurs notes et une vignette de la diapositive. Les diapositives déjà visitées sont en jaune ; la question en cours est en vert. Sur une diapositive Trivia Feud, l'application affiche aussi les réponses du sondage.

La barre d'outils du bas comporte les boutons suivants :

- **Pause** : met en pause et reprend le compte à rebours.
- **Stop** : termine une question pendant que le minuteur est en pause.
- **Chart** : affiche un graphique des réponses de la question en cours.
- **Leaderboard** : affiche les scores intermédiaires actuels.
- **Current/List** : bascule entre les détails de la question en cours et la liste de toutes les questions.
- **Next** (flèche) : passe à la diapositive suivante.

Après chaque question « tout le monde répond », l'application affiche le nombre de joueurs ayant répondu correctement (en vert), incorrectement (en rouge) et pas du tout (en bleu).

![](../../assets/images/image396.webp){ width="189" loading=lazy }

### Joueurs

L'onglet des joueurs affiche tous les joueurs et leurs scores. Les boutons en haut :

- Actualiser la page.
- Modifier un joueur : nom, score, numéro de keypad (pour un keypad physique).
- Ajouter un joueur : nom, score, numéro de keypad (pour un keypad physique).
- Désactiver un joueur.
- Supprimer un joueur.

### Sound Pad

L'onglet Sound Pad joue jusqu'à 12 effets sonores différents dans Quiz Show. Les effets sonores proviennent d'un dossier que vous définissez dans Quiz Setup (voir [Configurer les sons – l'onglet Sounds](../../setup/configuring-sounds-the-sounds-tab-page.md)).
