# L’onglet Lecteur Media

Cet onglet de Director affiche le lecteur multimédia de QuizXpress. Avec le lecteur multimédia, vous pouvez :

- Lancer une vidéo plein écran sur l’écran principal

- Afficher une image plein écran sur l’écran principal

- Lire un fichier MP3

- Présenter une image ou une vidéo promotionnelle sur les appareils mobiles avec ‘Afficher sur mobile’ (fichiers jusqu’à 5 Mo, voir [Promotions](../using-mobile-keypads/using-the-mobile-apps.md#promotions))

- Relire/reprendre la vidéo de la diapositive en cours

- Relire/reprendre le son de la diapositive en cours

- Régler le volume du lecteur de quiz

- Gérer une liste de fichiers multimédias

- Lire des fichiers en un clic depuis la [table de sons](#la-table-de-sons)

Lorsque vous ajoutez des fichiers à la liste, ils sont en réalité copiés dans le dossier local de données de l’application QuizXpress (chemin dans l’Explorateur : %AppData%\QuizXpress\Media). Cela évite les problèmes si les fichiers d’origine sont déplacés, supprimés, etc. Ainsi, si vous supprimez un fichier de la liste, il est supprimé du stockage de QuizXpress, mais le fichier d’origine reste intact.

![](../../assets/images/image454.webp){ width="605" loading=lazy }

## Rechercher dans la liste

Si vous avez beaucoup de fichiers multimédias, utilisez le champ de recherche au-dessus de la liste pour en trouver un rapidement. Saisissez une partie du nom d’un fichier et la liste n’affiche que les fichiers qui le contiennent : par exemple, 'chris' trouve à la fois 'Chris Rea - Driving home for christmas' et 'Band Aid 30 - Do They Know It's Christmas'. Les majuscules et minuscules n’ont pas d’importance. Appuyez sur Échap ou videz le champ pour afficher de nouveau tous les fichiers.

![Liste multimédia filtrée avec le champ de recherche](../../assets/images/media-player-search.webp){ width="605" loading=lazy }

Pendant que vous tapez dans le champ de recherche, des touches comme Espace, 'C' et 'S' vont dans le champ et ne déclenchent pas les raccourcis de Director. La recherche ne fait que filtrer la liste ; la table de sons conserve tous ses pads.

## La table de sons

À côté de la liste, l’onglet Lecteur Media comporte une table de sons : une grille de pads colorés et lumineux, comme les launchpads des DJ. Un clic sur un pad lance son son, sa vidéo ou son image : jingles, applaudissements et musiques d’entrée sont toujours à portée de main.

![Table de sons avec un pad en lecture et un pad en pause](../../assets/images/media-player-sound-board.webp){ loading=lazy }

- Le pad en cours de lecture s’illumine et affiche le temps restant ainsi qu’une barre de progression. Un pad en pause affiche un symbole de pause.
- Cliquez de nouveau sur un pad en lecture pour l’arrêter.
- Les pads inactifs affichent la durée de leur fichier.
- Cliquez sur un pad vide pour lui choisir un fichier.
- Lorsque le fichier d’un pad ne se trouve plus dans le dossier multimédia, le pad l’indique.

Cliquer sur un pad sélectionne aussi son fichier dans la liste : les boutons lecture, pause, arrêt et retour de la barre d’outils agissent alors sur ce fichier.

### Afficher la liste, la table de sons ou les deux

Utilisez les boutons 'Liste' et 'Table de sons' à droite de la barre d’outils pour afficher la liste, la table de sons ou les deux côte à côte. Au moins l’une des deux est toujours affichée. Lorsque les deux sont affichées, faites glisser la séparation entre elles pour donner plus de place à l’une ou à l’autre. Director mémorise votre choix.

### Placer des fichiers sur les pads

La première fois que vous ouvrez la table de sons, elle est remplie automatiquement avec vos fichiers multimédias. Pour l’organiser vous-même :

- Faites glisser un fichier de la liste sur un pad.
- Faites glisser des fichiers directement depuis l’Explorateur Windows sur un pad. Ils sont ajoutés à la liste multimédia (copiés dans le dossier multimédia, comme avec 'Ajouter des fichiers') et placés sur ce pad. Lorsque vous déposez plusieurs fichiers, les autres vont sur les pads vides suivants.
- Faites glisser un pad sur un autre pad pour les échanger.

Une fois que vous avez modifié la table vous-même, les nouveaux fichiers multimédias n’y sont plus ajoutés automatiquement. Utilisez 'Remplir les pads vides avec les fichiers multimédias' (voir ci-dessous) pour les ajouter.

![Table de sons à côté de la liste, avec le menu du pad](../../assets/images/media-player-sound-board-menu.webp){ loading=lazy }

### Options des pads et de la table

Faites un clic droit sur un pad pour :

- le lancer ou l’arrêter avec 'Lire' ou 'Arrêter'.
- 'Fichier' : choisir le fichier multimédia que lit le pad. Outre vos fichiers multimédias, un pad peut aussi piloter le son ou la vidéo de la diapositive en cours ('Son de la diapo' et 'Vidéo de la diapo').
- 'Libellé' : donner un nom court au pad, par exemple 'Applaudissements' plutôt qu’un long nom de fichier. Laissez le champ vide pour afficher de nouveau le nom du fichier.
- 'Couleur' : choisir une couleur, ou 'Automatique' pour colorer les pads par colonne.
- 'Vider le pad' : retirer le fichier du pad. Le fichier reste dans la liste multimédia.

Le même menu, également disponible par un clic droit sur la table autour des pads, propose des options pour toute la table :

- 'Taille de la grille' : de 3 × 4 à 8 × 8 pads. Les pads gardent leur place lorsque vous changez la taille.
- 'Clic sur un pad en cours de lecture' : choisir si un clic sur un pad en lecture l’arrête (par défaut), le redémarre, ou le met en pause et le reprend.
- 'Remplir les pads vides avec les fichiers multimédias' : place sur les pads vides les fichiers multimédias qui ne sont pas encore sur la table.
- 'Vider tous les pads' : vide la table. Vos fichiers multimédias sont conservés.

!!! note
    La table de sons est enregistrée sur cet ordinateur, à côté du dossier multimédia (%AppData%\QuizXpress\SoundBoard.xml) : elle est donc toujours là lors de votre prochain show. Lorsque vous supprimez un fichier de la liste multimédia, il est aussi retiré de ses pads.
