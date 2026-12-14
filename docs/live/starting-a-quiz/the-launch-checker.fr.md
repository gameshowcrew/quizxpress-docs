# Le vérificateur de lancement

À chaque démarrage d’un quiz, QuizXpress Live vérifie d’abord le quiz, les paramètres et l’ordinateur, pour éviter les surprises pendant le show. Si tout est en ordre, vous ne voyez rien. Si des problèmes sont détectés, la fenêtre du vérificateur de lancement les énumère, avec la diapositive concernée (ou ‘-’ pour le quiz dans son ensemble). Les messages réels peuvent différer de l’exemple :

![](../../assets/images/image401.webp){ width="591" loading=lazy }

## Ce qui est vérifié

Les vérifications portent entre autres sur :

- **Les fichiers** : les sons et vidéos liés, la musique, le logo, la vidéo d’accueil, les images et dossiers du diaporama définis dans Quiz Setup, et le dossier des scores.
- **Le quiz** : une manche Tableau Trivia, Échelle des questions ou Bingo combinée avec ‘Mélanger les Questions’ dans Quiz Setup, la diapositive qui suit un pari, une question ‘Texte’ ou ‘Lettre’ sans bonne réponse, une question dont le système de buzzers ne peut pas fournir le type de saisie, des polices et styles manquants, et un quiz bilingue qui n’est pas au format 4:3.
- **La licence** : le système de buzzers, les keypads mobiles et le Bingo sélectionnés dans Quiz Setup doivent être couverts par votre licence.
- **L’ordinateur** : la lecture du son, le volume de QuizXpress Live dans le mélangeur de volume de Windows (coupé ou très bas), l’espace disque libre, une connexion Internet lorsque des keypads mobiles sont utilisés via Internet, un réseau local pour le serveur Wi-Fi local, et les voix de synthèse vocale non installées.
- **Les paramètres** : le [menu de l’animateur](../controlling-the-quiz.md#quizmaster-help-menu). S’il est activé dans Quiz Setup, le vérificateur de lancement vous avertit et le désactive pour ce show, car le public le verrait. Vous pouvez toujours l’ouvrir avec F1. Lors d’un test depuis Studio, le menu reste activé.

## Ignorer, Quitter ou Modifier l’habillage

Chaque problème a une icône qui indique sa gravité :

- **Avertissement** ou **Erreur** : vous pouvez continuer avec ‘Ignorer’, ou arrêter avec ‘Quitter’ pour corriger d’abord le problème. Continuer malgré des avertissements ou des erreurs peut entraîner des problèmes ou un comportement inattendu pendant le show.
- **Fatale** : le quiz ne peut pas être joué ; ‘Ignorer’ est donc désactivé et vous ne pouvez que ‘Quitter’. C’est le cas, par exemple, lorsque le système de buzzers ou les keypads mobiles ne sont pas couverts par votre licence, lorsque ‘Mélanger les Questions’ est activé pour un quiz contenant une manche Tableau Trivia, Échelle des questions ou Bingo, ou lorsqu’un skin personnalisé fait référence à un dossier qui n’existe pas.

Si vous utilisez un skin personnalisé, le bouton ‘Modifier l’habillage’ ouvre le fichier du skin dans le Bloc-notes, pour que vous puissiez le corriger immédiatement. Voir [Skinning](../../advanced/skinning/index.md).

!!! note
    Avec l’option de ligne de commande `-suppressdialogs`, la fenêtre du vérificateur de lancement ne s’affiche pas : les problèmes sont écrits dans le fichier journal et le quiz démarre. Voir [Options de ligne de commande](../command-line-options.md).
