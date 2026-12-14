# Autres paramètres – l'onglet Advanced

L'onglet Advanced contient plusieurs paramètres avancés :

![L'onglet Avancé de Quiz Setup](../assets/images/setup-advanced-tab.webp){ width="598" loading=lazy }

## Diapositive plein écran

Cette option affiche chaque diapositive en plein écran. Par défaut, les diapositives ‘flottent’ à l'écran, avec des marges de tous les côtés.

En cliquant sur l'option plein écran, les diapositives sont affichées en plein écran. L'arrière-plan est étendu pour remplir tout le bureau, et la taille des éléments de la diapositive (question, réponses) est également légèrement augmentée.

!!! note

    Lorsque vous cliquez sur l'option Diapositive plein écran, une seconde option, ‘Mode héritage’, apparaît. Elle prend en charge l'ancien paramètre Full screen, qui fonctionnait légèrement différemment. Auparavant, l'option de diapositive plein écran faisait chevaucher la barre d'horloge et le texte de la question. Pour corriger cela, les éléments des diapositives (le texte de la question ainsi que les réponses) devaient être déplacés vers le bas pour s'adapter à l'affichage plein écran. Si vous avez des quiz dont la mise en page a été conçue pour l'ancienne option Full screen, cochez la case ‘Mode héritage’.

## Montrer l'écran de compte à rebours d'accueil

Indique si une animation de compte à rebours est affichée avant le début du quiz.

## Montrer les actions pendant le vote (moins de 20 joueurs)

Lorsque cette option est cochée, chaque vote individuel est affiché pour les questions dont le vote est défini sur ‘True’. Si cette option n'est pas cochée, seul un compteur affichant le nombre total de votes reçus est montré. Voir [L'écran du quiz : voting (tout le monde répond)](../live/starting-a-quiz/the-quiz-screen-voting-everybody-answers.md) pour un exemple. Cela ne s'applique que lorsqu'il y a moins de 20 joueurs.

## Voir la réponse correcte

Si cette option est cochée (par défaut), la bonne réponse (indiquée par une coche verte) est affichée lorsqu'une question à choix multiples est évaluée. Si elle est décochée, la bonne réponse n'est pas affichée, ce qui vous permet d'annoncer vous-même la bonne réponse au public. Vous pouvez aussi utiliser une forme pour remplacer ce comportement par défaut et indiquer vous-même la bonne réponse — par exemple, en affichant une grande flèche rouge pointant vers la bonne réponse.

## Mélanger les Questions

Lorsque cette option est cochée, les questions d'un quiz sont affichées dans un ordre aléatoire. Lorsque des manches sont présentes, les questions de chaque manche sont mélangées. En indiquant un pourcentage, vous pouvez demander à QuizXpress de n'afficher qu'une partie des questions (dans un ordre aléatoire). La façon dont les diapositives sont mélangées est contrôlée par l'option ‘Shuffle mode’, que vous pouvez définir par diapositive.

## Voir le menu de l'animateur après 5 secondes

