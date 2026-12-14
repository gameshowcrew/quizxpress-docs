# Utiliser des appareils physiques

Une installation QuizXpress complète avec matériel peut se présenter comme suit :

![](../assets/images/image349.webp){ width="514" loading=lazy }

Dans cette installation, tous les éléments matériels pris en charge par QuizXpress sont utilisés : keypads/buzzers, bracelets Galaxy et tableaux des scores. Comme vous pouvez le voir, un récepteur distinct est utilisé pour chaque type d'appareil.

Le système de buzzers que vous utilisez et les numéros des keypads qui participent se règlent dans l'[onglet Buzzers](../setup/configuring-your-hardware-the-buzzers-tab-page.md) de Quiz Setup. Pour vérifier que chaque keypad ou buzzer fonctionne, et pour contrôler les piles des buzzers dôme QuizXpress, utilisez [Buzzer Test](../setup/testing-your-buzzer-setup.md).

## Utiliser les keypads, buzzers et poteaux buzzer QuizXpress

Les deux types de keypads QuizXpress, le keypad standard et le keypad Plus, ont six boutons et un bouton fastest-finger. Lorsqu'une question est présentée, appuyer sur l'un des boutons allume le voyant rouge de transmission en haut à droite du keypad : il envoie son choix au récepteur sans fil connecté à l'ordinateur sur lequel s'exécute QuizXpress Live. Tant que le voyant rouge continue de s'allumer, le keypad essaie d'envoyer le choix au récepteur. Lorsque le voyant vert en haut à gauche clignote, le signal a été traité avec succès. Si la transmission a échoué, la LED rouge clignote plusieurs fois.

### Le QuizXpress Device Programmer

Les keypads QuizXpress sont appairés à un seul récepteur, et chaque récepteur possède un numéro de série unique (si vous commandez un récepteur de secours, indiquez donc bien le numéro de série). Le QuizXpress Device Programmer appaire un keypad au récepteur connecté et lui attribue un numéro. Vous le trouvez dans le menu Démarrer de Windows sous ‘QuizXpress Device Programmer’, et dans QuizXpress Studio sous ‘Externe’ dans le groupe ‘Outils’ de l'onglet ‘PAGE D'ACCUEIL’.

| ![](../assets/images/image350.webp){ width="287" loading=lazy } | ![](../assets/images/image351.webp){ width="288" loading=lazy } |
|---|---|

Pour commencer, connectez le récepteur à l'ordinateur et choisissez le type de récepteur dans la liste déroulante des récepteurs (par exemple ‘Basic Receiver’, ‘Plus Receiver’, ‘Buzzer Receiver’ ou ‘Torch Receiver’). Saisissez la plage de numéros que vous allez programmer et appuyez sur ‘Connect’. Une coche verte apparaît lorsque la connexion au récepteur a réussi.

Le nom du bouton qui programme un appareil dépend du type de récepteur : ‘Set Keypad’, ‘Set Buzzer’ ou ‘Set Torch’.

### Keypads et télécommande

Vous pouvez programmer le numéro (id) d'un seul keypad, ou de manière semi-automatique pour tout un lot de keypads (vous devez toujours appuyer sur les boutons « main » et « B » de chaque keypad). Pour programmer un seul keypad, saisissez le numéro dans le champ ‘Keypad to set’, cliquez sur ‘Set Keypad’, puis, dans les 4 secondes, appuyez à la fois sur les boutons « main » et « B » du keypad (voir l'image de droite).

Lorsque vous définissez le numéro d'un keypad, celui-ci est aussi appairé avec le récepteur connecté.

Pour appairer la télécommande QuizXpress, cliquez sur ‘Set Remote’ et appuyez en même temps sur les boutons Power et Up de la télécommande.

### Buzzers

Pour programmer les buzzers QuizXpress, cliquez sur ‘Set Buzzer’. Le voyant jaune du récepteur s'allume. Appuyez maintenant ensemble sur le bouton B et sur le gros bouton, et maintenez le gros bouton enfoncé jusqu'à ce qu'il clignote. Dès qu'il clignote, attendez que le voyant jaune s'éteigne, puis appuyez sur le buzzer. Le numéro du buzzer apparaît alors dans l'outil de programmation.

