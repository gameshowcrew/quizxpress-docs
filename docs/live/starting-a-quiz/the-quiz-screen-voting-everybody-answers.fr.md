# L’écran du quiz

Après la vidéo du compte à rebours, l’écran du quiz apparaît et les diapositives de votre quiz sont jouées. Cette page décrit ce qui se passe à l’écran pour les différents types de diapositives, en commençant par une question de vote, à laquelle tout le monde répond.

## Vote (tout le monde répond)

L’« Information Panel » en haut de l’écran affiche :

1. Le compte à rebours. Il décompte à partir du temps défini pour la question dans QuizXpress Studio. Sous le minuteur, vous voyez la position de la question dans le quiz, sous la forme numéro de la question/nombre total de questions.
2. Les joueurs qui ont répondu. Il affiche d’abord une grille de carrés, un par keypad, pour une vue d’ensemble. Lorsqu’il ne reste que quelques keypads, il affiche leurs numéros, et lorsqu’il en reste encore moins, les noms des joueurs définis dans Quiz Setup, pour que vous voyiez qui doit encore répondre.
3. Le nombre de joueurs qui ont répondu.
4. Le nombre de points pour une bonne réponse. Les points peuvent diminuer avec le temps, selon les paramètres de la diapositive dans Studio.

![](../../assets/images/image407.webp){ loading=lazy }

Lorsque tous les joueurs ont répondu, ou que le temps est écoulé, le système évalue toutes les réponses et ajoute ou retire des points. Un graphique en haut de l’écran affiche :

| | |
|---|---|
| ![](../../assets/images/image408.webp){ width="368" loading=lazy } | Le nombre de joueurs qui ont répondu correctement, qui ont répondu incorrectement et qui n’ont pas répondu du tout. |

Avec les buzzers Sony, une question de vote fonctionne un peu différemment. Au lieu d’un compteur en haut de l’écran, un panneau avec le nom et l’avatar de chaque équipe apparaît au moment où elle répond. Lorsque tout le monde a appuyé sur son buzzer, ou que le compte à rebours a atteint zéro, QuizXpress Live affiche toutes les réponses choisies, les évalue et affiche les scores totaux de toutes les équipes :

| ![](../../assets/images/image409.webp){ width="160" loading=lazy } | ![](../../assets/images/image410.webp){ width="166" loading=lazy } | | ![](../../assets/images/image411.webp){ width="155" loading=lazy } |
|---|---|---|---|
| ![](../../assets/images/image412.webp){ loading=lazy } | | ![](../../assets/images/image413.webp){ loading=lazy } | ![](../../assets/images/image414.webp){ loading=lazy } |

L’affichage de chaque vote à l’écran (avec moins de 20 joueurs) se règle avec ‘Montrer les actions pendant le vote (moins de 20 joueurs)’ dans l’[onglet Advanced](../../setup/other-settings-the-advanced-tab-page.md) de Quiz Setup.

## Ce que vous voyez sur chaque diapositive

- **Animations d’entrée.** Lorsque la question et les réponses ont une [animation d’entrée](../../studio/other-functionality/entrance-animations.md), elle est jouée après la transition de la diapositive. Le compte à rebours démarre quand tout est à l’écran, sauf si l’option ‘Compte à rebours pendant l’animation’ de la diapositive est activée. Le premier appui sur Espace (ou ‘Suivant’) affiche immédiatement la diapositive complète ; l’appui suivant fait avancer comme d’habitude. Pour jouer toutes les diapositives sans ces animations, décochez ‘Animations des diapositives’ dans le menu qui s’ouvre par un clic droit sur les boutons de commande de [QuizXpress Director](../quizxpress-director/index.md).
- **Les GIF animés** d’une diapositive sont joués pendant le compte à rebours.
- **Les quiz bilingues** affichent les deux langues côte à côte, ou une seule, selon le réglage ‘Langue affichée’ de la section ‘Bilingue’ de l’[onglet Screens](../../setup/customizing-the-look-the-screens-tab-page.md) de Quiz Setup. L’option de ligne de commande `-language` remplace ce réglage (voir [Options de ligne de commande](../command-line-options.md)).
- **Photos de profil.** Les joueurs sur téléphone ou tablette qui ont une photo de profil apparaissent avec elle dans le panneau fastest-finger, l’écran de bonus et les tableaux des scores.
- **Connexion mobile.** Lorsque la connexion au serveur de keypads mobiles est perdue, un petit avis avec une icône de chargement apparaît en bas à droite pendant que QuizXpress Live se reconnecte.

