# Het quizscherm

Na de aftelvideo verschijnt het quizscherm en worden de slides van uw quiz gespeeld. Deze pagina beschrijft wat er op het scherm gebeurt bij de verschillende soorten slides, te beginnen met een stemvraag, waarbij iedereen antwoordt.

## Stemmen (iedereen antwoordt)

Het ‘Informatiepaneel’ bovenaan het scherm toont:

1. De afteltimer. Die telt af vanaf de tijd die in QuizXpress Studio voor de vraag is ingesteld. Onder de timer ziet u de positie van de vraag in de quiz, als vraagnummer/totaal aantal vragen.
2. De spelers die hebben geantwoord. Eerst toont het een raster met een vierkantje per keypad, voor een totaalbeeld. Als er nog maar een paar keypads over zijn, toont het hun nummers, en als er nog minder over zijn, de namen van de spelers zoals ingesteld in Quiz Setup, zodat u ziet wie nog moet antwoorden.
3. Het aantal spelers dat heeft geantwoord.
4. Het aantal punten voor een juist antwoord. Punten kunnen na verloop van tijd afnemen, afhankelijk van de instellingen van de slide in Studio.

![](../../assets/images/image407.webp){ loading=lazy }

Wanneer elke speler heeft geantwoord, of de tijd om is, beoordeelt het systeem alle antwoorden en telt het punten op of trekt het punten af. Een grafiek bovenaan het scherm toont:

| | |
|---|---|
| ![](../../assets/images/image408.webp){ width="368" loading=lazy } | Het aantal spelers dat juist antwoordde, dat onjuist antwoordde en dat helemaal niet antwoordde. |

Met de Sony-buzzers werkt een stemvraag iets anders. In plaats van een teller bovenaan het scherm verschijnt een paneel met de naam en avatar van elk team zodra het antwoordt. Wanneer iedereen op zijn buzzer heeft gedrukt, of het aftellen nul heeft bereikt, toont QuizXpress Live alle gekozen antwoorden, beoordeelt ze en toont de totaalscores van alle teams:

| ![](../../assets/images/image409.webp){ width="160" loading=lazy } | ![](../../assets/images/image410.webp){ width="166" loading=lazy } | | ![](../../assets/images/image411.webp){ width="155" loading=lazy } |
|---|---|---|---|
| ![](../../assets/images/image412.webp){ loading=lazy } | | ![](../../assets/images/image413.webp){ loading=lazy } | ![](../../assets/images/image414.webp){ loading=lazy } |

Of elke stem op het scherm wordt getoond (bij minder dan 20 spelers), stelt u in met ‘Toon individuele feedback tijdens antwoorden (<20 spelers)’ op het [tabblad Geavanceerd](../../setup/other-settings-the-advanced-tab-page.md) van Quiz Setup.

## Wat u op elke slide ziet

- **Binnenkomstanimaties.** Als de vraag en antwoorden een [binnenkomstanimatie](../../studio/other-functionality/entrance-animations.md) hebben, speelt die na de slideovergang. Het aftellen begint wanneer alles op het scherm staat, tenzij ‘Aftellen tijdens animatie’ van de slide aanstaat. De eerste druk op de spatiebalk (of ‘Volgende’) toont de slide meteen compleet; de volgende druk gaat zoals gewoonlijk verder. Om alle slides zonder deze animaties te spelen, vinkt u ‘Slide-animaties’ uit in het menu dat u krijgt als u met de rechtermuisknop op de opdrachtknoppen van [QuizXpress Director](../quizxpress-director/index.md) klikt.
- **Geanimeerde GIF’s** op een slide spelen tijdens het aftellen.
- **Tweetalige quizzen** tonen beide talen naast elkaar, of maar één ervan, zoals ingesteld met ‘Taal tonen’ in het onderdeel ‘Tweetalig’ van het [tabblad Schermen](../../setup/customizing-the-look-the-screens-tab-page.md) van Quiz Setup. De opdrachtregeloptie `-language` gaat boven deze instelling (zie [Opdrachtregelopties](../command-line-options.md)).
- **Profielfoto’s.** Spelers met een telefoon of tablet die een profielfoto hebben, worden daarmee getoond in het snelste-drukkerpaneel, het bonusscherm en de scoreborden.
- **Mobiele verbinding.** Als de verbinding met de server voor mobiele keypads wegvalt, verschijnt rechtsonder een kleine melding met een draaiend symbool terwijl QuizXpress Live opnieuw verbinding maakt.

