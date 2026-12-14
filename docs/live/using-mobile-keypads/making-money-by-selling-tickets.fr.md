# Gagner de l'argent en vendant des billets

Avec des billets électroniques, seuls les joueurs munis d'un code de billet valide peuvent rejoindre votre quiz. Cela fonctionne avec le keypad web sur buzzerpad et avec l'application Smart Buzzer, par exemple pour générer des revenus avec des quiz (en ligne).

La vente des billets relève de votre responsabilité. Plusieurs plugins de boutique en ligne vous permettent de vendre des billets sur votre propre boutique, ou vous pouvez utiliser une plateforme de billetterie en ligne telle que <https://www.tickettailor.com/>. QuizXpress a seulement besoin d'un simple fichier texte contenant les codes des billets.

## Le fichier des billets

1. Créez un fichier texte nommé *tickets.txt* dans le même dossier que votre quiz. (Si Windows masque les extensions de fichier et que le fichier s'appelle finalement *tickets.txt.txt*, cela fonctionne aussi.)
2. Mettez un billet par ligne. Les majuscules et minuscules n'ont pas d'importance.
3. Démarrez Quiz Show : il envoie les billets au serveur au démarrage du quiz.

Une ligne peut comporter jusqu'à trois parties, séparées par une virgule, un point-virgule ou une espace :

| Ligne | Signification |
|---|---|
| `AG1234F` | Un billet pour un joueur. |
| `AG1234F, 5` | Un billet que 5 joueurs peuvent utiliser en même temps. |
| `AG1234F, 5, Marketing` | Un billet pour 5 joueurs, placés dans le groupe ‘Marketing’. |

Les lignes qui commencent par `//` sont des commentaires et les lignes vides sont ignorées. Comme une espace sépare aussi les parties, les noms de groupe du fichier des billets ne doivent pas contenir d'espaces : une ligne de plus de trois parties est ignorée.

Exemple :

```
// tickets sold on 12 December
AG1234F
BK5521Q, 2
TEAM01, 6, Marketing
TEAM02, 6, Sales
```

Un billet ne peut être utilisé que par un seul joueur à la fois (ou par le nombre de joueurs indiqué sur sa ligne) : les joueurs ne peuvent donc pas partager leurs billets. Un joueur qui quitte le quiz et le rejoint sur le même téléphone conserve son billet.

## Groupes à partir des billets

Un billet avec un groupe place automatiquement le joueur dans ce groupe : il n'a pas à en choisir un. Cela s'applique lorsque vous n'avez pas défini de groupes dans Quiz Setup. Si vous avez défini des groupes (voir [Jouer en groupes](../../setup/setting-up-mobile-keypad-support.md#jouer-en-groupes)), les joueurs choisissent eux-mêmes leur groupe, dans la fenêtre où ils saisissent leur billet.

## Ce que voient les joueurs

Lorsqu'un joueur appuie sur ‘GO’, le téléphone demande le billet : ‘Billet requis’, *Ce quiz nécessite un ticket d'accès. Veuillez saisir votre ticket:*. Avec des groupes, la fenêtre s'appelle ‘Billet et équipe’ et contient aussi la liste des groupes.

- Un billet absent du fichier donne *Ce billet n'est pas valide. Veuillez vous assurer d'avoir entré le bon ticket.* Après trop de tentatives erronées, le joueur doit attendre avant de réessayer.
- Un billet déjà utilisé par le nombre maximal de joueurs autorisé donne *Ce ticket est déjà utilisé par*, suivi du nom du joueur et du numéro de son keypad.

Vous pouvez aussi mettre le billet dans le lien vers le keypad web (`ticket=AG1234F`), ou afficher un champ de billet sur l'écran de connexion (`tickets=1`). Voir [Personnaliser l'apparence du site web buzzerpad](branding-the-buzzerpad-website.md#personnaliser-avec-des-parametres-durl).

Le billet utilisé par chaque joueur apparaît dans la colonne ‘Ticket’ de la [vue des équipes](../quizxpress-director/the-teams-view.md) de QuizXpress Director, ainsi que dans les résultats de l'Analyzer.

## Mettre à jour les billets pendant le quiz

Vous pouvez ajouter des billets pendant le quiz, par exemple si vous en vendez au dernier moment :

1. Enregistrez la nouvelle version de *tickets.txt*.
2. Dans QuizXpress Director, ouvrez l'onglet Mobile et cliquez sur ‘Mettre à jour les billets’.

Quiz Show indique ‘*n* tickets téléchargés sur le serveur.’