## Fastest finger / élimination { #fastest-finger }

Avec une question fastest-finger, seul le premier joueur qui appuie sur son buzzer peut répondre. Une mauvaise réponse coûte des points, et le compte à rebours continue :

- Avec ‘Elimination avec une mauvaise réponse’ activé (le réglage habituel), le joueur qui a mal répondu ne peut plus répondre à cette question, et les autres joueurs ont la possibilité de buzzer. Lorsque plus personne ne peut buzzer, la question se termine.
- Sans élimination, le joueur peut buzzer à nouveau, autant de fois que le permet l’option ‘Tentatives de réponses’ de la diapositive. Lorsque chaque joueur a utilisé toutes ses tentatives, la question se termine et la bonne réponse est affichée.
- Avec ‘Continuez après bonne réponse’, la question continue après une bonne réponse, et les autres peuvent encore buzzer. La bonne réponse n’est affichée qu’à la fin de la question.

Ces paramètres sont décrits dans [Propriétés avancées des diapositives](../../studio/advanced-slide-properties.md).

Une barre en bas de l’écran affiche le nom et l’avatar du joueur qui a appuyé le premier, la réponse donnée et les points gagnés ou perdus. Une grande coche verte signifie que la réponse était correcte.

L’Information Panel en haut de l’écran affiche, dans des cases séparées, les joueurs qui ont buzzé et l’heure à laquelle ils ont appuyé, de gauche à droite en commençant par le plus rapide. Il affiche aussi les points à gagner, qui peuvent diminuer avec le temps. Il n’y a pas de compteur des joueurs ayant répondu, car cela ne s’applique pas à une question fastest-finger.

| ![](../../assets/images/image415.webp){ loading=lazy } | ![](../../assets/images/image416.webp){ loading=lazy } |
|---|---|

### Évaluation automatique ou manuelle { #automatic-or-manual-judging }

Lorsque ‘Evaluer automatiquement’ est activé pour une question à choix multiples dans QuizXpress Studio, QuizXpress Live évalue la réponse dès qu’un joueur appuie sur un bouton à choix multiples de son buzzer. Les joueurs répondent alors avec les boutons A-B-C-D.

Lorsque ‘Evaluer automatiquement’ est désactivé, les joueurs buzzent avec le gros bouton et donnent leur réponse à voix haute, et vous l’évaluez avec le clavier (Y ou N), la télécommande ou QuizXpress Director (voir [Contrôler le quiz](../controlling-the-quiz.md)). Les buzzers sans boutons à choix multiples, comme les Sparkle poles, fonctionnent toujours ainsi.

Pendant que vous évaluez une réponse orale à une question à choix multiples évaluée manuellement, vous pouvez appuyer sur la lettre de la réponse donnée par le joueur (A à F). La réponse apparaît alors dans le panneau du buzzer, en clignotant dans la couleur de cette réponse, pour que le public voie ce qui a été dit.

### Temps de réponse { #time-to-answer }