## Snelste drukker / uitsluiting { #fastest-finger }

Bij een snelste-drukkervraag kan alleen de speler die als eerste op zijn buzzer drukt antwoorden. Een fout antwoord kost punten, en het aftellen loopt door:

- Met ‘Uitsluiten na fout antwoord’ aan (de gebruikelijke instelling) kan de speler die fout antwoordde deze vraag niet nog eens beantwoorden, en krijgen de andere spelers de kans om te drukken. Als niemand meer kan drukken, eindigt de vraag.
- Zonder uitsluiting kan de speler opnieuw drukken, zo vaak als ‘Antwoord pogingen’ van de slide toestaat. Als elke speler al zijn pogingen heeft gebruikt, eindigt de vraag en wordt het juiste antwoord getoond.
- Met ‘Continueer vraag na correct antwoord’ gaat de vraag na een juist antwoord door, zodat anderen nog kunnen drukken. Het juiste antwoord wordt pas getoond als de vraag eindigt.

Deze instellingen worden beschreven onder [Geavanceerde slide-eigenschappen](../../studio/advanced-slide-properties.md).

Een balk onderaan het scherm toont de naam en avatar van de speler die als eerste drukte, het gegeven antwoord en de gewonnen of verloren punten. Een groot groen vinkje betekent dat het antwoord juist was.

Het Informatiepaneel bovenaan het scherm toont in aparte vakken de spelers die hebben gedrukt en het tijdstip waarop ze drukten, van links naar rechts, te beginnen met de snelste. Het toont ook de te verdienen punten, die na verloop van tijd kunnen afnemen. Er is geen teller van spelers die hebben geantwoord, want die is bij een snelste-drukkervraag niet van toepassing.

| ![](../../assets/images/image415.webp){ loading=lazy } | ![](../../assets/images/image416.webp){ loading=lazy } |
|---|---|

### Automatisch of handmatig beoordelen

Met ‘Automatisch beoordelen’ aan voor een meerkeuzevraag in QuizXpress Studio beoordeelt QuizXpress Live het antwoord zodra een speler op een meerkeuzeknop van zijn buzzer drukt. Spelers antwoorden dan met de knoppen A-B-C-D.

Met ‘Automatisch beoordelen’ uit drukken spelers met de grote knop en geven ze hun antwoord hardop, en beoordeelt u het met het toetsenbord (Y of N), de afstandsbediening of QuizXpress Director (zie [De quiz bedienen](../controlling-the-quiz.md)). Buzzers zonder meerkeuzeknoppen, zoals de Sparkle-palen, werken altijd zo.

Terwijl u een hardop gegeven antwoord op een handmatig beoordeelde meerkeuzevraag beoordeelt, kunt u op de letter van het gegeven antwoord drukken (A tot F). Het antwoord verschijnt dan in het buzzerpaneel, knipperend in de kleur van dat antwoord, zodat het publiek ziet wat er werd gezegd.

### Bedenktijd { #time-to-answer }

