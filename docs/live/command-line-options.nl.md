# Opdrachtregelopties

U kunt QuizXpress Live (‘Quiz Show.exe’ in de programmamap van QuizXpress) starten vanuit een opdrachtvenster, een batchbestand of een snelkoppeling, met het quizbestand en een of meer opties. Typ de opties precies zoals hieronder, in kleine letters, elk beginnend met een koppelteken. Zet een waarde met spaties tussen dubbele aanhalingstekens.

Om een quiz bijvoorbeeld schermvullend in een venster zonder rand te starten:

```
"Quiz Show.exe" -windowed -borderless "C:\My quizzes\quiz1.qx"
```

## De show starten

| Optie | Wat het doet |
|---|---|
| `-quickstart` | Slaat het welkomstscherm en het aftelscherm over. |
| `-startwith=<n>` | Start de quiz bij slide nummer n, geteld vanaf 1. `-startwith=5` start bijvoorbeeld bij de 5e slide. |
| `-settingsfile=<file>` | Laadt de instellingen uit dit bestand in plaats van de huidige instellingen van Quiz Setup. Zo wisselt u eenvoudig tussen configuraties, bijvoorbeeld teamopstellingen, die u hebt opgeslagen met de knop ‘Exporteer’ in [Quiz Setup](../setup/index.md). |
| `-preferredskin=<name>` | De skin die wordt gebruikt als de skin in Quiz Setup op ‘Quiz Show laten kiezen’ staat. Studio geeft de voorkeursskin van de quiz door. Een skin die in Quiz Setup is gekozen, gaat altijd voor. |
| `-language=<0, 1 or 2>` | Voor een quiz in twee talen: 0 toont beide talen, 1 alleen de primaire taal, 2 alleen de secundaire taal. Gaat voor de instelling ‘Taal tonen’ op het [tabblad Schermen](../setup/customizing-the-look-the-screens-tab-page.md) van Quiz Setup. |
| `-nosnapshot` | Schrijft geen herstelsnapshot en biedt niet aan verder te gaan vanaf een eerdere snapshot. Zie [Herstelmodus](../advanced/quizxpress-live-recovery-mode.md). |
| `-production` | Start de quiz als productierun, zoals ‘Start Productie’ in Studio. |
| `-keepconnections` | Als de quiz herstart, krijgen de telefoons van de spelers geen bericht dat de quiz herstart, zodat ze verbonden blijven. |

## Venster en scherm

| Optie | Wat het doet |
|---|---|
| `-windowed` | Start in een gewoon venster, zodat u andere toepassingen kunt blijven gebruiken. |
| `-borderless` | Samen met `-windowed`: een venster zonder rand of titelbalk dat het scherm vult, zodat het eruitziet als volledig scherm. U kunt tijdens de show ook naar deze modus schakelen met de M-toets. |
| `-location=<x;y;width;height>` | Start in een venster zonder rand op deze positie en met deze grootte, in pixels. Bijvoorbeeld `-location=0;0;1920;1080`. |
| `-screen=<name>` | Start op deze monitor, bijvoorbeeld `-screen=DISPLAY2`. |
| `-forcedirectoron=<x;y;width;height>` | Opent QuizXpress Director bij de start, zonder rand, op deze positie en met deze grootte. |
| `-nosplash` | Toont geen opstartscherm terwijl QuizXpress Live start. |
| `-nomirror` | Toont geen spiegeling op het welkomstscherm. |
| `-showfps` | Toont het aantal beelden per seconde, om de prestaties te meten. |
| `-preload` | Laadt alle afbeeldingen, geluiden en video’s van de quiz bij de start, in plaats van op het moment dat ze nodig zijn. Gebruik dit alleen als u vertragingen merkt tijdens de quiz: het kost veel geheugen en is daarom niet geschikt voor grote quizzen. |

## Onbemand draaien

| Optie | Wat het doet |
|---|---|
| `-autorun` | Simuleert een publiek: virtuele spelers beantwoorden elke vraag en de quiz gaat vanzelf verder, zodat u de hele quiz kunt controleren zonder hem te bedienen. |
| `-autoexit` | Samen met `-autorun`: sluit QuizXpress Live na het eindscorescherm. |
| `-autorewind` | Start de quiz na het eindscorescherm opnieuw vanaf het welkomstscherm. |
| `-replay=<file>` | Speelt de quiz opnieuw af met de antwoorden uit dit resultatenbestand (het XML-bestand dat de [Analyzer](../analyzer/index.md) gebruikt). Houdt `-autorun` in. |
| `-silent` | Speelt helemaal geen geluid af. |
| `-suppressdialogs` | Toont geen dialoogvensters: geen launch checker (de meldingen gaan naar het logbestand), geen vraag om verder te gaan vanaf een snapshot en geen andere meldingen. Voor runs zonder iemand achter de computer. |
| `-suppresswillexpiredialog` | Toont niet de melding dat uw licentie bijna verloopt. |
| `-scorefile=<file>` | Schrijft aan het einde van de quiz de resultaten naar dit CSV-bestand: de antwoorden, scores en tijden van elk team. Bij vragen met meerdere antwoorden telt elk gekozen antwoord mee. |
| `-singleuser=<name>` | Start QuizXpress Live voor één speler met deze naam. QuizXpress Solo gebruikt deze optie. |
