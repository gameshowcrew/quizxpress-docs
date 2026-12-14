# Het keypad- en buzzerregistratiescherm

Het registratiescherm stelt vast welke keypads of buzzers aan de quiz deelnemen. Elke speler drukt op een toets om zich te registreren, zodat QuizXpress Live weet hoeveel spelers er zijn. Dat aantal is nodig om een vraag te beëindigen zodra iedereen heeft geantwoord.

Er zijn drie versies van het registratiescherm:

- Het raster, voor maximaal 150 keypads.
- De teller, voor meer dan 150 keypads.
- De toewijzingscarrousel voor Sony-buzzers.

Spelers met een telefoon of tablet worden geregistreerd zodra ze meedoen; hebben ze een profielfoto, dan staat die op hun tegel.

## Het raster: maximaal 150 keypads

Elk keypad heeft een eigen nummer, waarmee QuizXpress Live de speler herkent (bijvoorbeeld keypad 1: Team 1). Als er op het [tabblad Buzzers](../../setup/configuring-your-hardware-the-buzzers-tab-page.md) van Quiz Setup maximaal 150 keypads zijn ingesteld, wordt een raster met alle keypadnummers getoond.

Wanneer op een keypad een toets wordt ingedrukt, verschijnt in het raster een vinkje bij het nummer.

Met de knop onderaan het scherm start u de quiz. De schermafbeeldingen tonen het scherm voordat iemand zich heeft geregistreerd en nadat iedereen zich heeft geregistreerd.

| ![](../../assets/images/image404.webp){ loading=lazy } | ![](../../assets/images/image405.webp){ loading=lazy } |
|---|---|

## De teller: meer dan 150 keypads

Bij meer dan 150 keypads wordt een raster moeilijk leesbaar. QuizXpress Live toont dan in plaats daarvan een teller met het aantal geregistreerde keypads. Met de knop onderaan het scherm start u de quiz.

## Toewijzingsscherm voor Sony-buzzers

Een Sony-buzzer heeft geen eigen nummer, dus de teamnamen die u in Quiz Setup invoert, kunnen niet vooraf aan een buzzer worden gekoppeld. Het toewijzingsscherm lost dit op: het toont de teamnamen een voor een in een carrousel, en wanneer een team zijn naam vooraan ziet, drukt het op zijn buzzer om zich te registreren.

![](../../assets/images/image403.webp){ width="605" loading=lazy }

Onderaan staan twee knoppen: de ronde pijl zet de toewijzing terug zodat die opnieuw begint, en de rechterknop start de quiz.

Als ‘Anonieme Teams’ is aangevinkt op het [tabblad Teams](../../setup/setting-up-teams-the-teams-tab-page.md) van Quiz Setup, gebruiken de Sony-buzzers in plaats daarvan het raster of de teller.

## Toetsen

| Toets | Wat het doet |
|---|---|
| Spatiebalk, Enter, B of PageDown | Start de quiz. |
| Esc of F5 | Zet de registratie terug, zodat iedereen zich opnieuw kan registreren. |
| F1 | Registreert alle in Quiz Setup ingestelde keypads in één keer, handig om te testen. |

## Wanneer het registratiescherm wordt overgeslagen

Het registratiescherm wordt niet getoond:

- als ‘Registreer automatisch alle geconfigureerde keypads en sla het registratiescherm over’ is aangevinkt op het [tabblad Geavanceerd](../../setup/other-settings-the-advanced-tab-page.md#registreer-automatisch-alle-geconfigureerde-keypads-en-sla-het-registratiescherm-over) van Quiz Setup;
- bij de buzzersystemen Toetsenbord en Game port, die een vaste toewijzing hebben;
- in headless-modus en met een skin voor papier.

In deze gevallen worden alle ingestelde keypads automatisch geregistreerd.