Vous pouvez limiter le temps dont dispose le joueur qui a buzzé pour donner sa réponse : définissez ‘Temps de réponse’ pour la diapositive dans QuizXpress Studio (voir [Question](../../studio/slide-and-game-formats/question.md#time-to-answer-on-fastest-finger-questions)). Sans cette option, le joueur dispose d’autant de temps que l’animateur le permet.

Dès qu’un joueur buzze, une barre en haut de l’écran se réduit de droite à gauche en passant du vert à l’orange puis au rouge. Dans QuizXpress Director, le bouton ‘la réponse est mauvaise’ affiche la même barre, pour que vous voyiez le temps restant.

![Barre du temps de réponse en haut de l’écran, trois équipes en attente](../../assets/images/time-to-answer-bar.webp){ loading=lazy }

Si vous n’avez pas évalué la réponse lorsque le temps est écoulé, elle compte comme une mauvaise réponse :

- Le joueur perd les ‘Points enlevés en cas de non-réponse’ de la question, et non les points d’une mauvaise réponse.
- Comme pour toute mauvaise réponse, le joueur est éliminé de la question (sauf si le mode d’élimination de la diapositive autorise un nouvel essai, voir [Propriétés avancées des diapositives](../../studio/advanced-slide-properties.md)).
- Lorsque ‘Autoriser le 'second dans l'ordre' à répondre à la question de rapidité après une mauvaise réponse’ est activé dans Quiz Setup ([l’onglet Advanced](../../setup/other-settings-the-advanced-tab-page.md)), le joueur suivant qui a buzzé prend la main, avec une nouvelle barre. Dans l’exemple ci-dessus, ce serait Team 2, puis Team 3.

## Panneau (Billboard)

Une diapositive Panneau est un affichage statique : les joueurs ne peuvent pas interagir avec elle. Vous la concevez comme une question normale, avec du texte, des couleurs, des images, des sons et des vidéos.

Quelques utilisations pratiques d’une diapositive Panneau :

- annoncer une manche ;
- afficher la question en aperçu avant une question de vote ;
- afficher des informations marketing sous forme d’images, de sons ou de vidéos.

## Fin de manche { #end-of-round }

Une diapositive de type ‘Fin de la série’ marque la fin d’une manche. Les joueurs n’y répondent pas ; vous pouvez l’utiliser pour afficher le texte « Fin de la manche 3 », conçue avec de la vidéo, du son et des images comme n’importe quelle autre diapositive.

Une diapositive Fin de la série a une propriété ‘Fin de l’action’ (voir [Fin de manche](../../studio/slide-and-game-formats/end-of-round.md)) :

- ‘Sans effet’ : seule la diapositive est affichée.
- ‘Désactive un perdant’ : élimine le joueur qui a le moins de points. Si plusieurs joueurs sont à égalité en bas du classement, vous choisissez celui à éliminer avec les touches fléchées ou la télécommande. Le joueur sélectionné est mis en évidence par un voyant rouge clignotant. Appuyez sur Espace ou Entrée, ou sur le bouton du bas de la télécommande, pour éliminer le joueur sélectionné. La façon de départager les joueurs à égalité vous appartient, par exemple avec une question d’estimation.
- ‘L’arbitre choisit les perdants’ : vous sélectionnez un par un autant de joueurs à éliminer que vous voulez, avec le clavier ou la télécommande. Le bouton ‘play’ en bas de l’écran fait continuer le quiz lorsque vous avez terminé. Le bouton avec la flèche circulaire annule les éliminations, pour que vous puissiez recommencer.
- ‘Rejeter % des perdants’ : le système élimine le pourcentage défini de joueurs ayant les scores les plus bas, puis affiche les scores des joueurs restants.
- ‘Montrer les scores’ : affiche [le classement](the-leaderboard.md) de l’ensemble du quiz.
- ‘Montrer les scores de la série’ : affiche le classement de cette manche.
- ‘Afficher vainqueurs des étapes’ : affiche le gagnant de chaque manche jouée jusqu’ici (voir [Écran des gagnants de manche](round-winners-screen.md)).
- ‘Réinitialiser scores’ : remet tous les scores à 0.

![](../../assets/images/image417.webp){ loading=lazy }

Une manche est l’ensemble des diapositives situées entre :

- la première diapositive du quiz et la première diapositive Fin de la série (manche 1) ;
- deux diapositives Fin de la série ;
- la diapositive qui suit la dernière diapositive Fin de la série et la dernière diapositive du quiz.

L’exemple ci-dessous montre un quiz avec trois manches.

![](../../assets/images/image418.webp){ width="595" loading=lazy }

Une diapositive Fin de la série termine aussi une manche ‘Mort subite’ : tous les joueurs éliminés par des questions Mort subite peuvent rejouer.

!!! note
    Dans QuizXpress Director, vous pouvez aussi activer et désactiver des joueurs, ajouter de nouveaux joueurs pendant un quiz et modifier les scores. Voir [QuizXpress Director](../quizxpress-director/index.md).

## Question test

Une ‘Enoncé de la Question’ (Test Question) se comporte comme une question normale, sauf qu’aucun point n’est ajouté ou retiré. Utilisez-la pour montrer aux joueurs comment fonctionne le système, par exemple comme première question du quiz.

## Démographie { #demographic }

Une diapositive ‘Démographie’ répartit les joueurs en groupes qui s’affrontent, par exemple dans un quiz « bataille des sexes » ou « marketing contre finance ».

Réglez le type de la diapositive sur ‘Démographie’ dans QuizXpress Studio et saisissez le nom du groupe (par exemple ‘Hommes’) dans le champ ‘Groupe démographique’. Utilisez une disposition avec une question et sans réponses, et demandez aux joueurs de ce groupe d’appuyer sur leur buzzer, par exemple « Appuyez sur votre buzzer si vous êtes un homme ». Voir [Groupes démographiques](../../studio/slide-and-game-formats/demographic-groups.md).

!!! note
    Vous pouvez aussi répartir les joueurs en groupes avant le début du quiz, dans Quiz Setup. Voir [Regrouper les keypads](../../setup/setting-up-teams-the-teams-tab-page.md#regrouper-les-keypads).

## Mort subite

Une question ‘Mort subite’ (Last Man Standing) élimine de la manche tout joueur qui y répond incorrectement. S’il ne reste qu’un joueur, il remporte la manche, et le quiz passe à la diapositive Fin de la série suivante, ou à la fin du quiz. Si tous les joueurs restants répondent incorrectement, aucun d’entre eux n’est éliminé.

## Questions de réponse du public

Une question ‘Réponse du Public’ recueille des opinions ou des statistiques auprès de votre public. Les réponses sont enregistrées mais n’ont aucun effet sur les scores. Ensuite, appuyez sur C pour afficher un graphique de la répartition des réponses.

![](../../assets/images/image419.webp){ width="604" loading=lazy }

## Question Pari

Avec une question Pari (wager), les joueurs misent une partie de leur score sur la question suivante, comme dans Jeopardy. Dans QuizXpress Studio, une diapositive Pari se présente ainsi :

![](../../assets/images/image420.webp){ loading=lazy }

Le texte de la question est par défaut ‘Veuillez introduire vos mises pour la question suivante...’, mais vous pouvez le modifier. Chaque réponse correspond à un pourcentage du score du joueur. Par exemple, un joueur qui répond ‘C’ ici mise 66 % de son score : une bonne réponse à la question suivante ajoute 66 % à son score, une mauvaise réponse les lui retire. Avec cinq réponses, les pourcentages sont 0 %, 25 %, 50 %, 75 % et 100 %. Vous pouvez modifier le pourcentage d’une réponse avec sa propriété ‘Pari’.

Lorsque ‘Type de pari’ est réglé sur ‘Points’, chaque réponse correspond à un nombre de points au lieu d’un pourcentage.

Dans une manche Tableau Trivia, un pari est joué avec la question qui le suit, lorsque les joueurs choisissent cette case. Voir [Pari](../../studio/slide-and-game-formats/wager.md) et [Manche Tableau Trivia](../../studio/slide-and-game-formats/trivia-board-round.md).

## Autres types de diapositives

Ces types de diapositives se jouent aussi sur l’écran du quiz ; ils sont décrits avec leurs paramètres dans la partie Studio du manuel :

- [Règle de la Majorité](../../studio/slide-and-game-formats/majority-rules.md)
- [Tour de vitesse](../../studio/slide-and-game-formats/speed-round.md)
- [Question d’association](../../studio/slide-and-game-formats/pairing-question.md)
- [Manche Tableau Trivia](../../studio/slide-and-game-formats/trivia-board-round.md)
- [Manche Échelle des questions](../../studio/slide-and-game-formats/trivia-ladder-round.md)
- [Trivia Feud](../../studio/slide-and-game-formats/trivia-feud.md)
- [Manche Bingo](../../studio/slide-and-game-formats/bingo-round.md)
- [Mini-jeux](../../studio/slide-and-game-formats/minigame.md)
