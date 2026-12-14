# De opstartcontrole

Elke keer dat een quiz start, controleert QuizXpress Live eerst de quiz, de instellingen en de computer, om verrassingen tijdens de show te voorkomen. Is alles in orde, dan merkt u er niets van. Worden er problemen gevonden, dan toont het venster van de opstartcontrole ze, met de slide waar ze over gaan (of ‘-’ voor de quiz als geheel). De werkelijke meldingen kunnen afwijken van het voorbeeld:

![](../../assets/images/image401.webp){ width="591" loading=lazy }

## Wat wordt gecontroleerd

De controles omvatten onder meer:

- **Bestanden**: gekoppelde geluiden en video’s, de muziek, het logo, de welkomstvideo, de afbeeldingen en mappen van de diavoorstelling die in Quiz Setup zijn ingesteld, en de map voor de scores.
- **De quiz**: een Trivia Bord-, Trivia Ladder- of Bingo-ronde in combinatie met ‘Vragen in willekeurige volgorde tonen’ in Quiz Setup, de slide na een weddenschap, een vraag van het type ‘Tekst’ of ‘Letter’ zonder juist antwoord, een vraag waarvan het buzzersysteem het invoertype niet kan beantwoorden, ontbrekende lettertypen en stijlen, en een tweetalige quiz die niet in 4:3 is.
- **De licentie**: het buzzersysteem, de mobiele keypads en Bingo die in Quiz Setup zijn gekozen, moeten onder uw licentie vallen.
- **De computer**: het afspelen van geluid, het volume van QuizXpress Live in de Windows-volumemixer (gedempt of erg laag), vrije schijfruimte, een internetverbinding wanneer mobiele keypads via internet worden gebruikt, een lokaal netwerk voor de lokale wifi-server, en tekst-naar-spraakstemmen die niet zijn geïnstalleerd.
- **Instellingen**: het [quizmastermenu](../controlling-the-quiz.md#quizmaster-help-menu). Als het in Quiz Setup is ingeschakeld, waarschuwt de opstartcontrole u en schakelt het menu voor deze show uit, omdat het publiek het anders zou zien. U kunt het nog steeds openen met F1. In een testrun vanuit Studio blijft het menu aan.

## Negeren, Afsluiten of Skin bewerken

Elk probleem heeft een pictogram dat aangeeft hoe ernstig het is:

- **Waarschuwing** of **Fout**: u kunt doorgaan met ‘Negeren’, of stoppen met ‘Afsluiten’ om het probleem eerst op te lossen. Doorgaan terwijl er waarschuwingen of fouten zijn, kan tijdens de show tot problemen of onverwacht gedrag leiden.
- **Fataal**: de quiz kan niet worden gespeeld, dus ‘Negeren’ is uitgeschakeld en u kunt alleen ‘Afsluiten’. Dit gebeurt bijvoorbeeld wanneer het buzzersysteem of de mobiele keypads niet onder uw licentie vallen, wanneer ‘Vragen in willekeurige volgorde tonen’ aanstaat voor een quiz met een Trivia Bord-, Trivia Ladder- of Bingo-ronde, of wanneer een eigen skin naar een map verwijst die niet bestaat.

Gebruikt u een eigen skin, dan opent de knop ‘Skin bewerken’ het skinbestand in Kladblok, zodat u het meteen kunt corrigeren. Zie [Skinning](../../advanced/skinning/index.md).

!!! note
    Met de opdrachtregeloptie `-suppressdialogs` wordt het venster van de opstartcontrole niet getoond: de problemen worden in het logbestand geschreven en de quiz start. Zie [Opdrachtregelopties](../command-line-options.md).
