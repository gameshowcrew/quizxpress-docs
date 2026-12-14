# Options de ligne de commande

Vous pouvez démarrer QuizXpress Live (‘Quiz Show.exe’ dans le dossier du programme QuizXpress) depuis une fenêtre de commande, un fichier batch ou un raccourci, avec le fichier du quiz et une ou plusieurs options. Tapez les options exactement comme indiqué, en minuscules, chacune précédée d'un tiret. Mettez une valeur contenant des espaces entre guillemets droits.

Par exemple, pour démarrer un quiz en plein écran dans une fenêtre sans bordure :

```
"Quiz Show.exe" -windowed -borderless "C:\My quizzes\quiz1.qx"
```

## Démarrer le show

| Option | Effet |
|---|---|
| `-quickstart` | Ignore l'écran de bienvenue et l'écran de compte à rebours. |
| `-startwith=<n>` | Démarre le quiz à la diapositive numéro n, en comptant à partir de 1. Par exemple, `-startwith=5` démarre à la 5e diapositive. |
| `-settingsfile=<file>` | Charge les paramètres depuis ce fichier au lieu des paramètres actuels de Quiz Setup. Utile pour passer facilement d'une configuration à une autre, par exemple des compositions d'équipes, enregistrées avec le bouton ‘Exporter’ de [Quiz Setup](../setup/index.md). |
| `-preferredskin=<name>` | Le skin à utiliser lorsque le skin de Quiz Setup est réglé sur ‘Laisser Quiz Show choisir’. Studio transmet le skin préféré du quiz. Un skin choisi dans Quiz Setup l'emporte toujours. |
| `-language=<0, 1 or 2>` | Pour un quiz en deux langues : 0 affiche les deux langues, 1 uniquement la langue principale, 2 uniquement la langue secondaire. Remplace ‘Langue affichée’ dans l'[onglet Écrans](../setup/customizing-the-look-the-screens-tab-page.md) de Quiz Setup. |
| `-nosnapshot` | N'écrit aucun instantané de récupération et ne propose pas de reprendre à partir d'un instantané précédent. Voir [Mode de récupération](../advanced/quizxpress-live-recovery-mode.md). |
| `-production` | Démarre le quiz en mode production, comme ‘Jouer la Production’ dans Studio. |
| `-keepconnections` | Lorsque le quiz redémarre, les téléphones des joueurs n'en sont pas informés et restent donc connectés. |

## Fenêtre et écran

| Option | Effet |
|---|---|
| `-windowed` | Démarre dans une fenêtre normale, pour pouvoir continuer à utiliser d'autres applications. |
| `-borderless` | Avec `-windowed` : une fenêtre sans bordure ni barre de titre qui remplit l'écran, de sorte qu'elle ressemble au plein écran. Vous pouvez aussi passer à ce mode avec la touche M pendant le show. |
| `-location=<x;y;width;height>` | Démarre dans une fenêtre sans bordure à cette position et à cette taille, en pixels. Par exemple, `-location=0;0;1920;1080`. |
| `-screen=<name>` | Démarre sur ce moniteur, par exemple `-screen=DISPLAY2`. |
| `-forcedirectoron=<x;y;width;height>` | Ouvre QuizXpress Director au démarrage, sans bordure, à cette position et à cette taille. |
| `-nosplash` | N'affiche pas d'écran de démarrage pendant le lancement de QuizXpress Live. |
| `-nomirror` | N'affiche pas de reflet sur l'écran de bienvenue. |
| `-showfps` | Affiche le nombre d'images par seconde, pour mesurer les performances. |
| `-preload` | Charge toutes les images, tous les sons et toutes les vidéos du quiz au démarrage, au lieu de les charger quand ils sont nécessaires. À n'utiliser que si vous constatez des ralentissements pendant le quiz : cette option demande beaucoup de mémoire et ne convient donc pas aux grands quiz. |

## Exécutions sans surveillance

| Option | Effet |
|---|---|
| `-autorun` | Simule un public : des joueurs virtuels répondent à chaque question et le quiz avance tout seul, pour que vous puissiez vérifier tout le quiz sans l'animer. |
| `-autoexit` | Avec `-autorun` : ferme QuizXpress Live après l'écran des scores finaux. |
| `-autorewind` | Redémarre le quiz à partir de l'écran de bienvenue après l'écran des scores finaux. |
| `-replay=<file>` | Rejoue le quiz avec les réponses enregistrées dans ce fichier de résultats (le fichier XML utilisé par l'[Analyzer](../analyzer/index.md)). Implique `-autorun`. |
| `-silent` | Ne joue aucun son. |
| `-suppressdialogs` | N'affiche aucune boîte de dialogue : pas de vérificateur de lancement (ses messages vont dans le fichier journal), pas de question pour reprendre à partir d'un instantané, et aucun autre message. Pour les exécutions sans personne devant l'ordinateur. |
| `-suppresswillexpiredialog` | N'affiche pas le message indiquant que votre licence va bientôt expirer. |
| `-scorefile=<file>` | Écrit les résultats dans ce fichier CSV à la fin du quiz : les réponses, les scores et les temps de chaque équipe. Sur les questions à réponses multiples, chaque réponse choisie est comptée. |
| `-singleuser=<name>` | Démarre QuizXpress Live pour un seul joueur portant ce nom. QuizXpress Solo utilise cette option. |
