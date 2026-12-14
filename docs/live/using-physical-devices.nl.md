# Fysieke apparaten gebruiken

Een volledige QuizXpress-opstelling met hardware kan er zo uitzien:

![](../assets/images/image349.webp){ width="514" loading=lazy }

In deze opstelling worden alle hardwareonderdelen gebruikt die QuizXpress ondersteunt: keypads/buzzers, Galaxy-polsbandjes en scoreborden. Zoals u ziet, heeft elk type apparaat een eigen ontvanger.

Welk buzzersysteem u gebruikt en welke keypadnummers meedoen, stelt u in op het [tabblad Buzzers](../setup/configuring-your-hardware-the-buzzers-tab-page.md) van Quiz Setup. Om te controleren of elk keypad of elke buzzer werkt, en om de batterijen van de QuizXpress-koepelbuzzers te controleren, gebruikt u [Buzzer Test](../setup/testing-your-buzzer-setup.md).

## De QuizXpress-keypads, buzzers en buzzerpalen gebruiken

Beide typen QuizXpress-keypads, het gewone en het Plus-keypad, hebben zes knoppen en een knop voor de snelste drukker. Als er een vraag wordt getoond en u op een van de knoppen drukt, gaat het rode verzendlampje rechtsboven op het keypad branden: het keypad verzendt zijn keuze naar de draadloze ontvanger die is aangesloten op de computer waarop QuizXpress Live draait. Zolang het rode lampje blijft branden, probeert het keypad de keuze naar de ontvanger te verzenden. Knippert het groene lampje linksboven, dan is het signaal goed verwerkt. Is het verzenden mislukt, dan knippert de rode led een paar keer.

### De QuizXpress Device Programmer

De QuizXpress-keypads zijn gekoppeld aan één ontvanger, en elke ontvanger heeft een uniek serienummer (vermeld dus het serienummer als u een reserveontvanger bestelt). De QuizXpress Device Programmer koppelt een keypad aan de aangesloten ontvanger en geeft het een nummer. U vindt hem in het Windows Start-menu als ‘QuizXpress Device Programmer’, en in QuizXpress Studio onder ‘Extern’ in de groep ‘Tools’ van het tabblad ‘Start’.

| ![](../assets/images/image350.webp){ width="287" loading=lazy } | ![](../assets/images/image351.webp){ width="288" loading=lazy } |
|---|---|

Sluit eerst de ontvanger aan op de computer en kies het type ontvanger in de keuzelijst ‘Ontvanger’ (bijvoorbeeld ‘Standaard ontvanger’, ‘Plus ontvanger’, ‘Buzzer ontvanger’ of ‘Toorts ontvanger’). Voer het bereik in van de nummers die u gaat programmeren en druk op ‘Verbinden’. Er verschijnt een groen vinkje als de verbinding met de ontvanger is gelukt.

De knop die een apparaat programmeert, heet in het Nederlands altijd ‘Toewijzen’ (in het Engels hangt de naam af van het type ontvanger: ‘Set Keypad’, ‘Set Buzzer’ of ‘Set Torch’). Alleen voor de Torches toont het programma de Engelse tekst ‘Set Torch’.

### Keypads en de afstandsbediening

U kunt het nummer (id) van één keypad programmeren, of halfautomatisch dat van een hele set keypads (u moet dan nog wel op elk keypad op de knoppen ‘hand’ en ‘B’ drukken). Om één keypad te programmeren, vult u het nummer in bij ‘Keypad nummer’, klikt u op ‘Toewijzen’ en drukt u binnen 4 seconden op zowel de knop ‘hand’ als de knop ‘B’ van het keypad (zie de afbeelding rechts).

Als u het nummer van een keypad instelt, wordt het keypad ook gekoppeld aan de aangesloten ontvanger.

Om de QuizXpress-afstandsbediening te koppelen, klikt u op ‘Toewijzen’ bij ‘Quizmaster afstandsbediening programmeren’ en drukt u tegelijk op de knoppen Power en Omhoog van de afstandsbediening.

### Buzzers

Om de QuizXpress-buzzers te programmeren, klikt u op ‘Toewijzen’. Het gele lampje op de ontvanger gaat branden. Druk nu tegelijk op de B-knop en de grote knop, en houd de grote knop ingedrukt totdat deze knippert. Wacht zodra hij knippert tot het gele lampje uitgaat en druk dan op de buzzer. Het nummer van de buzzer verschijnt nu in de programmer.

