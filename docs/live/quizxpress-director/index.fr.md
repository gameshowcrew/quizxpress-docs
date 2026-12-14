# QuizXpress Director

QuizXpress Director est un outil qui vous offre un contrôle avancé du show de quiz en cours. Il dispose de sa propre interface, que vous pouvez afficher sur votre écran principal pendant que le show tourne sur le vidéoprojecteur, le téléviseur ou l’écran LED connecté. Pour cela, configurez votre bureau Windows en « mode étendu » (appuyez sur la touche Windows + P et choisissez « Étendre »).

![](../../assets/images/image441.webp){ loading=lazy }

L’interface de QuizXpress Director se compose d’une zone de commandes (panneau de gauche), qui liste tous les boutons de commande disponibles à ce moment, et d’une série d’onglets, chacun avec sa propre fonction.

## Ouvrir Director

Il existe deux façons d’ouvrir la fenêtre Director :

1. Cochez « Activer Director au démarrage de l'application » sur l’onglet « Avancé » de Quiz Setup pour ouvrir Director à chaque démarrage du show. Voir [Activer Director au démarrage de l'application](../../setup/other-settings-the-advanced-tab-page.md#activer-director-au-demarrage-de-lapplication).
2. À tout moment pendant le show, appuyez sur la touche « D ».

Dans une configuration à plusieurs écrans, Director s’ouvre sur l’écran opposé à celui du show. Si votre show tourne sur le vidéoprojecteur et que vous avez étendu votre bureau dans Windows, Director s’ouvre donc sur l’écran de votre ordinateur portable. Vous pouvez aussi choisir explicitement l’écran du show dans Quiz Setup (section « Écrans »).

Vous pouvez fermer Director à tout moment si vous n’en avez plus besoin, et le rouvrir avec la touche « D ».

!!! note
    Si vous avez lancé un mini-jeu depuis Director, terminez ce jeu avant de fermer Director, sinon vous en perdez le contrôle.

## La zone de commandes

Le panneau de gauche liste les commandes disponibles à ce moment, comme « Suivant (Espace) », « Graphique (C) » ou « Scores (S) ». La liste change au fil du quiz.

Lorsqu’un script de diapositive écrit dans la console des scripts ou échoue, un bouton « Script » avec le nombre d’erreurs apparaît parmi les boutons de commande. Cliquez dessus pour ouvrir la console des scripts. Voir [Tester et déboguer](../../advanced/scripting/debugging.md#pendant-un-show).

Faites un clic droit sur les boutons de commande pour accéder à ces options :

| Option | Fonction |
|---|---|
| « Thème » | Couleurs « Clair », « Sombre » ou « Automatique (comme Windows) » pour Director. Voir [Thème et options de Director](quizxpress-director-dark-mode.md). |
| « Animations des diapositives » | Joue les [animations d’entrée](../../studio/other-functionality/entrance-animations.md) de la question et des réponses définies dans Quiz Studio. Activé par défaut ; décochez l’option pour afficher les diapositives sans elles. |
| « Erreurs de script » | La visibilité de la console des scripts, et « Ouvrir la console des scripts ». Voir [Tester et déboguer](../../advanced/scripting/debugging.md#pendant-un-show). |

## Les onglets

| Onglet | Contenu | Quand il est affiché |
|---|---|---|
| [« Questions »](the-questions-view.md) | Aperçu du quiz chargé et commandes pour naviguer entre les diapositives | Toujours |
| [« Joueurs / Equipes »](the-teams-view.md) | Aperçu de tous les joueurs/équipes et de leurs scores | Toujours |
| [« Score manuel »](the-manual-scoring-view.md) | Boutons pour ajouter ou retirer rapidement des points à un ou plusieurs joueurs | Toujours |
| [« Réponses »](the-responses-view.md) | Aperçu des réponses en temps réel | Pas avec un skin papier |
| [« Analyzer »](the-analyzer-view.md) | Les réponses et les points de chaque question jouée jusqu’ici | Pas avec un skin papier |
| [« Scores de la série »](the-round-scores-view.md) | Scores et gagnants par manche | Uniquement si le quiz contient une diapositive de fin de manche |
| [« Modules »](the-extensions-view-mini-games-and-plugins.md) | Mini-jeux et plugins installés, avec des commandes pour les démarrer, les arrêter et les configurer | Pas dans l’édition Home ni en mode headless |
| [« Lecteur Media »](the-media-player-tab.md) | Fichiers multimédias (sons, vidéos, images) à lire ou à afficher, ainsi qu’une [table de sons](the-media-player-tab.md#la-table-de-sons) pour lire des fichiers en un clic | Toujours |
| [« Mobile »](the-mobile-tab.md) | Appareils mobiles connectés et commandes pour gérer les connexions mobiles | Uniquement si les claviers mobiles sont activés dans Quiz Setup |
| « Chat » | Messages de chat des joueurs, et vos réponses. Voir [Chat instantané](the-mobile-tab.md#chat-instantane) | Lorsque vous ouvrez le chat dans l’onglet Mobile ou qu’un joueur envoie un message |
| [« Matériel »](the-hardware-tab.md) | État de connexion des récepteurs des buzzers/boîtiers, des tableaux de scores et des appareils Galaxy | Uniquement si un système de buzzers, des tableaux de scores sans fil ou des appareils Galaxy sont configurés dans Quiz Setup ; pas en mode headless |
| [« Galaxy »](the-galaxy-tab.md) | Commande manuelle des appareils LED Galaxy | Uniquement si les appareils Galaxy sont activés dans Quiz Setup ; pas en mode headless |

### Onglets d’une diapositive

Certaines diapositives ajoutent leur propre onglet pendant qu’elles sont jouées :

| Onglet | Diapositive | Plus d’informations |
|---|---|---|
| « Number Bingo », « Trivia Bingo » ou « Emoji Bingo » | Manche de Bingo. L’onglet s’ouvre de lui-même au début de la manche ; si Director est sur le même écran que le show, il s’ouvre sur cet onglet dès que vous ouvrez Director. Il liste les boules tirées, vérifie les cartes papier et accorde un Bingo. | [Manche de Bingo](../../studio/slide-and-game-formats/bingo-round.md#jouer-une-partie-de-bingo) |
| « Trivia Feud » | Trivia Feud. Révélez des réponses, affichez une croix, donnez les points à l’équipe qui joue, définissez un multiplicateur de points ou tirez deux équipes au hasard. | [Trivia Feud](../../studio/slide-and-game-formats/trivia-feud.md#mode-manual) |
| « Reveal Word Game » | Jeu de mots en commande manuelle. Révélez des lettres, une voyelle, une consonne, un mot ou tout, et choisissez le joueur. | [Jeu de mots](../../studio/adding-multimedia-content/word-game.md) |

## Statistiques de vote

À la fin d’une question avec vote, une barre en bas de la fenêtre indique combien de joueurs ont répondu correctement (vert), n’ont pas voté et ont répondu incorrectement (rouge). Fermez-la avec la croix à droite ; elle disparaît aussi lorsque vous passez à la diapositive suivante. La barre n’est pas affichée pour les manches de Bingo, les questions Nearest Wins et avec les skins papier.

![La barre des statistiques de vote en bas de Director](../../assets/images/director-vote-statistics.webp){ loading=lazy }

## Messages dans Director

Director affiche certains messages dans une barre en haut de sa fenêtre, jamais sur l’écran projeté :

- « Quiz Show manque de mémoire » : redémarrez Quiz Show à un moment opportun, par exemple entre deux manches. Il peut reprendre là où vous vous étiez arrêté, avec les scores.
- « Le nouveau thème sera utilisé à la prochaine ouverture du Director. » : affiché après un changement de thème.

Fermez une barre avec sa croix.

## Application Mobile Director

Il existe aussi une application mobile, Mobile Director (« QuizXpress Director » dans les magasins d’applications), qui offre en grande partie les mêmes fonctions. Elle vous permet de piloter le quiz depuis votre téléphone ou votre tablette, pour vous déplacer et interagir plus librement avec votre public. Connectez-la avec « Jumeler avec télécommande » dans l’[onglet Mobile](the-mobile-tab.md). Voir [Application de télécommande – Mobile Director](../using-mobile-keypads/using-the-mobile-apps.md#application-de-telecommande-mobile-director).