Pour programmer les buzzers QuizXpress Galaxy RGB, suivez les mêmes étapes, mais appuyez sur C et sur le gros bouton au lieu de B et du gros bouton, jusqu'à ce que le buzzer clignote.

Les buzzers émettent leur propre son. Pour n'entendre que les sons de l'ordinateur, voir ‘Désactiver le son sur les buzzers (matériel)’ dans l'[onglet Son](../setup/configuring-sounds-the-sounds-tab-page.md) de Quiz Setup. Les lumières des buzzers Galaxy RGB et des Torches se commandent depuis l'[onglet Galaxy](quizxpress-director/the-galaxy-tab.md) de QuizXpress Director.

### Torches

Pour programmer les Torches QuizXpress, choisissez ‘Torch Receiver’, saisissez le numéro dans le champ ‘Torch to set’ et cliquez sur ‘Set Torch’.

### Poteaux buzzer Sparkle et table de quiz Luminous

Les poteaux buzzer Sparkle et la table de quiz Luminous utilisent le même récepteur que les buzzers QuizXpress.

Pour programmer un poteau buzzer Sparkle :

1. Éteignez le buzzer.
2. Cliquez sur ‘Set Buzzer’ dans le Device Programmer.
3. Appuyez sur le bouton buzzer du Sparkle et rallumez le Sparkle.
4. Il clignote, pour indiquer qu'il est programmé avec le numéro affiché dans l'outil de programmation.

![](../assets/images/image352.webp){ width="106" loading=lazy }

Pour programmer une table de quiz Luminous :

1. Éteignez le Luminous.
2. Cliquez sur ‘Set Buzzer’ dans le Device Programmer.
3. Appuyez sur le petit bouton noir à côté du bouton On/Off du Luminous et rallumez le Luminous.
4. Il clignote, pour indiquer qu'il est programmé avec le numéro affiché dans l'outil de programmation.

## Utiliser les keypads Fleetwood Reply Systems

| ![](../assets/images/image353.webp){ width="193" loading=lazy } | Les keypads Fleetwood Reply Mini ont cinq boutons. Lorsqu'une question est affichée, appuyer sur l'un des boutons allume le voyant de transmission en haut du keypad : il envoie son choix au récepteur sans fil connecté à l'ordinateur sur lequel s'exécute QuizXpress Live. Lorsque le voyant devient rouge, la réponse n'a pas été reçue et le participant doit réessayer. Lorsque le voyant devient vert, le signal a été traité avec succès. |
|---|---|

## Utiliser les buzzers Sony

Les buzzers Sony Buzz!™ existent en deux versions : filaire et sans fil. Ils ont quatre boutons de couleur, pour les réponses à choix multiples A (bleu), B (orange), C (vert) et D (jaune), et un gros bouton rouge qui peut s'allumer.

Dans QuizXpress Live, les réponses à choix multiples ont les mêmes couleurs que les quatre boutons du buzzer.

| ![](../assets/images/image354.webp){ width="65" loading=lazy } | Dès qu'une question est affichée dans QuizXpress Live, les boutons rouges de tous les buzzers s'allument (sauf ceux des joueurs déjà éliminés de la partie) : les buzzers attendent une réponse. |
|---|---|

Sur une question à choix multiples, en [vote](starting-a-quiz/the-quiz-screen-voting-everybody-answers.md) comme en [fastest finger](starting-a-quiz/the-quiz-screen-voting-everybody-answers.md#fastest-finger), le joueur appuie sur l'un des boutons de couleur pour répondre. Sur une question ouverte (toujours en fastest finger), il faut appuyer sur le bouton rouge pour répondre.

Sur une question fastest finger, le voyant rouge du joueur qui a appuyé le premier se met à clignoter. Sur une question ouverte, le joueur donne sa réponse à l'animateur, qui la juge. Sur une question à choix multiples, le joueur a déjà répondu avec l'un des boutons de couleur, et QuizXpress Live juge la réponse et ajoute ou retire des points.

Si la réponse était fausse, le compte à rebours continue. Le joueur qui a mal répondu ne peut plus répondre à la question en cours ; son buzzer ne s'allume donc plus avant l'affichage de la question suivante.