Om de QuizXpress Galaxy RGB-buzzers te programmeren, volgt u dezelfde stappen, maar drukt u op C en de grote knop in plaats van op B en de grote knop, totdat de buzzer knippert.

De buzzers maken zelf ook geluid. Wilt u alleen de geluiden van de computer horen, zie dan ‘Geluid op buzzers uitschakelen (hardware)’ op het [tabblad Geluid](../setup/configuring-sounds-the-sounds-tab-page.md) van Quiz Setup. De lampjes van de Galaxy RGB-buzzers en de Torches bedient u vanuit het [tabblad Galaxy](quizxpress-director/the-galaxy-tab.md) van QuizXpress Director.

### Torches

Om de QuizXpress Torches te programmeren, kiest u ‘Toorts ontvanger’, vult u het nummer in bij ‘Torch to set’ en klikt u op ‘Set Torch’.

### Sparkle-buzzerpalen en de Luminous-quiztafel

De Sparkle-buzzerpalen en de Luminous-quiztafel gebruiken dezelfde ontvanger als de QuizXpress-buzzers.

Een Sparkle-buzzerpaal programmeert u zo:

1. Schakel de buzzer uit.
2. Klik op ‘Toewijzen’ in de Device Programmer.
3. Druk op de buzzerknop van de Sparkle en schakel de Sparkle weer in.
4. Hij knippert, als teken dat hij is geprogrammeerd met het nummer dat de programmer toont.

![](../assets/images/image352.webp){ width="106" loading=lazy }

Een Luminous-quiztafel programmeert u zo:

1. Schakel de Luminous uit.
2. Klik op ‘Toewijzen’ in de Device Programmer.
3. Druk op het kleine zwarte knopje naast de aan/uit-knop van de Luminous en schakel de Luminous weer in.
4. Hij knippert, als teken dat hij is geprogrammeerd met het nummer dat de programmer toont.

## De Fleetwood Reply Systems-keypads gebruiken

| ![](../assets/images/image353.webp){ width="193" loading=lazy } | Fleetwood Reply Mini-keypads hebben vijf knoppen. Als er een vraag wordt getoond en u op een van de knoppen drukt, gaat het verzendlampje bovenaan het keypad branden: het keypad verzendt zijn keuze naar de draadloze ontvanger die is aangesloten op de computer waarop QuizXpress Live draait. Wordt het lampje rood, dan is het antwoord niet ontvangen en moet de deelnemer het opnieuw proberen. Wordt het lampje groen, dan is het signaal goed verwerkt. |
|---|---|

## De Sony-buzzers gebruiken

Sony Buzz!™-buzzers zijn er in twee uitvoeringen: bedraad en draadloos. Ze hebben vier gekleurde knoppen, voor de meerkeuzeantwoorden A (blauw), B (oranje), C (groen) en D (geel), en één grote rode knop die kan oplichten.

In QuizXpress Live hebben de meerkeuzeantwoorden dezelfde kleuren als de vier knoppen op de buzzer.

| ![](../assets/images/image354.webp){ width="65" loading=lazy } | Zodra er in QuizXpress Live een vraag wordt getoond, lichten de rode knoppen van alle buzzers op (behalve die van spelers die al uit het spel zijn), als teken dat de buzzers op invoer wachten. |
|---|---|

Bij een meerkeuzevraag, of het nu [stemmen](starting-a-quiz/the-quiz-screen-voting-everybody-answers.md) of [snelste drukker](starting-a-quiz/the-quiz-screen-voting-everybody-answers.md#fastest-finger) is, drukt een speler op een van de gekleurde knoppen om te antwoorden. Bij een open vraag (die altijd snelste drukker is) moet de speler op de rode knop drukken om te antwoorden.

Bij een snelste-drukkervraag begint het rode lampje te knipperen van de speler die als eerste drukte. Bij een open vraag zegt de speler zijn antwoord tegen de quizmaster, die het beoordeelt. Bij een meerkeuzevraag heeft de speler al geantwoord met een van de gekleurde knoppen; QuizXpress Live beoordeelt het antwoord dan en telt punten op of trekt ze af.

Was het antwoord fout, dan loopt het aftellen door. De speler die fout antwoordde, kan de huidige vraag niet meer beantwoorden, dus zijn buzzer licht pas weer op bij de volgende vraag.
