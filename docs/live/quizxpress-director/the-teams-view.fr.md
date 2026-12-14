# La vue Joueurs / Equipes

L’onglet ‘Joueurs / Equipes’ donne un aperçu de tous les joueurs/équipes actuellement actifs dans le système. Vous voyez leur nom, le groupe (facultatif) auquel ils appartiennent, le boîtier attribué, le score, la dernière réponse, le temps total passé à répondre et si le joueur est activé. Les joueurs sont classés par score ; à score égal, le temps total passé sur l’ensemble des questions les départage. Cliquez sur un en-tête de colonne pour trier sur cette colonne.

![](../../assets/images/image443.webp){ width="592" loading=lazy }

Deux colonnes n’apparaissent que lorsqu’elles sont utilisées :

- **Avatar** – la photo de profil qu’un joueur a choisie sur un buzzer mobile ou web. Pointez une photo pour la voir en plus grand, avec un bouton ‘Rejeter Avatar’ en dessous.
- **Ticket** – le billet de chaque joueur, lorsque vous [vendez des billets](../using-mobile-keypads/making-money-by-selling-tickets.md) pour la session.

## Trouver un joueur

Avec beaucoup de joueurs, utilisez les champs de recherche au-dessus de la liste : ‘Rechercher des joueurs…’ filtre sur le nom, ‘Rechercher des groupes…’ sur le groupe. Saisissez une partie du texte ; les majuscules et minuscules n’ont pas d’importance. Pour un filtre plus précis, saisissez une expression régulière entre barres obliques : par exemple, `/^[^0-9]*$/` trouve les noms sans chiffre. Tant qu’un filtre est actif, la barre indique combien de joueurs sont affichés, par exemple ‘3 sur 20’. Appuyez sur Échap ou cliquez sur le bouton d’effacement pour afficher de nouveau tous les joueurs.

## Barre d’outils

- **Rafraîchir** – recharger la liste.
- **Désactiver** / **Activer** – désactiver ou activer le ou les joueurs sélectionnés. Un joueur désactivé ne peut pas répondre, mais reste dans les récapitulatifs des scores.
- **Désactiver les autres** – désactiver tous les autres joueurs, pour que seuls le ou les joueurs sélectionnés puissent répondre.
- **Editer** – modifier le joueur sélectionné dans la fenêtre ‘Editer les données du joueur’ (voir ci-dessous). Un double-clic sur un joueur fait la même chose. Si plusieurs joueurs sont sélectionnés, la fenêtre ‘Modifier les joueurs / équipes’ s’ouvre (voir ci-dessous).
- **Ajouter une Equipe** – ajouter un joueur/une équipe pendant le quiz, dans la même fenêtre. C’est pratique lorsqu’un nouveau joueur arrive alors que le show est déjà en cours. Si le boîtier est hors de la plage de la configuration actuelle du récepteur (par exemple le boîtier 105 alors que votre configuration de boîtiers est ‘1-100’), Director propose d’étendre la plage ; le récepteur redémarre alors.
- **Retirer Equipe** – supprimer le joueur/l’équipe sélectionné(e). Contrairement à la désactivation, le joueur est supprimé définitivement : il n’apparaît plus dans les récapitulatifs des scores.
- **Annuler la dernière question** – annuler les modifications de score de la dernière question, par exemple si le quiz contient une erreur.
- **Edit Scores** – modifier les scores de tous les joueurs dans un tableau :

    ![](../../assets/images/image446.webp){ width="229" loading=lazy }

- **Réinitialiser les scores** – remettre à 0 tous les scores et le temps total passé.
- **Importer** – importer les joueurs, leurs scores et éventuellement leurs boîtiers d’une session précédente. Disponible uniquement sur l’écran d’accueil. Après l’import, l’écran d’enregistrement des boîtiers est sauté.
- **Afficher carte de bingo** – pendant une manche de Bingo, afficher la carte de Bingo du joueur sélectionné. Les cases jouées sont marquées en vert ; vous ne voyez pas les cases que le joueur a cochées.

    ![](../../assets/images/image445.webp){ width="201" loading=lazy }

## Modifier un joueur

La fenêtre ‘Editer les données du joueur’ contient le nom (‘Nom’), le groupe (‘Groupe’), le boîtier (‘Boîtiers’) et le score (‘Score’) du joueur, les numéros ‘Contrôleur Galaxy’ et ‘Tableau des scores’ (uniquement lorsque des appareils Galaxy ou des tableaux de scores sans fil sont activés), et les ‘Remarques’ (les notes saisies pour l’équipe dans Quiz Setup). Le boîtier d’un joueur mobile ne peut pas être modifié.

![](../../assets/images/image444.webp){ width="355" loading=lazy }

## Modifier plusieurs joueurs à la fois

Sélectionnez plusieurs joueurs avec Maj+clic et/ou Ctrl+clic, puis cliquez sur ‘Editer’ pour ouvrir ‘Modifier les joueurs / équipes’ :

![](../../assets/images/image447.webp){ width="478" loading=lazy }

Saisissez un nom de groupe (ou sélectionnez un groupe existant dans la liste) pour placer les joueurs sélectionnés dans un groupe, ou remplissez ‘Addition de Score’ pour leur ajouter ou retirer des points à tous.

## Menu contextuel

Faites un clic droit sur un joueur pour ces commandes :

- **Activer**, **Désactiver**, **Désactiver les autres**, **Tout activer** (active tous les joueurs).
- **Modifier**, **Supprimer**.
- **Ajouter des points** / **Soustraire des points** – chacun avec un sous-menu de valeurs prédéfinies (1, 2, 5, 10, 25, 50, 100), utile pour des activités en dehors du quiz. Une fois une valeur utilisée, elle est aussi proposée directement en haut du menu (par exemple ‘Ajouter 5 points’), comme raccourci.
- **Ajouter des points et animer** / **Soustraire des points et animer** – la même chose, avec une grande coche verte ou une grande croix rouge au centre de l’écran du quiz.
- **Vote** – pendant le compte à rebours d’une question à choix multiple : saisir une réponse pour le joueur, par exemple pour faire un test.
- **Buzzez !**, **Buzz & Correct**, **Buzz & Incorrect** – pendant le compte à rebours d’une question ouverte (fastest finger) : faire buzzer le joueur, et éventuellement juger sa réponse aussitôt.
- **Rôtissage IA doux** / **Rôtissage IA moyen** – si vous avez envie de vous amuser, laissez l’IA « charrier » publiquement un joueur après une mauvaise réponse, gentiment ou aussi méchamment qu’une IA en est capable. Le texte tient compte de la question, du nom du joueur et de la mauvaise réponse, et il est lu à voix haute avec une voix générée par IA.
- **Rejeter Avatar** – supprimer la photo de profil du joueur. Le joueur peut en choisir une nouvelle.
- **Bloquer l'avatar** – supprimer la photo de profil et ignorer les nouvelles photos de ce joueur.

!!! note
    Le charriage par IA nécessite 5 crédits IA (disponibles dans notre boutique) et une connexion Internet fonctionnelle.
