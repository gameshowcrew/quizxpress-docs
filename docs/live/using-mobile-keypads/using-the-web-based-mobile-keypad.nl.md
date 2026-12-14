# Het webgebaseerde mobiele keypad gebruiken

Het webkeypad is bedoeld voor quizzen waarbij u internet hebt en uw spelers de Smart Buzzer-app niet hoeven te installeren. Spelers doen mee met elke webbrowser op hun telefoon of tablet.

## Aan een quiz deelnemen

1. In Quiz Setup hebt u de server gekozen (‘Configureer proxy / server’ op het tabblad Mobiel), bijvoorbeeld https://www.buzzerpad.com. Zie [De server kiezen](setting-up-the-system.md#de-server-kiezen).
2. Wanneer de quiz begint, toont Quiz Show het adres van de server en een pincode van 5 cijfers op het scherm.
3. Spelers gaan naar dat adres, voeren de pincode in bij ‘SPEL PIN’ en hun naam bij ‘NAAM’, en tikken op ‘GO’.

Spelers kunnen ook een QR-code scannen in plaats van het adres te typen. Druk op Q in Quiz Show, klik op ‘Toon QR-code’ in QuizXpress Director, of kies ‘Toon/verberg QR-code’ in het rechtermuisknopmenu van het quizscherm. De QR-code opent de buzzerpad-website met de pincode al ingevuld: het pincodeveld is verborgen en spelers voeren alleen hun naam in.

![](../../assets/images/image356.webp){ loading=lazy }

Wat de QR-code toont, stelt u in bij de instellingen voor mobiele apparaten van QuizXpress Director (tabblad Mobiel, ‘Instellingen’), onder ‘Weergave van de QR-code’: ‘Toon server URL’ toont de code voor het webkeypad en ‘Toon download link voor de mobiele app’ een code die naar de Smart Buzzer-app leidt. ‘Aangepaste URL (optioneel)’ vervangt het serveradres, bijvoorbeeld door uw eigen korte link, en ‘URL uitbreiding (parameters)’ voegt parameters toe om het webkeypad van uw branding te voorzien (zie [De buzzerpad-website van uw eigen branding voorzien](branding-the-buzzerpad-website.md)).

Op een telefoon heeft het aanmeldscherm ook een link ‘Installeer onze app’, die de Smart Buzzer-app opent in de App Store of Google Play.

Het webkeypad gebruikt de taal van de browser: Engels, Nederlands, Frans, Duits, Italiaans, Spaans, Portugees, Koreaans, Lets, Pools, Russisch of Turks. Andere talen krijgen Engels.

### Profielfoto

Op buzzerpad.com, buzzerpad.eu en buzzerpad.au heeft het aanmeldscherm een ronde knop voor een profielfoto. Wie erop tikt, krijgt de keuze uit ‘Selecteren’ (een foto van de telefoon), ‘Foto maken’ (met de camera, als de telefoon die heeft) en ‘Wissen’. De foto wordt alleen naar de quiz gestuurd als u in Quiz Setup ‘Profielfoto's toestaan’ hebt aangevinkt. Quiz Show toont hem dan op de scoreborden, in het paneel van de snelste vinger en op het bonusscherm. Wordt de foto geweigerd, dan ziet de speler ‘Je profielfoto is afgewezen.’ Websites met branding op een eigen domein hebben deze knop niet.

### Formulier voor gegevensverzameling