U kunt beperken hoeveel tijd de speler die heeft gedrukt krijgt om te antwoorden: stel ‘Bedenktijd’ in voor de slide in QuizXpress Studio (zie [Vraag](../../studio/slide-and-game-formats/question.md#time-to-answer-on-fastest-finger-questions)). Zonder deze instelling kan de speler er zo lang over doen als de quizmaster toestaat.

Zodra een speler drukt, loopt een balk langs de bovenkant van het scherm van rechts naar links af, van groen via oranje naar rood. In QuizXpress Director toont de knop ‘Antwoord is fout’ dezelfde balk, zodat u ziet hoeveel tijd er nog over is.

![Balk voor de bedenktijd bovenaan het scherm, drie teams in de rij](../../assets/images/time-to-answer-bar.webp){ loading=lazy }

Als u het antwoord nog niet hebt beoordeeld wanneer de tijd om is, telt het als een fout antwoord:

- De speler verliest de ‘Punten aftrek bij geen antwoord’ van de vraag, niet de punten voor een fout antwoord.
- Zoals bij elk fout antwoord wordt de speler uitgesloten (tenzij de uitsluitingsmodus van de slide nog een poging toestaat, zie [Geavanceerde slide-eigenschappen](../../studio/advanced-slide-properties.md)).
- Als ‘Na een onjuist antwoord van een snelste drukker mag een volgende speler antwoorden in volgorde van binnenkomst’ is ingeschakeld in Quiz Setup ([het tabblad Geavanceerd](../../setup/other-settings-the-advanced-tab-page.md)), krijgt de volgende speler die heeft gedrukt een beurt, met een nieuwe balk. In het voorbeeld hierboven zou Team 2 de volgende zijn, daarna Team 3.

## Mededeling

Een slide van het type ‘Mededeling’ (Billboard) is een statische weergave: spelers kunnen er niets mee doen. U ontwerpt hem als een gewone vraag, met tekst, kleuren, afbeeldingen, geluiden en video’s.

Nuttige toepassingen van een mededeling zijn onder meer:

- een ronde aankondigen;
- de vraag vooraf tonen, vóór een stemvraag;
- marketinginformatie tonen in afbeeldingen, geluiden of video’s.

## Einde ronde

Een slide van het type ‘Einde ronde’ markeert het einde van een ronde. Spelers beantwoorden hem niet; u kunt hem bijvoorbeeld gebruiken om de tekst ‘Einde ronde 3’ te tonen, ontworpen met video, geluid en afbeeldingen zoals elke andere slide.

Een Einde ronde-slide heeft een ‘Einde ronde actie’ (zie [Einde ronde](../../studio/slide-and-game-formats/end-of-round.md)):

- ‘Geen actie’: alleen de slide wordt getoond.
- ‘Verliezer uitsluiten’: zet de speler met de minste punten uit het spel. Staan er meerdere spelers onderaan gelijk, dan kiest u met de pijltjestoetsen of de afstandsbediening wie er afvalt. De geselecteerde speler wordt gemarkeerd met een knipperend rood licht. Druk op de spatiebalk of Enter, of op de onderste knop van de afstandsbediening, om de geselecteerde speler uit te sluiten. Hoe u tussen gelijk geëindigde spelers beslist, bepaalt u zelf, bijvoorbeeld met een schattingsvraag.
- ‘Quizmaster Selecteert Afvaller(s)’: u selecteert een willekeurig aantal spelers om uit te sluiten, een voor een, met het toetsenbord of de afstandsbediening. De knop ‘afspelen’ onderaan het scherm zet de quiz voort als u klaar bent. De knop met de draaiende pijl maakt de uitsluitingen ongedaan, zodat u opnieuw kunt beginnen.
- ‘% Verliezers uitsluiten’: het systeem sluit het ingestelde percentage spelers met de laagste scores uit en toont daarna de scores van de overgebleven spelers.
- ‘Punten weergeven’: toont [de ranglijst](the-leaderboard.md) van de hele quiz.
- ‘Toon ronde scores’: toont de ranglijst van deze ronde.
- ‘Toon rondewinnaars’: toont de winnaar van elke ronde tot nu toe (zie [Scherm Rondewinnaars](round-winners-screen.md)).
- ‘Scores resetten’: zet alle scores terug op 0.

![](../../assets/images/image417.webp){ loading=lazy }

Een ronde is de reeks slides tussen:

- de eerste slide van de quiz en de eerste Einde ronde-slide (ronde 1);
- twee Einde ronde-slides;
- de slide na de laatste Einde ronde-slide en de laatste slide van de quiz.

Het voorbeeld hieronder toont een quiz met drie rondes.

![](../../assets/images/image418.webp){ width="595" loading=lazy }

Een Einde ronde-slide beëindigt ook een ‘Petje op petje af’-ronde: alle spelers die door Petje op petje af-vragen zijn afgevallen, kunnen weer meespelen.

!!! note
    In QuizXpress Director kunt u ook spelers in- en uitschakelen, tijdens een quiz nieuwe spelers toevoegen en scores wijzigen. Zie [QuizXpress Director](../quizxpress-director/index.md).

## Testvraag

Een ‘Testvraag’ gedraagt zich als een gewone vraag, behalve dat er geen punten worden opgeteld of afgetrokken. Gebruik hem om de spelers te laten zien hoe het systeem werkt, bijvoorbeeld als eerste vraag van de quiz.

## Demografisch

Een slide van het type ‘Demografisch opdelen’ verdeelt de spelers in groepen die tegen elkaar strijden, bijvoorbeeld in een quiz ‘mannen tegen vrouwen’ of ‘marketing tegen financiën’.

Zet in QuizXpress Studio het type van de slide op ‘Demografisch opdelen’ en voer de groepsnaam (bijvoorbeeld ‘Mannen’) in het veld ‘Demografische groep’ in. Gebruik een indeling met een vraag en zonder antwoorden, en vraag de spelers van die groep op hun buzzer te drukken, bijvoorbeeld ‘Druk op uw buzzer als u een man bent’. Zie [Demografische groepen](../../studio/slide-and-game-formats/demographic-groups.md).

!!! note
    U kunt de spelers ook vóór de start van de quiz in groepen verdelen, in Quiz Setup. Zie [Keypads groeperen](../../setup/setting-up-teams-the-teams-tab-page.md#keypads-groeperen).

## Petje op petje af

Een ‘Petje op petje af’-vraag zet elke speler die hem fout beantwoordt uit de ronde. Blijft er één speler over, dan wint die de ronde en gaat de quiz verder naar de volgende Einde ronde-slide, of naar het einde van de quiz. Beantwoorden alle overgebleven spelers de vraag fout, dan valt niemand van hen af.

## Audience Response-vragen

Een Audience Response-vraag verzamelt meningen of statistieken van uw publiek. De antwoorden worden vastgelegd maar hebben geen invloed op de scores. Druk na afloop op C om een grafiek met de verdeling van de antwoorden te tonen.

![](../../assets/images/image419.webp){ width="604" loading=lazy }

## Weddenschap

Bij een weddenschap zetten spelers een deel van hun score in op de volgende vraag, zoals bij Jeopardy. In QuizXpress Studio ziet een weddenschap-slide er zo uit:

![](../../assets/images/image420.webp){ loading=lazy }

De vraagtekst is standaard ‘Kies de inzet waarmee u op de volgende vraag wilt wedden...’, maar u kunt hem wijzigen. Elk antwoord staat voor een percentage van de score van de speler. Een speler die hier bijvoorbeeld ‘C’ antwoordt, zet 66% van zijn score in: een juist antwoord op de volgende vraag telt 66% bij zijn score op, een fout antwoord trekt het eraf. Met vijf antwoorden zijn de percentages 0%, 25%, 50%, 75% en 100%. Het percentage van een antwoord wijzigt u met de eigenschap ‘Weddenschap’ van dat antwoord.

Met ‘Weddenschap Type’ op ‘Absoluut aantal punten’ staat elk antwoord voor een aantal punten in plaats van een percentage.

In een Trivia Bord-ronde wordt een weddenschap samen met de vraag erna gespeeld, wanneer de spelers die tegel kiezen. Zie [Weddenschap](../../studio/slide-and-game-formats/wager.md) en [Trivia Bord-ronde](../../studio/slide-and-game-formats/trivia-board-round.md).

## Andere slidetypes

Ook deze slidetypes spelen op het quizscherm; ze worden met hun instellingen beschreven in het Studio-deel van de handleiding:

- [Meerderheid bepaalt](../../studio/slide-and-game-formats/majority-rules.md)
- [Snelheidsronde](../../studio/slide-and-game-formats/speed-round.md)
- [Koppelingsvraag](../../studio/slide-and-game-formats/pairing-question.md)
- [Trivia Bord-ronde](../../studio/slide-and-game-formats/trivia-board-round.md)
- [Trivia Ladder-ronde](../../studio/slide-and-game-formats/trivia-ladder-round.md)
- [Trivia Feud](../../studio/slide-and-game-formats/trivia-feud.md)
- [Bingo ronde](../../studio/slide-and-game-formats/bingo-round.md)
- [Minigames](../../studio/slide-and-game-formats/minigame.md)
