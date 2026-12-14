# Configurer le système

Les keypads mobiles fonctionnent dans l'un de deux modes : via l'un de nos serveurs sur internet (mode serveur), ou sur un réseau Wi-Fi local sans internet (mode Wi-Fi autonome). Vous choisissez le mode et tous les autres réglages dans Quiz Setup, voir [Configurer la prise en charge des keypads mobiles](../../setup/setting-up-mobile-keypad-support.md).

## Mode serveur

En mode serveur, Quiz Show et les téléphones des joueurs se connectent à un serveur buzzerpad sur internet. Les joueurs peuvent rejoindre le quiz avec un navigateur ou avec l'application Smart Buzzer, voir [Utiliser le keypad mobile web](using-the-web-based-mobile-keypad.md) et [Utiliser les applications mobiles QuizXpress](using-the-mobile-apps.md).

### Choisir le serveur

Choisissez le serveur le plus proche de vous et de vos joueurs, pour la meilleure vitesse et pour que sa fenêtre de maintenance tombe en dehors de votre quiz. Dans Quiz Setup, cliquez sur ‘Configurer le proxy/serveur’ dans l'onglet Mobile et choisissez le serveur à ‘Serveur à utiliser’ :

| Serveur | Emplacement |
|---|---|
| https://www.buzzerpad.com | Centre des États-Unis (par défaut) |
| https://www.buzzerpad.eu | Europe de l'Ouest |
| https://www.buzzerpad.au | Centre de l'Australie |

Dans la même boîte de dialogue, cochez ‘Se connecter via un serveur proxy’ si votre réseau n'accède à internet que par un proxy. Les joueurs se rendent sur le serveur que vous avez choisi, et l'application de télécommande doit utiliser le même serveur (voir [Application de télécommande – Mobile Director](using-the-mobile-apps.md#application-de-telecommande-mobile-director)).

### Une connexion internet fiable

Le mode serveur nécessite une **connexion internet fiable** avec un débit correct. QuizXpress envoie peu de données comparé, par exemple, à un flux vidéo, mais une connexion peu fiable ou de fortes chutes de débit ont un impact majeur sur le quiz. Si vous diffusez aussi votre quiz, le flux vidéo ajoute ses propres exigences. Connectez votre ordinateur à votre routeur par câble pour une connexion plus constante et plus fiable.

Avant le quiz, lancez le ‘Test de connectivité’ dans Quiz Setup : il affiche dans un graphique les temps de ping de la dernière minute, les périodes de coupure étant marquées en rouge (voir [Serveur et test de connectivité](../../setup/setting-up-mobile-keypad-support.md#serveur-et-test-de-connectivite)).

Si la connexion au serveur est perdue pendant le quiz, Quiz Show affiche un petit avis dans le coin inférieur droit de l'écran, avec une brève explication et une animation d'attente, pendant qu'il se reconnecte. Le keypad web affiche ‘Reconnexion...’ en haut et se reconnecte tout seul.

### Quand d'autres joueurs arrivent

Vous pouvez modifier la plage d'appareils mobiles pendant le quiz : dans QuizXpress Director, ouvrez l'onglet Mobile, cliquez sur ‘Réglages’ puis sur ‘Modifier la plage d'appareils’ (voir [L’onglet Mobile](../quizxpress-director/the-mobile-tab.md#reglages)).

### En cas de panne de l'ordinateur

Si l'ordinateur qui exécute le quiz tombe en panne, vous pouvez continuer le quiz sur un autre ordinateur à partir de l'instantané sur une clé USB. En mode serveur, la session continue aussi : le code PIN reste le même, les téléphones restent connectés et les joueurs conservent leur score. Voir [Continuer sur un autre ordinateur avec une clé USB](../../advanced/quizxpress-live-recovery-mode.md#joueurs-avec-des-keypads-mobiles). Cela ne fonctionne pas en mode Wi-Fi autonome, où la session s'arrête avec l'ordinateur en panne.

## Mode Wi-Fi autonome

Dans une configuration Wi-Fi autonome, vous connectez votre ordinateur portable à un routeur à l'aide d'un câble réseau. Le routeur sert de point d'accès Wi-Fi local pour les téléphones des joueurs, pour votre appareil avec l'application de télécommande et pour votre ordinateur portable :

![](../../assets/images/image355.webp){ width="604" loading=lazy }

L'ordinateur portable obtient une adresse IP du routeur et n'a besoin d'aucune connexion internet. Un routeur standard correct prend en charge jusqu'à environ 50 joueurs ; il existe aussi des routeurs capables de gérer davantage de connexions. Les téléphones et tablettes doivent se connecter au même routeur. Dans l'application Smart Buzzer, le bouton ‘Join local Wifi game’ est activé dès que le téléphone trouve le quiz en cours. Les joueurs ont besoin de l'application pour ce mode : le keypad web ne fonctionne pas sur un Wi-Fi local.

Sur un réseau Wi-Fi chargé, les images mettent plus de temps à arriver sur les téléphones. Réglez ‘Qualité d'image’ sur ‘Moyenne’ ou ‘Basse’ dans les paramètres mobiles de QuizXpress Director (onglet Mobile, ‘Réglages’) pour envoyer des images plus petites, qui arrivent plus vite.

!!! note
    Certains antivirus incluent des pare-feu très stricts qui nécessitent une configuration spéciale pour autoriser le trafic réseau de QuizXpress. Ajoutez une exception qui autorise tout le trafic du programme *qxserver.exe*, dans le dossier d'installation de QuizXpress. Cela n'est pas nécessaire avec le pare-feu Windows standard.
