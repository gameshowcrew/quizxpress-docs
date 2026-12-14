# Het eindscorescherm

Wanneer de laatste slide is afgelopen, is het tijd om de einduitslag bekend te maken. Welk eindscorebord wordt gebruikt, stelt u in op het [tabblad Scoreborden](../../setup/scoreboards-tab.md#eindklassement) van Quiz Setup: het eindscorescherm ‘Klassiek’ of het ‘Onthullend scorebord’.

## Klassiek

Er klinkt een tromgeroffel en de top drie teams worden een voor een getoond.

![](../../assets/images/image434.webp){ loading=lazy }

Met de knoppen onderaan het scherm bladert u door de scorelijst: een scherm vooruit of terug, of direct naar het eerste of het laatste scherm. De draaiende pijl laat de lijst om de paar seconden automatisch scrollen. De knop met het kruisje sluit QuizXpress Live (of beweeg de muis naar de rechterbovenhoek van het scherm).

Wanneer QuizXpress Director geopend is, worden deze knoppen niet getoond. Gebruik dan de knoppen in Director, het toetsenbord of de afstandsbediening.

| Toets | Wat het doet |
|---|---|
| Spatiebalk | Volgende: toont het volgende scherm van de lijst. |
| PageDown / PageUp | Een scherm vooruit of terug. |
| Home / End | Het eerste of het laatste scherm. |
| G / I | De groepsscores of de individuele scores, als de spelers in groepen zijn verdeeld. |

Voor extra spanning schakelt u ‘Toon de top drie teams in de volgorde 3-2-1 door op Volgende te drukken op het eindscore-scherm’ in op het [tabblad Scoreborden](../../setup/scoreboards-tab.md#eindklassement) van Quiz Setup (alleen beschikbaar voor het klassieke scorebord):

![](../../assets/images/image435.webp){ width="341" loading=lazy }

In eerste instantie worden er geen scores getoond. Elke druk op ‘Volgende’ op de afstandsbediening, ‘Volgende’ in Director of de spatiebalk onthult eerst de derde plaats, dan de tweede, dan de eerste en daarna de rest van de lijst.

### Groepen

Als de spelers in groepen zijn verdeeld (zie [Demografisch](the-quiz-screen-voting-everybody-answers.md#demografisch)), toont het eindscorescherm eerst de groepsscores. U wisselt tussen groepsscores en individuele scores met de twee meest linkse knoppen onderaan: de knop met ‘twee hoofden’ toont de groepsscores, en de knop met ‘één persoon’/‘twee personen’ wisselt tussen individuele scores en groepsscores.

![](../../assets/images/image436.webp){ loading=lazy }

## Onthullend scorebord

Het Onthullend scorebord bouwt spanning op door de rangschikking plaats voor plaats te onthullen, van onderen naar boven tot aan de winnaar. Het kan vanzelf scrollen of bij elke plaats op u wachten, en het kan de top 3 op een schermvullend podium tonen. Deze keuzes stelt u in op het [tabblad Scoreborden](../../setup/scoreboards-tab.md#instellingen-van-het-onthullende-scorebord) van Quiz Setup.

| Toets | Wat het doet |
|---|---|
| Spatiebalk | Onthult de volgende plaats. |
| Backspace | Begint de onthulling opnieuw vanaf het begin. |
| Enter | Hervat het automatisch scrollen nadat het is gestopt. |

| | |
|---|---|
| ![Onthullend scorebord: plaats 6 tot 4](../../assets/images/revealing-scoreboard.webp){ loading=lazy } | ![Onthullend scorebord: de top 3 schermvullend](../../assets/images/revealing-scoreboard-top3.webp){ loading=lazy } |

Als de spelers in groepen zijn verdeeld, toont het Onthullend scorebord eerst de groepstotalen. Met de knoppen ‘Groep ranking’ en ‘Individuele ranking’ in QuizXpress Director wisselt u tussen beide.

## Automatisch beëindigen of opnieuw starten

Bij beide eindscoreborden kan de quiz vanzelf eindigen of opnieuw beginnen:

- ‘Herstart de quiz automatisch’ op het [tabblad Geavanceerd](../../setup/other-settings-the-advanced-tab-page.md#herstart-de-quiz-automatisch) van Quiz Setup start de quiz na de ingestelde wachttijd opnieuw.
- De opdrachtregelopties `-autoexit` (samen met `-autorun`) en `-autorewind` sluiten QuizXpress Live of starten de quiz opnieuw. Zie [Opdrachtregelopties](../command-line-options.md).
