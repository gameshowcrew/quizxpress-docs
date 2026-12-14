# Démarrer un quiz

Il existe trois façons de lancer votre quiz devant un public :

1. Dans QuizXpress Studio, cliquez sur ‘Jouer la Production’ dans l’onglet ‘Montrer le quiz’ du ruban.
2. Double-cliquez sur le fichier de quiz (extension ‘.qx’) dans l’Explorateur Windows, ou faites un clic droit dessus et choisissez ‘Play quiz’ (sous Windows 11, vous le trouverez sous ‘Afficher d’autres options’).
3. Démarrez ‘QuizXpress Live!’ depuis le menu Démarrer de Windows et sélectionnez le fichier de quiz à jouer.

## Production ou test

Les boutons ‘Test’ et ‘Tester la question actuelle’ de Studio démarrent le quiz en mode test, pour vérifier votre quiz pendant que vous le créez (voir [Tester votre quiz](../../studio/testing-your-quiz.md)). Un test diffère d’un vrai show :

- Il n’écrit aucun instantané de récupération : après un plantage, vous ne pouvez donc pas reprendre là où vous en étiez (voir [Mode de récupération](../../advanced/quizxpress-live-recovery-mode.md)).
- Il utilise les options de test de Studio : passer l’écran d’accueil et le compte à rebours (‘Démarrage rapide’), simuler le public (‘Boîtiers simulés’), le mode fenêtre et le démarrage à la question en cours.
- Le [menu de l’animateur](../controlling-the-quiz.md#quizmaster-help-menu) s’affiche s’il est activé dans Quiz Setup. Dans un vrai show, le [vérificateur de lancement](the-launch-checker.md) le désactive.

Utilisez toujours ‘Jouer la Production’, ou ouvrez directement le fichier de quiz, lorsque vous jouez devant un vrai public.

## Lorsque le fichier de quiz ne peut pas être ouvert

Si le fichier de quiz est vide, n’est pas du tout un quiz (par exemple un fichier zip renommé en ‘.qx’) ou est endommagé, QuizXpress Live vous indique lequel de ces cas s’applique. Lorsqu’un quiz endommagé a une copie de sauvegarde à côté de lui (‘quiz.qx.bak’, que Studio crée à chaque enregistrement), QuizXpress Live propose de jouer cette sauvegarde à la place. La sauvegarde est le quiz tel qu’il avait été enregistré la fois précédente ; elle est jouée telle quelle, et les deux fichiers restent inchangés.

## Les écrans d’un show

Un show passe par les écrans suivants, chacun décrit sur sa propre page :

1. [Le vérificateur de lancement](the-launch-checker.md), uniquement lorsque quelque chose requiert votre attention.
2. [L’écran d’accueil](the-welcome-screen.md).
3. [L’écran d’enregistrement des keypads et buzzers](the-keypad-and-buzzer-registration-screen.md).
4. [L’écran du compte à rebours](the-countdown-screen.md).
5. [L’écran du quiz](the-quiz-screen-voting-everybody-answers.md), avec entre-temps [le classement](the-leaderboard.md), [les gagnants de manche](round-winners-screen.md) et [le graphique](chart-screen.md).
6. [L’écran du score final](the-final-score-screen.md).