Als u in Quiz Setup velden voor gegevensverzameling hebt ingesteld (zie [Gegevens verzamelen met aangepaste velden](../../setup/setting-up-mobile-keypad-support.md#gegevens-verzamelen-met-aangepaste-velden)), krijgen spelers direct na het aanmelden een formulier. Velden kunnen tekst, een getal, een datum, een e-mailadres, een telefoonnummer of een ja/nee-schakelaar bevatten. Verplichte velden zijn gemarkeerd met *. Spelers vinken een vakje aan om toestemming te geven voor het verzamelen van hun gegevens; versturen ze zonder, dan wordt hun eerst om toestemming gevraagd. ‘OVERSLAAN’ is er alleen als geen enkel veld verplicht is. Het formulier wordt één keer per quiz getoond: een speler die opnieuw met dezelfde pincode deelneemt, ziet het niet nog eens, en de browser onthoudt de antwoorden voor de volgende quiz.

### Een groep kiezen

Als u in Quiz Setup groepen hebt gedefinieerd (zie [Spelen in groepen](../../setup/setting-up-mobile-keypad-support.md#spelen-in-groepen)), krijgen spelers na het tikken op ‘GO’ het venster ‘Kies uw team’ en kiezen ze hun groep uit de lijst. In een quiz met tickets voeren ze het ticket in hetzelfde venster in, ‘Ticket en team’. De groep staat achter de naam van de speler bovenaan het keypad.

### Tickets

In een quiz met tickets krijgen spelers na het tikken op ‘GO’ het venster ‘Ticket vereist’ en voeren ze hun ticketcode in. Zie [Geld verdienen met ticketverkoop](making-money-by-selling-tickets.md).

## Spelen

Rechtsboven op het keypad zien spelers het nummer van hun keypad en daaronder de pincode van de quiz.

Enkele schermen van het webkeypad:

| ![](../../assets/images/image357.webp){ width="142" loading=lazy } | ![](../../assets/images/image358.webp){ width="141" loading=lazy } | ![](../../assets/images/image359.webp){ width="141" loading=lazy } |
|---|---|---|
| Aanmeldscherm | Eenvoudig webkeypad | Numerieke vraag |
| ![](../../assets/images/image360.webp){ width="161" loading=lazy } | ![](../../assets/images/image361.webp){ width="159" loading=lazy } | ![](../../assets/images/image362.webp){ width="158" loading=lazy } |
| Promo | Vraag met een volgorde | Afbeeldingsvraag |
| ![](../../assets/images/image363.webp){ width="163" loading=lazy } | ![](../../assets/images/image364.webp){ width="158" loading=lazy } | ![](../../assets/images/image365.webp){ width="154" loading=lazy } |
| Afbeeldingseffect | Tekstvraag met afbeelding | Meerkeuzevraag met afbeeldingen |

Daarnaast heeft het webkeypad schermen voor:

- **Koppelvragen**: spelers tikken op een item in de ene kolom en daarna op het bijpassende item in de andere; een lijn verbindt het paar. ‘VERZENDEN’ wordt ingeschakeld zodra elk item een partner heeft, met ‘WISSEN’ begint de speler opnieuw.
- **Hotspotvragen**: spelers tikken op het gebied in de afbeelding en daarna op ‘VERZENDEN’.
- **Bingo**: de Bingokaart van de speler, waarop hij de afgeroepen nummers markeert, met een knop ‘BINGO!’ om Bingo te melden. Als de presentator daarom vraagt, bevestigen spelers de melding eerst. Zie [Bingoronde](../../studio/slide-and-game-formats/bingo-round.md).
- **Duim omhoog/duim omlaag**: wanneer de presentator de andere spelers vraagt een antwoord op een snelste-vingervraag te beoordelen, stemmen ze ‘Ja’ of ‘Nee’ (zie [Thumbs Up/Thumbs Down](using-the-mobile-apps.md#thumbs-upthumbs-down)).
- **Promo’s**: afbeeldingen die u vanaf het tabblad Media speler van QuizXpress Director verstuurt met ‘Weergeven op mobiel’ (zie [Promo’s](using-the-mobile-apps.md#promos)), en de welkomstafbeelding van de [app-branding](../../setup/setting-up-mobile-keypad-support.md#de-mobiele-app-voorzien-van-uw-eigen-branding) terwijl spelers op de eerste vraag wachten.
- **Antwoordgrafiek**: als u de grafiek met de antwoorden op het scherm toont, tonen de telefoons die ook.
- **Scores**: de tussenstanden en de eindscores, stap voor stap onthuld.

### Jokers

Als de quiz jokers heeft (zie [Jokers](../../studio/other-functionality/jokers.md)), verschijnt rechtsonder in het vraagscherm een jokerknop. Spelers tikken erop en kiezen de joker die ze inzetten.

### Chat

Wanneer u vanaf het tabblad Mobiel van QuizXpress Director een chat opent, verschijnt er een chatknop op de telefoons van de spelers, zodat ze u berichten kunnen sturen. Zie [Direct chatten](../quizxpress-director/the-mobile-tab.md#direct-chatten).

## Vertrekken en terugkomen

De browser onthoudt de pincode, de naam en een gebruikers-ID. Een speler die de pagina sluit, of wiens telefoon de verbinding verliest, komt terug op hetzelfde keypad met dezelfde score door de website opnieuw te openen en op ‘GO’ te tikken. De terugknop van de browser vraagt eerst ‘Quiz verlaten?’, als herinnering dat de speler op elk moment kan terugkomen.

Dit werkt alleen als de browser gegevens kan opslaan. Het aanmeldscherm waarschuwt dat privé- of incognitomodus niet wordt ondersteund: in die modi worden de gegevens gewist als de browser sluit, en kan de speler zijn punten kwijtraken.

Bij een trage verbinding toont het keypad ‘Trage verbinding gedetecteerd. Als je wifi gebruikt, ga dan dichter bij je router staan.’

!!! note
    We bieden ook aan het webkeypad op uw eigen domein te hosten, met de branding van uw eigen bedrijf. Neem contact met ons op voor meer informatie.
