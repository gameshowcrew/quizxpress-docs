# L’écran du score final

Lorsque la dernière diapositive est terminée, il est temps d’annoncer les résultats finaux. Le tableau des scores final utilisé se règle dans l’[onglet Tableaux d’affichage](../../setup/scoreboards-tab.md#tableau-des-scores-final) de Quiz Setup : l’écran de score final ‘Classique’ ou le ‘Scoreboard de révélation’.

## Classique

Un roulement de tambour retentit et les trois meilleures équipes sont présentées une par une.

![](../../assets/images/image434.webp){ loading=lazy }

Les boutons en bas de l’écran permettent de parcourir la liste des scores : un écran en avant ou en arrière, ou directement au premier ou au dernier écran. La flèche circulaire fait défiler la liste automatiquement toutes les quelques secondes. Le bouton avec la croix ferme QuizXpress Live (vous pouvez aussi survoler avec la souris le coin supérieur droit de l’écran).

Lorsque QuizXpress Director est ouvert, ces boutons ne sont pas affichés. Utilisez alors les boutons de Director, le clavier ou la télécommande.

| Touche | Fonction |
|---|---|
| Espace | Suivant : affiche l’écran suivant de la liste. |
| Page suivante / Page précédente | Un écran en avant ou en arrière. |
| Début / Fin | Le premier ou le dernier écran. |
| G / I | Les scores des groupes ou les scores individuels, lorsque les joueurs sont répartis en groupes. |

Pour créer plus de suspense, cochez ‘Afficher les trois meilleures équipes dans l’ordre 3-2-1 en appuyant sur Suivant sur l’écran des scores finaux’ dans l’[onglet Tableaux d’affichage](../../setup/scoreboards-tab.md#tableau-des-scores-final) de Quiz Setup (disponible uniquement pour le tableau des scores Classique) :

![](../../assets/images/image435.webp){ width="341" loading=lazy }

Aucun score n’est affiché au départ. Chaque appui sur ‘Next’ sur la télécommande, sur ‘Suivant (Espace)’ dans Director ou sur Espace révèle la troisième place, puis la deuxième, puis la première, puis le reste de la liste.

### Groupes

Lorsque les joueurs sont répartis en groupes (voir [Démographie](the-quiz-screen-voting-everybody-answers.md#demographic)), l’écran du score final affiche d’abord les scores des groupes. Basculez entre les scores des groupes et les scores individuels avec les deux boutons les plus à gauche en bas de l’écran : le bouton avec « deux têtes » affiche les scores des groupes, et le bouton avec « une personne »/« deux personnes » bascule entre les scores individuels et ceux des groupes.

![](../../assets/images/image436.webp){ loading=lazy }

## Scoreboard de révélation

Le Scoreboard de révélation fait monter le suspense en dévoilant le classement une place à la fois, du bas jusqu’au gagnant. Il peut défiler tout seul ou attendre votre signal à chaque place, et il peut afficher le top 3 sur un podium en plein écran. Ces choix se règlent dans l’[onglet Tableaux d’affichage](../../setup/scoreboards-tab.md#parametres-du-scoreboard-de-revelation) de Quiz Setup.

| Touche | Fonction |
|---|---|
| Espace | Révèle la place suivante. |
| Retour arrière | Recommence la révélation depuis le début. |
| Entrée | Reprend le défilement automatique après un arrêt. |

| | |
|---|---|
| ![Scoreboard de révélation : places 6 à 4](../../assets/images/revealing-scoreboard.webp){ loading=lazy } | ![Scoreboard de révélation : le top 3 en plein écran](../../assets/images/revealing-scoreboard-top3.webp){ loading=lazy } |

Lorsque les joueurs sont répartis en groupes, le Scoreboard de révélation affiche d’abord les totaux des groupes. Les boutons ‘Classement par groupe’ et ‘Classement individuel’ de QuizXpress Director permettent de basculer entre les deux.

## Terminer ou redémarrer automatiquement

Avec les deux tableaux des scores finaux, le quiz peut se terminer ou redémarrer tout seul :

- ‘Redémarrer automatiquement le quiz’ dans l’[onglet Advanced](../../setup/other-settings-the-advanced-tab-page.md#redemarrer-automatiquement-le-quiz) de Quiz Setup redémarre le quiz après le délai défini.
- Les options de ligne de commande `-autoexit` (avec `-autorun`) et `-autorewind` ferment QuizXpress Live ou redémarrent le quiz. Voir [Options de ligne de commande](../command-line-options.md).
