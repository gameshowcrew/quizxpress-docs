# Mode de récupération de QuizXpress Live

Pour éviter de perdre des données ou de devoir redémarrer le quiz en cas de panne du système, QuizXpress Live dispose d'un mécanisme de récupération intégré. Après chaque question terminée, le système enregistre tout son état interne sur le disque dans un fichier d'instantané, y compris les scores, les données d'attribution des buzzers, la question en cours, etc.

Le fichier d'instantané est supprimé lorsque l'application se termine *normalement*. Si le système s'arrête *anormalement* pour une raison quelconque, le fichier reste en place et est détecté au prochain démarrage de QuizXpress Live. Une question vous est alors posée :

![Boîte de dialogue de récupération d'un instantané](../assets/images/snapshot-recovery-dialog.webp){ width="410" loading=lazy }

Si vous répondez ‘Oui’, le système recharge l'instantané et vous pouvez reprendre là où vous vous étiez arrêté. Si vous répondez ‘Non’, le système démarre normalement et l'instantané est supprimé. ‘Annuler’ ferme QuizXpress Live et conserve l'instantané, ce qui vous permet de décider plus tard. Si le quiz utilise des keypads mobiles, la question indique aussi le code PIN et le serveur de la session qui sera poursuivie. Quoi qu'il arrive, vous n'avez donc pas à importuner votre public en rejouant une partie de votre quiz.

!!! note
    Le mode de récupération n'est pas actif lorsque vous testez votre quiz depuis QuizXpress Studio (‘Test’ ou ‘Tester la question actuelle’) : un test n'écrit pas d'instantané. Pour un vrai public, lancez le quiz avec ‘Jouer la Production’ dans QuizXpress Studio, en double-cliquant sur le fichier .qx, ou en démarrant QuizXpress Live et en sélectionnant le fichier.

## Sans la question

Deux [options de ligne de commande](../live/command-line-options.md) modifient ce comportement :

- `-nosnapshot` n'écrit pas d'instantané et n'en recherche pas ; la question n'est donc jamais posée.
- `-suppressdialogs` ne pose pas la question et démarre le quiz depuis le début.

Un skin personnalisé peut aussi répondre à la question à votre place, avec le paramètre `load-snapshot` de son élément `behaviour` : `Prompt` pose la question (par défaut), `Restore` reprend toujours à partir de l'instantané, et `Discard` démarre toujours depuis le début et supprime l'instantané. Par exemple :

```xml
<behaviour load-snapshot="Restore" />
```

Voir [Skinning](skinning/index.md) pour créer un skin personnalisé.

## Continuer sur un autre ordinateur avec une clé USB

L'instantané est enregistré sur l'ordinateur qui exécute le quiz, ce qui ne sert à rien si cet ordinateur tombe lui-même en panne. QuizXpress Live peut donc aussi conserver une copie de l'instantané sur une clé USB. En cas de panne, vous branchez la clé sur un second ordinateur et vous y poursuivez le quiz, avec les scores tels qu'ils étaient.

### Préparer la clé USB

1. Créez un dossier nommé ‘QuizXpress’ à la racine d'une clé USB (par exemple ‘E:\QuizXpress’).
2. Branchez la clé sur l'ordinateur qui exécute le quiz et laissez-la en place pendant le show.

C'est tout : il n'y a aucun paramètre à activer. Chaque fois que QuizXpress Live enregistre un instantané, il le copie aussi dans ce dossier. Vous pouvez même brancher la clé pendant que le quiz est en cours ; la copie est alors effectuée à la question suivante. Pour vérifier que cela fonctionne, regardez dans le dossier après la première question : il doit contenir un fichier portant le nom de votre quiz et se terminant par ‘.qxsnapshot’.

!!! note
    Utilisez une clé USB ordinaire. Windows considère généralement les disques durs et SSD externes comme des disques fixes, et QuizXpress Live les ignore. Ne branchez qu'une seule clé contenant un dossier ‘QuizXpress’.

### Préparer le second ordinateur

À faire avant l'événement :

- Installez la même version de QuizXpress et assurez-vous qu'elle est [activée](../installation/licensing.md).
- Copiez-y le fichier du quiz. Il doit s'agir d'une copie exacte portant **exactement le même nom de fichier**, car l'instantané est recherché d'après le nom du quiz. Si votre quiz utilise des sons ou des vidéos liés, copiez-les également, ou utilisez un [quiz empaqueté](../studio/other-functionality/packing-and-unpacking-a-quiz.md) sur les deux ordinateurs.
- Transférez vos paramètres avec les boutons ‘Exporter’ et ‘Importer’ de [QuizXpress Setup](../setup/index.md).

La clé USB ne reçoit que l'instantané, pas le quiz lui-même. Vous pouvez bien sûr placer une copie du quiz sur la même clé.

### En cas de panne de l'ordinateur

1. Retirez la clé USB de l'ordinateur en panne et branchez-la sur le second ordinateur. Si vous utilisez des buzzers ou des keypads avec un récepteur, déplacez aussi le récepteur.
2. Lancez le quiz sur le second ordinateur en double-cliquant sur le fichier .qx ou avec ‘Jouer la Production’ dans QuizXpress Studio.
3. QuizXpress Live trouve l'instantané sur la clé et vous demande si vous voulez poursuivre la session précédente. Répondez ‘Oui’.

Le quiz reprend à la question où il s'était arrêté. Laissez la clé en place : le second ordinateur y tient désormais l'instantané à jour.

!!! warning
    Ne répondez pas ‘Non’ par erreur : cela supprime l'instantané de la clé USB.

### Joueurs avec des keypads mobiles

Les joueurs équipés d'un téléphone ou d'une tablette n'ont rien à faire. Le second ordinateur poursuit la même session sur le serveur : le code PIN reste le même, les téléphones restent connectés et chacun conserve son score. Pour cela :

- Le second ordinateur doit être connecté à Internet, avec les keypads mobiles activés et le serveur Wi-Fi local désactivé dans QuizXpress Setup. L'adresse du serveur et la plage de numéros d'appareil sont reprises de l'instantané.
- La licence du second ordinateur doit autoriser le même nombre de keypads mobiles.
- Le quiz doit avoir été lancé il y a moins de quatre heures.
- Laissez le quiz fermé sur l'ordinateur en panne. Si vous y poursuivez l'ancienne session, il reprend la session au second ordinateur.

!!! note
    Avec le serveur Wi-Fi local, la session est perdue avec l'ordinateur sur lequel elle tournait ; les joueurs doivent donc se reconnecter. Il en va de même si l'une des conditions ci-dessus n'est pas remplie : le quiz reçoit alors un nouveau code PIN. Les scores sont associés aux numéros de keypad, et ceux-ci sont redistribués dans l'ordre où les joueurs se connectent ; un joueur peut donc se retrouver avec le score de quelqu'un d'autre. Avant de laisser les joueurs se connecter, ouvrez la [vue Joueurs / Equipes](../live/quizxpress-director/the-teams-view.md) dans QuizXpress Director et prenez une photo des noms et des scores. Corrigez ensuite les scores si nécessaire avec ‘Edit Scores’.

Les keypads et buzzers physiques conservent leur propre numéro ; leurs scores sont donc toujours corrects.

### Après le show

Lorsque le quiz se termine normalement, l'instantané est également supprimé de la clé USB. L'ordinateur en panne peut encore avoir son propre instantané : s'il vous propose de poursuivre l'ancienne session au prochain démarrage de ce quiz, répondez ‘Non’. Les instantanés sur l'ordinateur expirent au bout de quatre jours. Un instantané sur une clé USB n'expire pas ; supprimez donc les anciens fichiers ‘.qxsnapshot’ de la clé avant votre prochain événement.