Lors de l'exécution d'un jeu télévisé dans QuizXpress Live, plusieurs commandes sont disponibles à différents moments — par exemple, afficher des graphiques, passer à la diapositive suivante, afficher les aperçus des scores ou juger des questions. Toutes ces commandes ont des raccourcis clavier (ou peuvent être pilotées avec une télécommande d'animateur de quiz).

Pour guider les utilisateurs débutants, le menu de l'animateur peut être affiché pendant un quiz, présentant toutes les commandes disponibles au fur et à mesure qu'elles deviennent applicables. Comme le public le verrait aussi, il est destiné à l'entraînement : lorsque vous testez un quiz depuis Studio, le menu est affiché, mais lorsque vous lancez un vrai show avec cette option activée, le vérificateur de lancement vous avertit et désactive le menu. En mode headless, le menu n'est jamais affiché.

## Activer Director au démarrage de l'application

Lorsque cette option est cochée, Director s'ouvre immédiatement au démarrage de QX Live. Si cette option n'est pas activée, vous pouvez toujours ouvrir Director à tout moment avec la touche ‘D’ *(remarque : cette option n'est disponible que dans l'édition Ultimate)*.

## Avancer automatiquement à la question suivante

Avec cette option, vous pouvez faire passer Live à la question suivante sans intervention. Ainsi, si vous avez une série de questions à choix multiples à présenter à votre public sans être présent, c'est l'option à utiliser. Avec ‘Délai (sec)’, vous définissez le temps entre les questions.

## Désactiver automatiquement les joueurs qui ne répondent pas

Lorsque cette option est activée, le système désactive automatiquement les joueurs qui n'ont pas répondu à un certain nombre de questions d'affilée (ce qui signifie qu'ils ont probablement quitté le quiz). Indiquez le nombre de questions après ‘Après’.

## Enregistrer automatiquement toutes les manettes configurées et passer l'écran d'enregistrement

Normalement, le public doit s'inscrire au début d'une session. Ainsi, le système sait quels keypads participent et peut terminer une question une fois toutes les réponses reçues. Si ce processus d'inscription est gênant, vous pouvez activer cette option, et le système ignorera l'écran d'inscription et inscrira tous les keypads configurés. Par exemple, si vous avez défini la configuration des appareils sur ‘1-100’, les keypads 1 à 100 seront tous inscrits.

## Autoriser le 'second dans l'ordre' à répondre à la question de rapidité après une mauvaise réponse

Lorsque cette option est activée, le système permet successivement à tous les joueurs qui ont répondu à une question ouverte (dans les 2 secondes suivant la première réponse) de donner une réponse, jusqu'à ce qu'une bonne réponse ait été donnée. Si elle n'est pas activée, seul le premier joueur peut répondre, après quoi le système rouvre la main à tous les joueurs (sauf ceux qui ont déjà donné une mauvaise réponse).

## Redémarrer automatiquement le quiz

Cette option permet de redémarrer automatiquement le quiz un certain nombre de secondes (‘Délai (sec)’) après avoir atteint l'écran de score final, ce qui vous permet de créer un quiz autonome ne nécessitant pas la présence d'un animateur de quiz.

## Mettre en évidence la bonne réponse dans le tableau de la réponse

Si vous ne souhaitez pas que la bonne réponse soit mise en évidence dans le graphique des réponses, désactivez ce paramètre. Cela peut être utile, par exemple, lorsque vous voulez d'abord vérifier avec le public combien de réponses il y a eu pour chaque réponse, sans mettre en évidence la bonne.

## Toujours faire défiler le décompte jusqu'au bout

Si vous souhaitez que l'horloge tourne pendant toute la durée spécifiée, que tout le monde ait déjà répondu ou non, cochez cette option (lorsque l'option est désactivée, l'horloge s'arrête dès que tout le monde a répondu). Si vous préférez une durée de compte à rebours constante, cochez cette option.

## Permettre aux joueurs de réviser leur réponse

Lorsque vous cochez cette option, les joueurs peuvent modifier leur réponse tant que le compte à rebours est en cours. Une diapositive peut remplacer ce paramètre dans Studio : vous pouvez ainsi autoriser ou interdire la modification de la réponse pour une seule question.

## Ne pas afficher les scores pour les questions les plus rapides

Par défaut, le système affiche les points gagnés ou perdus pour les questions de type doigt le plus rapide. Pour créer plus de suspense, vous pouvez activer cette option afin que les points d'un joueur ne soient connus qu'à l'affichage du classement.

## Utilisez le? bouton de la télécommande présentateur pour passer avec Microsoft PowerPoint

Pour les utilisateurs qui souhaitent mélanger QuizXpress et des présentations PowerPoint, cette fonction permet de basculer entre l'écran PowerPoint et QuizXpress à l'aide du bouton ‘?’ de la télécommande de présentation.

## Retirer le panneau supérieur lors des réponses pour éviter tout chevauchement

Dans certaines situations (question ouverte, vote avec retour individuel), la diapositive remonte lorsqu'un joueur buzze, ce qui la fait chevaucher le panneau supérieur. Ce paramètre fait temporairement disparaître le panneau supérieur pour éviter ce chevauchement.

!!! note

    L'option permettant d'afficher un par un les trois premiers sur l'écran des scores finaux a été déplacée dans l'[onglet Tableaux d'affichage](scoreboards-tab.md).
