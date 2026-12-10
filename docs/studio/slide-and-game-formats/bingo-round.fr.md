# Bingo round

Ce type de diapositive lance une partie classique de Number Bingo, Emoji Bingo, Music Bingo ou Trivia Bingo. Les joueurs jouent sur l'application Smart Buzzer pour appareils mobiles ou sur des cartes imprimées (voir [Cartes de Bingo papier](#cartes-de-bingo-papier)).

![](../../assets/images/image99.webp){ width="518" loading=lazy }

En sélectionnant l'élément des boules de Bingo sur la diapositive, l'onglet contextuel Bingo apparaît dans le ruban, et vous pouvez configurer les différents aspects de votre nouveau jeu de bingo comme décrit dans la section [Propriétés Bingo](../user-interface-overview/advanced-properties-grid.md#proprietes-du-bingo).

QuizXpress prend en charge les jeux de Bingo suivants :

| ![](../../assets/images/image100.webp){ width="257" loading=lazy } | ![](../../assets/images/image101.webp){ width="259" loading=lazy } |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ![](../../assets/images/image102.webp){ width="257" loading=lazy }                                                                                       | ![](../../assets/images/image103.webp){ width="259" loading=lazy }                                                                                       |

## Créer un jeu de Bingo

Vous pouvez créer une nouvelle manche de bingo soit avec le Quiz Wizard, soit en insérant manuellement une diapositive de bingo depuis le sélecteur Quiz Slides de l'onglet INSERT du ruban.

![](../../assets/images/image104.webp){ width="604" loading=lazy }

Pour un jeu traditionnel de Number Bingo ou d'Emoji Bingo, il suffit de créer cette seule diapositive. Cliquez simplement sur les boules de Bingo, puis sélectionnez « Regular Bingo » ou « Emoji Bingo ».

![](../../assets/images/image105.webp){ width="190" loading=lazy }

Pour une manche de Trivia Bingo, en revanche, vous devrez aussi créer les questions dont la réponse (qui peut être un texte ou une image) apparaîtra dans les cases de la carte de bingo. Les questions doivent être insérées après la diapositive Bingo, et vous devez terminer la manche par une diapositive de *fin de manche*. Comme chaque carte comporte 24 cases à remplir, il faut au moins 24 questions. Créer davantage de questions rendra les cartes plus aléatoires. Par exemple, si vous n'avez que 24 questions, chaque carte aura « Coverall » à la dernière question, et tout le monde aura Bingo. Si vous créez plus de questions, comme pour le bingo classique, toutes les réponses ne figureront pas sur les cartes.

Les types de questions pris en charge dans une manche de Trivia Bingo sont les questions numériques, textuelles, à lettre et les questions ouvertes avec une seule image (ce qui donne une case de bingo en image).

Pour créer des cases de texte sur votre carte de bingo, utilisez le modèle de diapositive « open question » :

![](../../assets/images/image106.webp){ loading=lazy }

Et réglez le mode de saisie (Input mode) sur Number, Letter ou Text :

![](../../assets/images/image107.webp){ loading=lazy }

Cela donnera une case de bingo contenant la bonne réponse définie pour la question. Utiliser « Number » ou « Text » ne change pas grand-chose, mais avec le type « Letter », seule la première lettre apparaît sur la carte de bingo.

Pour créer une case de carte de bingo avec une *image*, choisissez la disposition suivante :

![](../../assets/images/image108.webp){ loading=lazy }

Sélectionnez l'élément image et cochez l'option « Hidden » dans la section « Adjust » du ruban.

![](../../assets/images/image109.webp){ width="298" loading=lazy }

L'image sera alors masquée lors de la présentation du quiz au public, et elle apparaîtra sur la carte de Bingo comme une case image (vous pouvez choisir d'afficher aussi l'image sur le grand écran pendant un quiz, mais la réponse sera alors très facile à trouver sur la carte de Bingo !).

![](../../assets/images/image110.webp){ loading=lazy }

Le Quiz Wizard aide également à créer rapidement une manche de Trivia Bingo ou de Music Bingo. Lancez simplement le Quiz Wizard (onglet HOME, bouton Quiz Wizard), appuyez sur « create a new round » puis sur « a Bingo round ». Vous pouvez alors choisir parmi les quatre types de Bingo et indiquer vos préférences.

Lorsque vous avez fini de créer vos questions, vous pouvez prévisualiser une carte (aléatoire) en faisant un clic droit sur la diapositive de bingo et en sélectionnant Preview (ou en appuyant sur F5).

Voici un exemple d'aperçu d'une carte de Trivia Bingo :

![](../../assets/images/image111.webp){ loading=lazy }

Pendant l'exécution de votre quiz, dès que votre diapositive Bingo est présentée, le système crée un ensemble de cartes aléatoires et les distribue automatiquement à vos joueurs.

Pour le Trivia Bingo, une option (dans l'onglet BINGO du ruban) permet de mélanger les diapositives de la manche de Bingo afin qu'elles apparaissent dans un ordre différent à chaque fois que vous jouez le quiz :

![](../../assets/images/image112.webp){ width="158" loading=lazy }

Il est possible de personnaliser l'image affichée au centre des cartes de Bingo dans l'application mobile et d'utiliser votre propre image. Pour cela, sélectionnez l'élément Bingo sur la diapositive Bingo, ouvrez le volet des propriétés avancées (onglet VIEW, cochez « Properties »), cliquez sur la propriété « Center image » puis sur le bouton à trois points pour sélectionner un fichier image :

![](../../assets/images/image113.webp){ loading=lazy }

Utilisez votre propre image centrale pour promouvoir votre marque auprès des joueurs !

### Motifs de Bingo pris en charge

![](../../assets/images/image114.webp){ width="146" loading=lazy }

Vous pouvez définir jusqu'à cinq motifs successifs menant au Bingo. Vous pouvez sélectionner trois motifs en cliquant sur les boutons « Pattern » dans les sections First pattern, Second pattern et Third pattern de l'onglet BINGO du ruban. Si vous voulez définir un quatrième et un cinquième motif, vous pouvez le faire dans le volet Properties.

Vous pouvez choisir parmi 13 motifs prédéfinis. Il est également possible de définir des motifs personnalisés.

À l'ouverture des motifs, une animation est affichée pour les motifs concernés (par exemple, le motif de ligne horizontale est valide pour chaque ligne horizontale).

Pendant une partie de Bingo, une animation montrant le motif en cours qui donne le Bingo s'affiche à la fois dans le lecteur de quiz et sur le téléphone mobile.

La version 7.1 apporte la possibilité de créer vos propres motifs de bingo. Pour cela, choisissez le motif personnalisé dans le ruban (dernière entrée du sélecteur de motifs), après quoi l'éditeur de motifs s'affiche :

| ![](../../assets/images/image115.webp){ width="203" loading=lazy } | ![](../../assets/images/image116.webp){ width="205" loading=lazy } |
|---------------------------------------------------------------------------------|---------------------------------------------------------------------------------|
| Variante de motif 1                                                             | Variante de motif 2                                                             |

Vous créez le motif en cliquant sur les cases. Un motif peut avoir plusieurs variantes qui donnent toutes un bingo valide (de façon analogue à un Bingo en ligne horizontale, par exemple, où chaque ligne horizontale donne un Bingo). Dans le lecteur de quiz comme dans l'application mobile, les variantes sont présentées aux joueurs dans une animation.

### Cases vides par ligne

Pour activer les cases vides, ouvrez la vue des propriétés dans Studio (VIEW->Properties dans le ruban), sélectionnez la diapositive Bingo et repérez la propriété nommée Blanks per row :

![](../../assets/images/image117.webp){ width="605" loading=lazy }

Cette valeur indique le nombre de cases vides par ligne sur votre carte. Elle peut être comprise entre 0 et 4. Avec une valeur de 2, la carte de Bingo sur l'appareil mobile ressemblera à ceci :

![](../../assets/images/image118.webp){ width="128" loading=lazy }

Les cases vides servent de jokers lors de l'évaluation d'une déclaration de Bingo. Ainsi, dans l'exemple de carte de gauche, en marquant simplement 30, 50 et 67, le joueur pourrait déclarer un Bingo pour une ligne horizontale. Quand on joue avec des cases vides, il faut réfléchir aux motifs à jouer. Par exemple, jouer pour une ligne verticale n'est peut-être pas une bonne idée, car certaines colonnes pourraient ne comporter qu'une seule case à marquer. De même, des motifs plus complexes, comme un losange, pourraient ne jamais être réalisables avec certaines cartes.

### Options avancées

*Auto advance after claim* – lorsque cette option est activée, le jeu passe automatiquement à la suite après une déclaration de Bingo. Lorsqu'elle n'est pas activée, le jeu attend que l'animateur passe à la suite.

*Virtual caller* – lorsqu'elle est activée, les numéros tirés sont annoncés à voix haute par l'ordinateur (avec le synthétiseur vocal Windows par défaut).

**Utiliser une voix personnalisée pour l'annonceur de Bingo**

Lorsque l'option Virtual Caller est activée, le synthétiseur vocal Windows est utilisé par défaut pour annoncer les numéros. Vous pouvez cependant créer vos propres fichiers vocaux, par exemple avec l'aide d'une célébrité locale. Pour cela, créez dans le dossier de données de l'application QuizXpress (dans l'Explorateur Windows, saisissez *%appdata%\quizxpress* dans la barre de navigation) un sous-dossier nommé « bingo ». Dans ce dossier, créez les fichiers mp3 de chaque numéro à annoncer (par ex. 1.mp3, 2.mp3, 3.mp3, etc.) et, éventuellement, un fichier nommé « welcome.mp3 » qui sera lu au début du jeu de Bingo. Le système lira ces fichiers à chaque tirage d'une nouvelle boule.

### Mode False Bingo

![](../../assets/images/image119.webp){ width="604" loading=lazy }

Vous pouvez indiquer ce qui doit se passer lorsqu'une fausse déclaration de Bingo est faite. Les options sont :

- Continue playing – le joueur qui a fait une fausse déclaration peut déclarer un autre bingo pour le même motif.

- Exclude for patterns – le joueur qui a fait une fausse déclaration ne peut plus déclarer de bingo pour le même motif. Il doit attendre que quelqu'un d'autre ait un bingo valide et que le système passe au motif suivant.

- Exclude for round – le joueur qui a fait une fausse déclaration ne peut plus déclarer de bingo pendant le reste de la manche (ce qui peut être toute la partie s'il n'y a qu'une seule manche de Bingo).

Dans le volet des propriétés, deux paramètres supplémentaires sont disponibles pour les fausses déclarations de Bingo :

Onscreen False Bingo limit – le nombre maximal de fausses déclarations de Bingo par motif affichées en direct à l’écran avant que le jeu ne passe au traitement silencieux. Réglez-le sur 0 pour ne pas avoir de limite.

False Bingo handling – détermine la façon dont les fausses déclarations de Bingo sont traitées : On-Screen ou Silent. En mode silencieux, seules les déclarations de Bingo qui aboutiront à un Bingo valide sont affichées dans le lecteur de quiz.

### Traitement des déclarations

Il existe deux options pour traiter une déclaration de Bingo :

![](../../assets/images/image120.webp){ width="605" loading=lazy }

Fastest : seul le premier joueur à déclarer un Bingo est pris en compte ; les autres personnes qui appuient aussi sur Bingo sont bloquées. Lorsque le Bingo est valide, le motif suivant est joué. Tous les joueurs jouent alors pour le nouveau motif.

Multiple : toutes les déclarations faites dans les quelques secondes suivant la déclaration du premier joueur sont traitées. S'il y a eu une déclaration de Bingo valide, le motif passe au motif suivant une fois toutes les déclarations traitées.

### Contraintes lors de l'enregistrement d'un quiz

Il existe quelques contraintes lors de la création d'une manche de Bingo. Par exemple, il est important qu'il n'y ait pas de cases en double sur la carte. Le système intègre un vérificateur de règles qui contrôle le quiz avant l'enregistrement :

![](../../assets/images/image121.webp){ width="475" loading=lazy }

Il le fait automatiquement pour les questions textuelles. Pour les cases en image, vous devrez le faire vous-même ; veillez à ne pas inclure deux questions avec la même image.

## Jouer une partie de Bingo

Le lecteur de quiz se charge d'enregistrer les cartes de Bingo de tous les joueurs et d'écouter les déclarations de Bingo envoyées par les joueurs. Vous trouverez ci-dessous des exemples des différents jeux de Bingo.

### Types de jeux de Bingo

![](../../assets/images/image122.webp){ width="424" loading=lazy }**Number Bingo**

L'écran affiche les 9 dernières boules jouées avec leur couleur (qui indique la section de la carte de Bingo) ainsi que la dernière boule tirée. Il indique combien de boules restent à tirer ainsi que le motif en cours menant à un Bingo.

![](../../assets/images/image123.webp){ width="423" loading=lazy }**Emoji Bingo**

L'Emoji Bingo est fondamentalement identique au Number Bingo, sauf qu'au lieu de 75 numéros, ce sont les 75 emojis les plus couramment utilisés.

![](../../assets/images/image124.webp){ width="422" loading=lazy }**Trivia Bingo**

Dans le Trivia Bingo, les questions sont affichées sur le grand écran avec le motif en cours et le compte à rebours. La réponse, qui est un texte ou une image, doit être trouvée sur la carte (s'il y a plus de questions que de cases sur la carte, il se peut que la réponse ne soit \*pas\* sur une carte).

**Music Bingo**

Le Music Bingo (ou même Video Bingo) est fondamentalement identique au Trivia Bingo. Des questions avec des extraits musicaux sont affichées à l'écran, et les réponses (textes ou images) se trouvent sur la carte de Bingo.

Le Quiz Wizard offre une prise en charge spécifique du Music Bingo. Il vous permet de sélectionner un dossier contenant des fichiers mp3, à partir duquel la manche de Bingo est construite automatiquement.

![](../../assets/images/image125.webp){ width="585" loading=lazy }

### Zoomer sur la carte

Sur un petit téléphone, le texte et les images d'une carte de Bingo peuvent être difficiles à lire. Les joueurs touchent deux fois la case centrale de la carte pour passer en mode zoom, dans lequel ils peuvent se déplacer sur la carte et zoomer. Toucher à nouveau la case centrale ramène à l'affichage normal.

![Carte de Bingo zoomée dans l'application Smart Buzzer](../../assets/images/bingo-mobile-zoom.webp){ width="300" loading=lazy }

!!! note
    Les joueurs ne peuvent pas marquer de cases en mode zoom : l'application ne peut pas distinguer un toucher pour se déplacer d'un toucher pour marquer une case. Ils reviennent à l'affichage normal pour marquer des cases.

### Boules jouées sur la carte

En Number Bingo, l'application affiche au-dessus de la carte les dernières boules jouées, afin que les joueurs puissent vérifier ce qui a été tiré sans regarder le grand écran.

![Boules jouées au-dessus de la carte de Bingo dans l'application Smart Buzzer](../../assets/images/bingo-mobile-played-balls.webp){ width="300" loading=lazy }

### Déclarer un Bingo

Lorsqu'un joueur a marqué suffisamment de cases pour compléter un motif, il fait une déclaration en appuyant sur le bouton Bingo de l'application mobile. Le nom du joueur s'affiche alors à l'écran avec un compte à rebours de 3 secondes pendant que le système valide la déclaration. Aucune vérification manuelle n'est nécessaire.

![](../../assets/images/image126.webp){ loading=lazy }

Après la validation, un pouce levé ou un pouce baissé s'affiche sur le grand écran ainsi que sur le mobile.

![](../../assets/images/image127.webp){ loading=lazy } ![](../../assets/images/image128.webp){ width="103" loading=lazy }

En cas de Bingo valide, le joueur gagne des points (si configuré) et le système passe au motif suivant.

Lorsqu'il n'y a plus de motif à jouer, la manche se termine et le quiz reprend à la diapositive de fin de manche (lorsqu'il n'y a qu'une seule manche et pas de diapositive de fin de manche, le quiz affiche l'écran des scores final).

Le traitement de plusieurs déclarations ressemble à ceci :

![](../../assets/images/image129.webp){ loading=lazy }

Lorsqu'un joueur se déconnecte de votre quiz ou perd la connexion à la session, la carte de Bingo et les cases marquées ne sont pas perdues. Lorsqu'il rejoint à nouveau la partie, la carte est présentée telle qu'elle était au moment de la déconnexion. De plus, si le lecteur de quiz plante, vous pouvez redémarrer le quiz, restaurer l'instantané enregistré et poursuivre la manche de Bingo.

### Vue en direct des cartes

Dans QuizXpress Director, dans l'onglet « Teams », une option permet de consulter la carte de Bingo actuelle du joueur sélectionné. La carte indique aussi quelles cases ont déjà été jouées, marquées en vert.

Pour afficher la carte d'un joueur, sélectionnez le joueur et appuyez sur le bouton « Show bingo card ». Ainsi, en cas de litige, vous pouvez toujours vérifier.

![](../../assets/images/image130.webp){ loading=lazy }

### Modifier les motifs de Bingo pendant une session de Bingo

Dans QuizXpress Director, il est désormais possible de modifier les motifs d'une manche de Bingo, ainsi que certains autres paramètres de Bingo, pendant un quiz (avant le début de la manche). Pour cela, double-cliquez sur la diapositive Bingo dans l'onglet Questions afin d'ouvrir les paramètres d'une manche de Bingo.

![](../../assets/images/image131.webp){ width="605" loading=lazy }

## Cartes de Bingo papier

Tout le monde n'a pas un téléphone à la main. Vous pouvez imprimer des cartes de Bingo directement depuis votre quiz et jouer un tour de Bingo entièrement sur papier, sans téléphones ni boîtiers de vote pour ce tour. Les cartes papier fonctionnent pour le Bingo des nombres, l'Emoji Bingo et le Trivia Bingo (y compris le Bingo musical).

!!! warning "Les cartes sont enregistrées dans votre quiz"
    Lorsque vous créez des cartes papier, QuizXpress enregistre chaque carte, avec toutes ses cases et son numéro, dans le fichier du quiz, sur la diapositive Bingo. Le PDF n'est qu'une impression de ces cartes. Quand un joueur crie Bingo, le Director recherche le numéro de la carte dans le quiz en cours. Les cartes imprimées ne fonctionnent donc qu'avec le quiz dans lequel elles ont été créées : **gardez ensemble le fichier du quiz, le PDF et les cartes imprimées.** Voir [Garder les cartes et le quiz ensemble](#garder-les-cartes-et-le-quiz-ensemble).

### Créer des cartes papier

1. Dans Quiz Studio, faites un clic droit sur les boules de Bingo de la diapositive Bingo du tour et choisissez « Créer des cartes en papier ».
2. Saisissez le « Nom du tour ». Il est imprimé sur chaque carte, afin qu'une pile se distingue toujours des cartes d'un autre tour. QuizXpress vous avertit si un autre tour de Bingo du quiz porte déjà le même nom.
3. Réglez le « Nombre de cartes » et les « Cartes par page » : 1, 2 ou 4. Avec 2 ou 4 cartes par page, des repères de coupe sont imprimés sur la feuille.
4. Sous « Possibilités », choisissez la « Couleur de la grille » et la « Couleur des cellules » assorties à votre spectacle, le nombre de cases vides par ligne et la « Taille de police » des réponses sur les cartes de Trivia Bingo. L'aperçu de la fenêtre montre une carte d'exemple pendant vos réglages.
5. Vérifiez le « Fichier PDF cible ». QuizXpress propose un nom composé du nom du quiz, du nom du tour et de la série de cartes, par exemple *Quiz du bar - Tour Bingo 1 - 03.pdf*. Enregistrez-le dans le même dossier que le quiz.
6. Cliquez sur « OK ». QuizXpress crée les cartes, écrit le PDF et l'ouvre, prêt à imprimer.
7. **Enregistrez le quiz.** Les cartes font maintenant partie du quiz, mais tant que vous ne l'avez pas enregistré, elles n'existent que dans le PDF.

Chaque carte reçoit sa propre disposition aléatoire. Les cases vides fonctionnent comme sur le téléphone : elles comptent comme déjà cochées.

Dès qu'un tour a des cartes papier, sa diapositive Bingo affiche un éventail de cartes derrière les boules de Bingo, pour distinguer d'un coup d'œil un tour papier d'un tour sur téléphone. Le volet des propriétés de la diapositive Bingo affiche alors « Cartes papier » (combien), « Série de cartes », « Plage de cartes imprimées » (par exemple 03-0001 ... 03-0050) et « État des cartes imprimées ».

!!! note
    Sans licence Bingo, vous pouvez créer jusqu'à 4 cartes papier, pour essayer.

### Numéros de carte

Chaque carte est imprimée avec le nom du tour et son propre numéro, par exemple 03-0042. La première partie est la série de cartes du tour, la seconde le numéro de la carte. Chaque tour de Bingo du quiz reçoit sa propre série lorsque ses cartes sont créées, de sorte que des piles de cartes de tours différents ne peuvent jamais être confondues. Une série n'est jamais attribuée deux fois dans le même quiz, même après avoir remplacé ou réinitialisé les cartes d'un tour.

### Garder les cartes et le quiz ensemble

Une carte imprimée n'est qu'un numéro et une grille. C'est la copie de cette carte enregistrée dans le quiz qui décide si elle a un Bingo. Le fichier du quiz, le PDF et la pile de cartes imprimées vont donc ensemble, comme une serrure et ses clés :

- **Enregistrez le quiz juste après avoir créé les cartes.** Si vous fermez Studio sans enregistrer, les cartes du PDF ne sont enregistrées dans aucun quiz et ne pourront jamais être vérifiées.
- **Jouez le spectacle avec le fichier du quiz dans lequel vous avez créé les cartes**, ou avec une copie enregistrée après leur création. « Enregistrer sous », la copie du fichier sur un autre PC et [l'empaquetage du quiz](../other-functionality/packing-and-unpacking-a-quiz.md) emportent tous les cartes. Une copie plus ancienne, antérieure à la création des cartes, ne les connaît pas : le Director indique « Carte inconnue ».
- **Créez les cartes dans une seule copie du quiz.** Si vous créez des cartes pour le même tour dans deux copies d'un quiz (par exemple sur votre portable et sur le PC du spectacle), les deux reçoivent la même série. Les numéros se ressemblent, mais les cartes sont différentes, et une carte d'une copie est vérifiée par rapport à la mauvaise carte dans l'autre. Créez les cartes une seule fois, enregistrez, et emportez ce fichier de quiz au spectacle.
- **Conservez le PDF avec le quiz.** QuizXpress ne peut pas imprimer une seconde fois les mêmes cartes : « Créer des cartes en papier » distribue toujours de nouvelles cartes. Le PDF est le seul moyen de réimprimer une carte perdue ou abîmée.
- **Ne modifiez plus un tour de Trivia Bingo après avoir imprimé ses cartes.** Modifier, ajouter ou supprimer une question change les réponses qui peuvent figurer sur une carte, et les cartes imprimées ne correspondent plus au tour. « État des cartes imprimées » indique alors « Tour modifié depuis l'impression des cartes », le vérificateur de règles vous avertit à l'enregistrement et le Director affiche un avertissement pendant le spectacle. Créez alors de nouvelles cartes. Les choix de mise en page, comme les couleurs et les cases vides, ne comptent pas : ils ne changent pas ce qu'un joueur coche.
- **Jetez les cartes remplacées.** Après avoir remplacé ou réinitialisé les cartes d'un tour, l'ancienne pile imprimée ne vaut plus rien. Le Director refuse ces cartes comme « Carte inconnue », personne ne peut donc gagner avec, mais elles sèment la confusion aux tables.

### Imprimer des cartes supplémentaires

Plus assez de cartes en cours de soirée ? Faites à nouveau un clic droit sur les boules de Bingo et choisissez « Créer des cartes en papier ». Comme le tour a déjà des cartes, QuizXpress vous demande quoi faire :

- « Oui » ajoute des cartes à la même série. La numérotation reprend après la dernière carte (03-0051, 03-0052, ...), de sorte que toutes les cartes déjà distribuées restent valables. Le nouveau PDF ne contient que les nouvelles cartes : donnez-lui son propre nom, sinon il écrase le PDF du premier lot.
- « Non » remplace toutes les cartes par un nouveau jeu dans une nouvelle série. Toutes les cartes imprimées auparavant ne sont plus valables.
- « Annuler » ne change rien.

Enregistrez ensuite le quiz à nouveau.

« Réinitialiser les cartes papier », dans le même menu contextuel, supprime toutes les cartes du tour. Le tour se joue alors à nouveau sur téléphones et boîtiers.

### Jouer un tour sur papier

Lorsque Quiz Show atteint une diapositive Bingo qui a des cartes papier, le tour se joue sur papier : aucune carte n'est envoyée aux téléphones ou aux boîtiers, et QuizXpress Director s'ouvre avec le panneau Bingo. Les boules sont tirées et affichées sur le grand écran comme d'habitude, et le Director affiche les boules jouées. Si le lecteur de quiz plante, redémarrez le quiz et restaurez à partir de l'instantané : les boules déjà jouées sont rétablies.

### Vérifier une déclaration

Quand un joueur crie Bingo, saisissez le numéro imprimé sur sa carte dans « Carte papier n° » et cliquez sur « Valider la carte ». Vous pouvez le saisir sous la forme 03-0042, 03 0042, 030042 ou 3-42 ; le seul numéro de carte (42) désigne une carte du tour en cours.

Le Director affiche exactement cette carte, dans les couleurs de son impression et avec toutes les boules tirées jusqu'ici déjà cochées, ainsi qu'un « BINGO » ou « Pas de Bingo » bien visible. Tant qu'une carte avec un Bingo est affichée, le tirage est en pause. Cliquez sur « BINGO ! » pour l'accorder : le numéro de la carte apparaît sur le grand écran, comme le nom d'un joueur lors d'une déclaration par téléphone, et le tour passe au motif suivant.

Si la carte appartient à un autre tour de Bingo, le Director vous indique lequel au lieu de la vérifier avec les mauvaises cartes. Un numéro qui n'appartient à aucun tour du quiz (« Carte inconnue ») est généralement une carte d'un ancien jeu qui a été remplacé, ou une carte créée dans une autre copie du quiz.

« Proches du Bingo » montre combien de cartes ont un Bingo, ou sont à une ou deux cases d'un Bingo. Cliquez dessus pour voir ces cartes et cliquez sur une carte pour la vérifier : pratique pour savoir quelles tables surveiller, ou pour trouver un gagnant qui ne s'en est pas encore rendu compte.

Avec plus d'un motif, « Modèle suivant » fait avancer le tour à la main, et « Suspendre l'avance automatique » arrête le tirage automatique jusqu'à ce que vous le repreniez.
