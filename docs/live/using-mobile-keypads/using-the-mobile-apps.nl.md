# De mobiele QuizXpress-apps gebruiken

QuizXpress Mobile heeft twee apps, allebei beschikbaar voor Android en iOS:

- **QuizXpress Smart Buzzer**, de app voor de spelers. Vraag uw spelers vóór uw eerste quiz de gratis app te installeren uit de appstore van hun telefoon: ze zoeken naar *QuizXpress Smart Buzzer*, installeren de app en zijn klaar om te spelen.
- **QuizXpress Director**, de app voor de presentator. Hiermee bedient u de quiz (de volgende vraag tonen, het antwoord onthullen, tussenstanden of grafieken tonen), beheert u teams (scores of teamnamen wijzigen), start u minigames, speelt u geluiden af via een soundpad en meer.

![](../../assets/images/image366.webp){ width="226" loading=lazy }

## De QuizXpress Smart Buzzer-app

Wanneer spelers de app starten, voeren ze hun naam in en kiezen ze hoe ze aan het spel deelnemen:

![](../../assets/images/image367.webp){ width="177" loading=lazy }

- ‘Aanmelden met PIN’: voor een quiz via internet. Spelers voeren de pincode in die Quiz Show op het scherm toont.
- ‘Aanmelden via wifi’: voor een quiz op een lokaal wifinetwerk (zie [Zelfstandige wifimodus](setting-up-the-system.md#zelfstandige-wifimodus)). De knop wordt ingeschakeld zodra de telefoon de quiz vindt die draait op het wifinetwerk waarmee hij verbonden is.
- ‘Join by QR scan’: spelers scannen de QR-code die Quiz Show op het scherm toont.

Zodra spelers zijn aangemeld, toont de app de welkomstafbeelding van uw branding (zie [De mobiele app voorzien van uw eigen branding](../../setup/setting-up-mobile-keypad-support.md#de-mobiele-app-voorzien-van-uw-eigen-branding)).

Als u in Quiz Setup een map met jingles hebt ingesteld, zien spelers een lijst met alle geluidsfragmenten in die map en kiest elke speler een jingle. Quiz Show speelt die af:

- bij de bonuspunten: de jingle van de speler die als eerste het juiste antwoord gaf, wanneer het bonuspuntenscherm wordt getoond;
- bij een snelste-vingervraag: de jingle van de speler die als eerste drukte, terwijl de naam van die speler op het scherm verschijnt;
- bij de tussenstanden: de jingle van de speler op de eerste plaats, wanneer de ranglijst wordt getoond.

!!! note
    Als quizmaster kunt u een speler op elk moment een jingle laten kiezen met ‘Selecteer Jingle’ op het tabblad Mobiel van QuizXpress Director.

### Vraagtypen

De Smart Buzzer ondersteunt een reeks vraagtypen:

| ![](../../assets/images/image368.webp){ width="96" loading=lazy } | ![](../../assets/images/image369.webp){ width="96" loading=lazy } | ![](../../assets/images/image370.webp){ width="96" loading=lazy } | ![](../../assets/images/image371.webp){ width="96" loading=lazy } | ![](../../assets/images/image372.webp){ width="95" loading=lazy } |
|---|---|---|---|---|
| Snelste vinger | Meerkeuze: regulier, met volgorde, meerdere antwoorden, eliminator | Eerste letter | Vrije tekst | Numeriek |
| ![](../../assets/images/image373.webp){ width="98" loading=lazy } | ![](../../assets/images/image374.webp){ width="99" loading=lazy } | ![](../../assets/images/image375.webp){ width="100" loading=lazy } | ![](../../assets/images/image376.webp){ width="100" loading=lazy } | ![](../../assets/images/image377.webp){ width="98" loading=lazy } |
| Meerkeuze met afbeelding | Meerkeuze met afbeeldingseffect | Snelste vinger met afbeelding | Meerkeuze met afbeeldingen als antwoord: regulier, met volgorde, meerdere antwoorden | Numeriek of eerste letter met afbeelding |

Het scherm ‘Eerste letter’ laat de onderdelen van een vraagscherm zien:

- Linksboven het nummer van het keypad van de speler.
- Rechtsboven de naam van de speler.
- De bovenste balk, met het nummer van de vraag (bijvoorbeeld de eerste vraag van 21), een trofee met het aantal punten dat te winnen is (bij benadering; als de punten na verloop van tijd afnemen, daalt dit getal) en een klok die de resterende seconden aftelt. Tijdens de laatste 5 seconden knippert de klok.
- Daaronder het lettergrid waarmee de vraag wordt beantwoord.

De app speelt ook Bingo: gewone Bingo en Trivia Bingo vanaf appversie 1.6, eigen Bingopatronen vanaf versie 1.8. Zie [Bingoronde](../../studio/slide-and-game-formats/bingo-round.md).

### Feedback en scores

Na elke vraag toont de Smart Buzzer of de speler goed of fout zat, en of hij bonuspunten heeft gewonnen:

| ![](../../assets/images/image378.webp){ width="109" loading=lazy } | ![](../../assets/images/image381.webp){ width="109" loading=lazy } | ![](../../assets/images/image382.webp){ width="109" loading=lazy } |
|---|---|---|
| Juist antwoord | Animatie bonuspunten | Bonuspunten gewonnen |

Bij een snelste-vingervraag met een beperkt aantal pogingen wordt de telefoon van een speler die al zijn pogingen heeft gebruikt grijs na het laatste foute antwoord. Als niemand meer kan drukken, eindigt de vraag ook op de telefoons.

Scores worden ook op de telefoon getoond. De eindscores komen in twee of drie stappen: eerst een aankondiging, dan de plaats van de speler in de top 3 (als hij daarin staat) en tot slot zijn eigen score en positie.

| ![](../../assets/images/image383.webp){ width="136" loading=lazy } | ![](../../assets/images/image384.webp){ width="137" loading=lazy } | ![](../../assets/images/image385.webp){ width="137" loading=lazy } | ![](../../assets/images/image386.webp){ width="137" loading=lazy } |
|---|---|---|---|
| Tussenstanden | Aankondiging van de eindscores | Plaats in de top 3 | Score, positie en top 3 |

### App of webkeypad

Spelers hebben de app nodig om via lokaal wifi te spelen, en alleen in de app kunnen ze een jingle kiezen. Voor een quiz via internet werkt het webkeypad op buzzerpad net zo goed, zonder iets te installeren (zie [Het webgebaseerde mobiele keypad gebruiken](using-the-web-based-mobile-keypad.md)). Vraag spelers die de app gebruiken de nieuwste versie uit de appstore te installeren.

## Promo’s

Zowel de Smart Buzzer-app als het webkeypad kan tijdens de quiz of tijdens een pauze ‘promotionele’ afbeeldingen tonen. U verstuurt ze vanaf het tabblad Media speler van QuizXpress Director (zie [Het tabblad Media speler](../quizxpress-director/the-media-player-tab.md)). Voeg uw afbeelding eerst aan de lijst met media toe, selecteer die daarna en klik op de werkbalk op ‘Weergeven op mobiel’.

![](../../assets/images/image387.webp){ width="526" loading=lazy }

## Thumbs Up/Thumbs Down

In deze spelmodus verdienen spelers extra punten door het mondelinge antwoord van een andere speler op een open vraag te beoordelen. De modus is bedoeld voor situaties waarin u rechtstreeks met de spelers kunt praten (dus niet voor een gestreamde quiz). Het werkt als volgt:

1. Er wordt een snelste-vingervraag aan de spelers gepresenteerd. Op alle telefoons verschijnt een buzzer.
2. Eén speler denkt het antwoord te weten en drukt; alle anderen worden uitgesloten.
3. Op het Director-scherm of in de Director-app verschijnt een beoordelingsvenster met de knoppen ‘Fout’, ‘Peiling’ en ‘Goed’.

    ![](../../assets/images/image388.webp){ width="145" loading=lazy }

4. U luistert naar het antwoord van de speler. U kunt het meteen beoordelen, of op ‘Peiling’ tikken om de andere spelers te laten stemmen of *zij* het antwoord juist vinden.
5. Op de telefoons van de andere spelers verschijnt 10 seconden lang een peiling met duim omhoog/duim omlaag (op het webkeypad met de knoppen ‘Ja’ en ‘Nee’). Spelers stemmen, of onthouden zich, en kunnen dan geen punten verliezen.
6. U beoordeelt het antwoord met ‘Goed’ of ‘Fout’. De speler die drukte, wint of verliest punten (afhankelijk van de instellingen van de vraag). De andere spelers winnen of verliezen 50% van de punten van de vraag, afhankelijk van of ze het antwoord juist hebben beoordeeld.

Zo blijven alle spelers betrokken bij een snelste-vingerronde: niet alleen de snelste speler, maar iedereen kan punten winnen.

## Afstandsbedieningsapp – Mobile Director

Om de quiz vanaf uw tablet of telefoon te bedienen, gebruikt u de QuizXpress Director-app voor iOS en Android.

### Uw computer registreren

U registreert elke computer die u wilt bedienen één keer:

1. Tik in de app op de gele ‘plus’-knop rechtsonder. Er opent een QR-codescanner.
2. Scan de QR-code van de computer. U vindt die in Quiz Setup, op het tabblad Mobiel onder ‘Mobiele Director’ (zie [Sectie Mobiele Director](../../setup/setting-up-mobile-keypad-support.md#sectie-mobiele-director)), en terwijl de quiz loopt in QuizXpress Director, met ‘Koppelen met afstandsbediening’ op het tabblad Mobiel.
3. De computer verschijnt in de lijst van de app met zijn ‘Locatie naam’ uit Quiz Setup (standaard de naam van de computer).

‘Nieuwe code’ in Quiz Setup vervangt de QR-code. Elke app die de oude code heeft geregistreerd, moet dan de nieuwe scannen.

Tik na het starten van een quiz op de computer in de lijst: de app maakt verbinding met de quizsessie.

!!! note
    De server die in de app is geselecteerd, moet dezelfde zijn als de server die in Quiz Setup is geselecteerd. Tik linksboven in de app op de menuknop ![](../../assets/images/image390.webp){ .inline-icon width="23" }, tik op ‘Instellingen’ en controleer ‘Game server’. Hoe u in Quiz Setup de server (of lokaal wifi) kiest, leest u in [De server kiezen](setting-up-the-system.md#de-server-kiezen).

| Game server | Server in Quiz Setup |
|---|---|
| Central US | https://www.buzzerpad.com |
| Western Europe | https://www.buzzerpad.eu |
| Central Australia | https://www.buzzerpad.au |
| Local Wi-Fi | Op lokaal wifi (zonder server) |

### De tabbladen van de app

Zodra de Director-app met de lopende quiz is verbonden, heeft hij 5 tabbladen:

| ![](../../assets/images/image391.webp){ width="103" loading=lazy } | ![](../../assets/images/image392.webp){ width="114" loading=lazy } | ![](../../assets/images/image393.webp){ width="113" loading=lazy } | ![](../../assets/images/image394.webp){ width="116" loading=lazy } | ![](../../assets/images/image395.webp){ width="115" loading=lazy } |
|---|---|---|---|---|
| Afstandsbediening | Minigames starten, stoppen en bedienen | Door de vragen van de quiz navigeren | Spelers en scores | Sound Pad om geluidseffecten af te spelen |

### Bediening

Het tabblad Bediening bedient de quiz. Het heeft deze knoppen:

- **Scorebord**: toont de huidige ranglijst. Eerst worden de top 22 getoond; met Op en Neer bladert u door de scores. De knoppen E, R en T tonen de uitgebreide scoreschermen (zie [Scorebeheerschermen](../starting-a-quiz/the-leaderboard.md#score-control-screens)).
- **Antwoord grid**: toont een raster dat voor elke speler laat zien of hij de huidige meerkeuzevraag goed, fout of helemaal niet heeft beantwoord.
- **Grafiek**: toont een grafiek met het aantal stemmen per antwoord.
- **Ronde scores**: toont de scores van de huidige ronde.
- **Ronde winnaars**: toont de winnaar van elke ronde.
- **Pause/Verder**: pauzeert of hervat het aftellen.
- **Stop**: beëindigt de huidige vraag terwijl de klok gepauzeerd is.
- **Op/Neer**: bladert door de ranglijst als er meer dan 22 spelers zijn.
- **Volgende**: gaat naar de volgende dia, de volgende stap van een minigame of de volgende actie aan het eind van de vraag (zie [Acties na een vraag](../../setup/end-of-question-actions.md)).
- **Goed/Fout**: beoordeelt het mondelinge antwoord op een snelste-vingervraag.
- **Volume**: wijzigt het afspeelvolume van Quiz Show.

!!! note
    De knoppen E, R en T en de volumeregeling zijn beschikbaar in de Android-app.

Als u de app met Quiz Center verbindt, kunt u de lijst met quizzen filteren.

### Minigames

Op het tabblad Minigames start u minigames direct. Selecteer een minigame en druk op de knop. Ga met de pijlknop door de minigame.

### Vragen

Het tabblad Vragen toont alle vragen met hun juiste antwoorden, notities en een miniatuur van de dia. Bezochte dia’s zijn geel; de huidige vraag is groen. Bij een Trivia Feud-dia toont de app ook de antwoorden uit de enquête.

De werkbalk onderaan heeft deze knoppen:

- **Pauzeren**: pauzeert en hervat het aftellen.
- **Stop**: beëindigt een vraag terwijl de timer gepauzeerd is.
- **Grafiek**: toont een antwoordgrafiek van de huidige vraag.
- **Scorebord**: toont de huidige tussenstanden.
- **Huidige/Lijst**: schakelt tussen de details van de huidige vraag en de lijst met alle vragen.
- **Volgende** (pijl): gaat naar de volgende dia.

Na elke ‘iedereen antwoordt’-vraag toont de app het aantal spelers dat juist (groen), onjuist (rood) en helemaal niet (blauw) antwoordde.

![](../../assets/images/image396.webp){ width="189" loading=lazy }

### Spelers

Het tabblad Spelers toont alle spelers en hun scores. De knoppen bovenaan:

- De pagina verversen.
- Een speler bewerken: naam, score, keypadnummer (bij een fysiek keypad).
- Een speler toevoegen: naam, score, keypadnummer (bij een fysiek keypad).
- Een speler uitschakelen.
- Een speler verwijderen.

### Sound Pad

Het tabblad Sound Pad speelt tot 12 verschillende geluidseffecten af in Quiz Show. De geluidseffecten komen uit een map die u in Quiz Setup instelt (zie [Geluiden configureren – het tabblad Geluiden](../../setup/configuring-sounds-the-sounds-tab-page.md)).
