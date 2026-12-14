# L’écran d’enregistrement des keypads et buzzers

L’écran d’enregistrement détermine quels keypads ou buzzers participent au quiz. Chaque joueur appuie sur une touche pour s’enregistrer : QuizXpress Live sait ainsi combien de joueurs sont présents. Il a besoin de ce nombre pour terminer une question dès que tout le monde a répondu.

Il existe trois versions de l’écran d’enregistrement :

- La grille, jusqu’à 150 keypads.
- Le compteur, au-delà de 150 keypads.
- Le carrousel d’attribution des buzzers Sony.

Les joueurs sur téléphone ou tablette sont enregistrés dès qu’ils rejoignent la partie ; s’ils ont une photo de profil, elle s’affiche sur leur case.

## La grille : jusqu’à 150 keypads

Chaque keypad a son propre numéro, que QuizXpress Live utilise pour identifier le joueur (par exemple keypad 1 : Équipe 1). Lorsque 150 keypads au maximum sont configurés dans l’[onglet Buzzers](../../setup/configuring-your-hardware-the-buzzers-tab-page.md) de Quiz Setup, une grille avec tous les numéros de keypads s’affiche.

Lorsqu’une touche est pressée sur un keypad, une coche apparaît dans la grille à son numéro.

Le bouton en bas de l’écran démarre le quiz. Les captures d’écran montrent l’écran avant que quiconque se soit enregistré, puis une fois que tout le monde s’est enregistré.

| ![](../../assets/images/image404.webp){ loading=lazy } | ![](../../assets/images/image405.webp){ loading=lazy } |
|---|---|

## Le compteur : plus de 150 keypads

Au-delà de 150 keypads, une grille devient difficile à lire. QuizXpress Live affiche alors à la place un compteur avec le nombre de keypads enregistrés. Le bouton en bas de l’écran démarre le quiz.

## Écran d’attribution des buzzers Sony

Un buzzer Sony n’a pas de numéro propre : les noms d’équipes que vous saisissez dans Quiz Setup ne peuvent donc pas être associés à un buzzer à l’avance. L’écran d’attribution résout ce problème : il affiche les noms des équipes un par un dans un carrousel, et lorsqu’une équipe voit son nom à l’avant, elle appuie sur son buzzer pour s’enregistrer.

![](../../assets/images/image403.webp){ width="605" loading=lazy }

En bas se trouvent deux boutons : la flèche circulaire réinitialise l’attribution pour recommencer, et le bouton de droite démarre le quiz.

Si ‘Equipes anonymes’ est coché dans l’[onglet Teams](../../setup/setting-up-teams-the-teams-tab-page.md) de Quiz Setup, les buzzers Sony utilisent la grille ou le compteur à la place.

## Touches

| Touche | Fonction |
|---|---|
| Espace, Entrée, B ou Page suivante | Démarre le quiz. |
| Échap ou F5 | Réinitialise l’enregistrement, pour que tout le monde puisse s’enregistrer à nouveau. |
| F1 | Enregistre d’un coup tous les keypads configurés dans Quiz Setup, pratique pour les tests. |

## Quand l’écran d’enregistrement est passé

L’écran d’enregistrement ne s’affiche pas :

- lorsque ‘Enregistrer automatiquement toutes les manettes configurées et passer l’écran d’enregistrement’ est coché dans l’[onglet Advanced](../../setup/other-settings-the-advanced-tab-page.md#enregistrer-automatiquement-toutes-les-manettes-configurees-et-passer-lecran-denregistrement) de Quiz Setup ;
- avec les systèmes de buzzers ‘Clavier’ et ‘Manette’ (Game port), dont l’attribution est fixe ;
- en mode headless, et avec un skin papier.

Dans ces cas, tous les keypads configurés sont enregistrés automatiquement.
