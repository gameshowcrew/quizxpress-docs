# Overzicht

Met QuizXpress Mobile gebruiken spelers hun eigen telefoon of tablet als keypad. Ze doen mee aan een quiz door naar onze buzzerpad-website te gaan (internetverbinding vereist) en de pincode in te voeren die op het scherm staat.

Spelers kunnen ook zonder internetverbinding spelen. Ze gebruiken dan de QuizXpress Smart Buzzer-app, beschikbaar voor iOS en Android. Er wordt een wifirouter op de computer aangesloten en alle spelers verbinden hun telefoon daarmee. Nadat u de quiz hebt gestart, tikken spelers in de Smart Buzzer-app op ‘Aanmelden via wifi’. De app kan ook met een pincode via internet aan een quiz deelnemen.

## Mogelijke opstellingen

| Scenario | Spelers gebruiken | Internet vereist | Wifirouter vereist | Mobiel apparaat vereist | Mobiele app vereist |
|---|---|---|---|---|---|
| 1 | Draadloze keypads op RF-basis | Nee | Nee | Nee | Nee |
| 2 | Webbrowser op buzzerpad.com | Ja | Nee | Ja | Nee |
| 3 | Smart Buzzer-app op lokaal wifi | Nee | Ja | Ja | Ja |
| 4 | Smart Buzzer-app op buzzerpad.com met een pincode | Ja | Nee | Ja | Ja |

Elk scenario heeft voor- en nadelen; welk het best is, hangt af van uw situatie.

| Scenario | Voordelen | Nadelen |
|---|---|---|
| 1 Draadloze RF-keypads | Niet afhankelijk van internet, wifi of de telefoons van de spelers. Eenvoudig te gebruiken voor spelers. | Beperkte invoer (alleen A tot en met F en snelste vinger). U moet de keypads uitdelen en na afloop weer inzamelen. |
| 2 Browser op buzzerpad.com | Spelers hoeven geen app te installeren. Geschikt voor grote groepen spelers (tot 2000). | Een internetverbinding is vereist. |
| 3 App op lokaal wifi | Snelle communicatie met lage vertraging. Uitgebreide invoertypen. | Een standaard wifirouter ondersteunt alleen kleine groepen van ongeveer 50 spelers. Als er op de locatie geen internet of mobiele data is, moeten spelers de app vooraf downloaden. |
| 4 App via internet | Geschikt voor grote groepen. Uitgebreide invoertypen. Geen lokaal wifi nodig. | Een internetverbinding is vereist. |

## Wat spelers op hun telefoon zien

Het mobiele keypad (zowel de buzzerpad-website als de Smart Buzzer-app) toont de volledige vraag op de telefoon, inclusief afbeeldingen en afbeeldingseffecten. Naast meerkeuzevragen ondersteunt het vraagtypen waarvoor een telefoon nodig is:

- Numerieke vragen, bijvoorbeeld naar de uitkomst van een formule of een jaartal uit de geschiedenis.
- Vragen met een vrij tekstantwoord, met één of meerdere antwoorden.
- Vragen naar de eerste letter (A tot en met Z).
- Koppelvragen (de items van twee lijsten aan elkaar koppelen) en hotspotvragen (op het juiste deel van een afbeelding tikken), nieuw in 8.6.
- Vragen met een volgorde en vragen met meerdere juiste antwoorden: spelers zetten de antwoorden eerst op hun apparaat in volgorde of selecteren ze, en versturen het resultaat daarna in één keer.
- Stemmen bij inzetvragen, publieksvragen en minigames, als meerkeuzevraag.
- Trivia Feud, met meerdere invoervelden.
- Bingokaarten, met een knop om Bingo te melden (zie [Bingoronde](../../studio/slide-and-game-formats/bingo-round.md)).
- Tekstbanners en afbeeldingen op volledig scherm tussen de vragen.

Andere functies van het mobiele keypad:

- Snelheidsbonuspunten voor de drie snelste spelers die juist antwoorden. U kunt ook beperken hoe vaak één speler bonuspunten kan winnen (‘Max. per speler’ in het formulier van de knop ‘Snelheidsbonus’, zie [Vraag](../../studio/slide-and-game-formats/question.md)).
- Feedback na elke vraag (goed of fout, gewonnen punten), de antwoordgrafiek als u die op het scherm toont, de tussenstanden (met groepen ook de groepsscores) en de eindscores, die stap voor stap worden onthuld.
- Headless-modus: u presenteert de quiz zonder centraal scherm en spelers spelen alles op hun telefoon. Headless-modus is niet mogelijk in combinatie met fysieke keypads of buzzers: configureer alleen mobiele apparaten.
- De quiz op afstand bedienen met de QuizXpress Director-app voor iOS en Android, zie [Afstandsbedieningsapp – Mobile Director](using-the-mobile-apps.md#afstandsbedieningsapp-mobile-director).

Op het webkeypad kunnen spelers ook een profielfoto toevoegen, jokers inzetten en met de presentator chatten. Zie [Het webgebaseerde mobiele keypad gebruiken](using-the-web-based-mobile-keypad.md).

De Smart Buzzer-app biedt daarnaast:

- Deelnemen aan een quiz op een lokaal wifinetwerk, zonder internet.
- Uw eigen branding: in Quiz Setup stelt u met ‘App branding’ een logo voor de voettekst in, een welkomstafbeelding (getoond terwijl spelers op de eerste vraag wachten) en een achtergrondafbeelding achter de vragen. Het webkeypad toont de welkomstafbeelding ook. Branding is niet beschikbaar met een QuizXpress Home-licentie. Zie [De mobiele app voorzien van uw eigen branding](../../setup/setting-up-mobile-keypad-support.md#de-mobiele-app-voorzien-van-uw-eigen-branding).
- Teamjingles die spelers zelf kiezen. Als u een map met jingles instelt (zie [Geluiden configureren – het tabblad Geluiden](../../setup/configuring-sounds-the-sounds-tab-page.md)), zien spelers een lijst met alle geluidsfragmenten in die map en kiest elke speler een jingle. Quiz Show speelt die af:
    - bij de bonuspunten: de jingle van de speler die als eerste het juiste antwoord gaf, wanneer het bonuspuntenscherm wordt getoond;
    - bij een snelste-vingervraag: de jingle van de speler die als eerste drukte, terwijl de naam van die speler op het scherm verschijnt;
    - bij de tussenstanden: de jingle van de speler op de eerste plaats, wanneer de ranglijst wordt getoond.

## Voorbeelden

- Een dj presenteert een quiz in een café zonder 4G-dekking. Bezoekers downloaden de app eenmalig en maken verbinding met een lokale wifirouter om mee te spelen. Het café heeft geen tv, dus de dj gebruikt de headless-modus. De app toont het eigen logo en de afbeeldingen van de dj, ingesteld met ‘App branding’.
- Een evenementenbureau presenteert een quiz voor een groot publiek. Het bureau wil niet dat het publiek een app installeert, dus doen mensen met een pincode mee op buzzerpad.com. De quiz wordt op een enorm scherm gepresenteerd met video’s, geluid en afbeeldingen.
- Een evenementenbureau streamt een quiz via internet naar duizenden spelers, met een pincode in servermodus. Spelers hebben vooraf een ticket gekocht; het ticket wordt gecontroleerd wanneer een speler aan het spel deelneemt (zie [Geld verdienen met ticketverkoop](making-money-by-selling-tickets.md)).
