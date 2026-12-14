# QuizXpress Director

QuizXpress Director is een hulpmiddel waarmee u geavanceerde controle krijgt over de lopende quizshow. Het heeft een eigen gebruikersinterface die op uw hoofdscherm kan draaien terwijl de quizshow op de aangesloten beamer, tv of ledscherm draait. Stel hiervoor uw Windows-bureaublad in op ‘uitbreiden’ (druk op Windows-toets + P en kies ‘Uitbreiden’).

![](../../assets/images/image441.webp){ loading=lazy }

De gebruikersinterface van QuizXpress Director bestaat uit een opdrachtengebied (linkerpaneel), waarin alle op dat moment beschikbare opdrachtknoppen staan, en een aantal tabbladen, elk met een eigen functie.

## Director openen

Er zijn twee manieren om het Director-venster te openen:

1. Vink ‘Toon QuizXpress Director bij opstarten’ aan op het tabblad Geavanceerd van Quiz Setup om Director telkens te openen wanneer de quizshow start. Zie [Toon QuizXpress Director bij opstarten](../../setup/other-settings-the-advanced-tab-page.md#toon-quizxpress-director-bij-opstarten).
2. Druk op elk moment tijdens de quizshow op de toets ‘D’.

Bij configuraties met meerdere schermen opent Director op het andere scherm dan dat waarop de quizshow draait. Draait uw quizshow dus op de beamer en heeft u uw bureaublad in Windows uitgebreid, dan opent Director op het scherm van uw laptop. U kunt in Quiz Setup ook expliciet het doelscherm voor de quizshow instellen (sectie ‘Schermen’).

U kunt Director altijd sluiten als u het niet meer nodig heeft, en er op elk moment met de toets ‘D’ naar terugkeren.

!!! note
    Heeft u vanuit Director een minigame gestart, beëindig dat spel dan voordat u Director sluit, anders raakt u de controle erover kwijt.

## Het opdrachtengebied

Het linkerpaneel toont de opdrachten die op dit moment beschikbaar zijn, zoals ‘Volgende (Space)’, ‘Toon grafiek (C)’ of ‘Scores (S)’. De lijst verandert naarmate de quiz vordert.

Wanneer een slidescript naar de scriptconsole schrijft of een fout geeft, verschijnt tussen de opdrachtknoppen een knop ‘Script’ met het aantal fouten. Klik erop om de scriptconsole te openen. Zie [Testen en debuggen](../../advanced/scripting/debugging.md#tijdens-een-show).

Klik met de rechtermuisknop op de opdrachtknoppen voor deze opties:

| Optie | Wat het doet |
|---|---|
| ‘Thema’ | ‘Licht’, ‘Donker’ of ‘Automatisch (volgens Windows)’ voor de kleuren van Director. Zie [Thema en opties van Director](quizxpress-director-dark-mode.md). |
| ‘Slide-animaties’ | Speelt de in Quiz Studio ingestelde [binnenkomstanimaties](../../studio/other-functionality/entrance-animations.md) van de vraag en de antwoorden af. Standaard aan; vink de optie uit om de slides zonder animaties te tonen. |
| ‘Scriptfouten’ | Hoe zichtbaar de scriptconsole is, en ‘Scriptconsole openen’. Zie [Testen en debuggen](../../advanced/scripting/debugging.md#tijdens-een-show). |

## De tabbladen

| Tabblad | Wat het toont | Wanneer het zichtbaar is |
|---|---|---|
| [‘Vragen’](the-questions-view.md) | Overzicht van de geladen quiz en bediening om tussen slides te navigeren | Altijd |
| [‘Spelers / Teams’](the-teams-view.md) | Overzicht van alle spelers/teams en hun scores | Altijd |
| [‘Manuele scores’](the-manual-scoring-view.md) | Knoppen om snel punten toe te voegen aan of af te trekken van een of meer spelers | Altijd |
| [‘Antwoorden’](the-responses-view.md) | Realtime overzicht van de antwoorden | Niet bij een papieren skin |
| [‘Analyzer’](the-analyzer-view.md) | De antwoorden en punten van elke tot nu toe gespeelde vraag | Niet bij een papieren skin |
| [‘Ronde scores’](the-round-scores-view.md) | Scores en winnaars per ronde | Alleen als de quiz een einde-ronde-slide heeft |
| [‘Extensies’](the-extensions-view-mini-games-and-plugins.md) | Geïnstalleerde minigames en plug-ins, met bediening om ze te starten, te stoppen en te configureren | Niet in de Home-editie en niet in headless-modus |
| [‘Media speler’](the-media-player-tab.md) | Mediabestanden (geluid, video, afbeeldingen) om af te spelen of te tonen, plus een [soundboard](the-media-player-tab.md#het-soundboard) om bestanden met één klik af te spelen | Altijd |
| [‘Mobiel’](the-mobile-tab.md) | Verbonden mobiele apparaten en opdrachten om mobiele verbindingen te beheren | Alleen als mobiele keypads zijn ingeschakeld in Quiz Setup |
| ‘Chat’ | Chatberichten van spelers en uw antwoorden. Zie [Direct chatten](the-mobile-tab.md#direct-chatten) | Wanneer u de chat opent op het tabblad Mobiel of een speler een chatbericht stuurt |
| [‘Hardware’](the-hardware-tab.md) | Verbindingsstatus van de ontvangers van buzzers/keypads, scoreborden en Galaxy-apparaten | Alleen als er in Quiz Setup een buzzersysteem, draadloze scoreborden of Galaxy-apparaten zijn ingesteld; niet in headless-modus |
| [‘Galaxy’](the-galaxy-tab.md) | Handmatige bediening van de Galaxy LED-apparaten | Alleen als Galaxy-apparaten zijn ingeschakeld in Quiz Setup; niet in headless-modus |

### Tabbladen van een slide

Sommige slides voegen tijdens het spelen een eigen tabblad toe:

| Tabblad | Slide | Meer informatie |
|---|---|---|
| ‘Number Bingo’, ‘Trivia Bingo’ of ‘Emoji Bingo’ | Bingoronde. Het tabblad opent vanzelf wanneer de ronde begint; staat Director op hetzelfde scherm als de show, dan opent het op dat tabblad zodra u Director opent. Het toont de gespeelde ballen, controleert papieren kaarten en kent een Bingo toe. | [Bingoronde](../../studio/slide-and-game-formats/bingo-round.md#een-bingospel-spelen) |
| ‘Trivia Feud’ | Trivia Feud. Antwoorden onthullen, een kruis tonen, de punten aan het spelende team geven, een puntenvermenigvuldiger instellen of twee willekeurige teams kiezen. | [Trivia Feud](../../studio/slide-and-game-formats/trivia-feud.md#handmatige-modus) |
| ‘Reveal Word Game’ | Woordspel met handmatige bediening. Letters, een klinker, een medeklinker, een woord of alles onthullen, en de speler kiezen. | [Woordspel](../../studio/adding-multimedia-content/word-game.md) |

## Stemstatistieken

Wanneer een vraag met stemmen afloopt, toont een balk onderaan het venster hoeveel spelers goed hebben geantwoord (groen), niet hebben gestemd en fout hebben geantwoord (rood). Sluit de balk met het kruisje rechts; hij verdwijnt ook wanneer u naar de volgende slide gaat. De balk wordt niet getoond bij Bingorondes, Nearest Wins-vragen en papieren skins.

![De balk met stemstatistieken onderaan Director](../../assets/images/director-vote-statistics.webp){ loading=lazy }

## Meldingen in Director

Director toont sommige meldingen in een balk bovenaan zijn venster, nooit op het geprojecteerde scherm:

- ‘Quiz Show heeft bijna geen geheugen meer’: herstart Quiz Show op een geschikt moment, bijvoorbeeld tussen twee rondes. De quiz kan verdergaan waar u was gebleven, met de scores.
- ‘Het nieuwe thema wordt gebruikt wanneer u de Director opnieuw opent.’: verschijnt nadat u het thema heeft gewijzigd.

Sluit een balk met zijn kruisje.

## Mobile Director-app

Er is ook een mobiele app, Mobile Director (‘QuizXpress Director’ in de appstores), met grotendeels dezelfde functionaliteit. Hiermee bedient u de quiz vanaf uw telefoon of tablet, zodat u zich vrijer door de ruimte kunt bewegen en makkelijker met uw publiek omgaat. Koppel de app met ‘Koppelen met afstandsbediening’ op het [tabblad Mobiel](the-mobile-tab.md). Zie [Afstandsbedieningsapp – Mobile Director](../using-mobile-keypads/using-the-mobile-apps.md#afstandsbedieningsapp-mobile-director).
