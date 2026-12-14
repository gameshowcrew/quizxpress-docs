# Ondersteuning voor mobiele keypads instellen

QuizXpress ondersteunt het gebruik van mobiele telefoons en tablets als invoerapparaat. Spelers kunnen verbinding maken met een standaard webbrowser, of onze Smart Buzzer-app voor Android en iOS gebruiken. U moet een licentie hebben die mobiele keypads ondersteunt voordat u deze functie kunt activeren.

Om ondersteuning voor mobiele keypads in te schakelen, vinkt u eerst het selectievakje ‘Mobiele keypad support inschakelen’ aan. Vervolgens ziet u drie secties om te configureren:

## Servermodus

Er zijn twee manieren om het systeem met mobiele keypads te gebruiken:

1)  Met een van onze cloudservers (internet vereist voor u en uw spelers, die vanuit de hele wereld kunnen meedoen)

2)  Met een lokale wifirouter die op uw laptop is aangesloten (geen internet nodig, maar alle spelers moeten zich op één fysieke locatie bevinden om verbinding te maken met uw router)

![Het tabblad Mobiel](../assets/images/setup-mobile-tab.webp){ width="455" loading=lazy }

Er zijn verschillende opties:

- **Zonder presentatie scherm (speel alles met mobiele apparaten)** – de headless-modus. Gebruik dit wanneer er geen extern scherm of beamer beschikbaar is en u wilt dat spelers alleen op hun mobiel spelen. Let op: in dat geval worden minigames en videovragen niet ondersteund. Bij spelen in headless-modus wordt alleen het Director-scherm getoond op de computer met een geïntegreerde quizspeler (zie [QuizXpress Director](../live/quizxpress-director/index.md) voor meer informatie over Director).

- **Toon afbeeldingen op mobiele apparaten** – Geeft aan of afbeeldingen ook naar de Smart Buzzer-app / buzzerpad-browserapp worden gestuurd (let op: tijdens de quiz kunt u dit in- of uitschakelen in de Mobiele instellingen in Director).

- **Wachtkamer inschakelen** – wanneer dit aan staat, worden alle mobiele spelers direct na registratie op ‘uitgeschakeld’ gezet en kunnen ze niet aan de quiz deelnemen, hoewel hun apparaat wel de vragen toont. De host moet elke speler eerst inschakelen in Director. Gebruik dit bijvoorbeeld wanneer spelers eerst toegangsgeld moeten betalen voordat ze mogen deelnemen.

- **Schakel teamnaammoderatie in** – wanneer dit is ingeschakeld, scant de buzzerpad-server spelersnamen op grof taalgebruik uit een vooraf gedefinieerde lijst (momenteel alleen in het Nederlands, Engels en Frans) en vervangt die door ‘#####’.

- **Profielfoto’s toestaan** – spelers kunnen een profielfoto toevoegen wanneer ze meedoen. Quiz Show toont die op de scoreborden, in het paneel van de snelste drukker en op het bonusscherm.

## Gegevens verzamelen met aangepaste velden

Het systeem ondersteunt het verzamelen van gegevens van individuele gebruikers op een scherm dat verschijnt nadat zij verbinding hebben gemaakt met de quiz. De te verzamelen velden kunt u hier in Quiz Setup instellen en de vastgelegde gegevens zijn na de quiz beschikbaar in het uitvoerbestand van Analyzer.

![Het dialoogvenster Aangepaste velden](../assets/images/setup-custom-fields-dialog.webp){ width="449" loading=lazy }

Klik op ‘Aangepaste velden bewerken’ om de lijst met velden te openen. Om een veld toe te voegen, klikt u op ‘Toevoegen’ en voert u de gegevens in het pop-upvenster voor aangepaste velden in. Met ‘Bewerken’, ‘Verwijderen’, ‘Omhoog’ en ‘Omlaag’ wijzigt u de lijst.

![Het dialoogvenster Aangepast veld](../assets/images/setup-custom-field-dialog.webp){ width="296" loading=lazy }

Wanneer de gebruiker verbinding maakt, wordt een gegevensinvoerscherm getoond, zoals in het volgende voorbeeld:

![](../assets/images/image327.webp){ width="211" loading=lazy }

## Server en verbindingstest

Bij gebruik van de modus ‘Via server op het Internet’ kunt u de server selecteren waarop uw quizsessie wordt gehost door op de knop ‘Configureer proxy / server’ te klikken. De standaardserver is [www.buzzerpad.com](http://www.buzzerpad.com). Deze server staat in het zuidelijk-centrale deel van de VS. Als u in Europa woont, kunt u beter overschakelen naar [www.buzzerpad.eu](http://www.buzzerpad.eu) voor een lagere latentie.

In hetzelfde dialoogvenster kunt u ‘Verbinden via proxy server’ aanvinken wanneer uw netwerk het internet alleen via een proxy bereikt, en de URL, gebruikersnaam en het wachtwoord daarvan invoeren.

Klik op ‘Verbinding testen’ om de verbinding met de server te controleren voordat de quiz begint. De test toont de server, de status van de verbinding, de latentie en de laatste fout, als die er is. Een scrollende grafiek toont de pingtijden van de laatste minuut; de tijd dat de verbinding weg was, is rood gemarkeerd. Laat de test een tijdje openstaan om te zien of de verbinding stabiel is.

## Sectie Mobiele keypad

Hier configureert u het bereik van keypads dat verbinding kan maken met uw quiz. U kunt het bereik ook tijdens de quiz wijzigen, op het tabblad Mobile van [QuizXpress Director](../live/quizxpress-director/the-mobile-tab.md). Wanneer u ondersteuning voor mobiele keypads inschakelt, wordt het veld ‘Apparaat nummers’ standaard gevuld met de id’s 1 tot en met het maximumaantal spelers dat uw licentie toestaat.

Als u al een set buzzers of keypads hebt, kunt u die uitbreiden met spelers die op mobiele keypads spelen. In dat geval verschijnt, wanneer u ondersteuning voor mobiele keypads inschakelt, een ‘Apparaat nummers’-bereik dat begint bij de hoogste keypad- of buzzer-id die op het tabblad Buzzers is gedefinieerd. Het maximum is in dit geval het aantal dat uw licentie toestaat.

Voorbeeld: op het tabblad Buzzers geeft u aan dat u speelt met QuizXpress-keypads 1-20. Op het tabblad Mobiel schakelt u ondersteuning voor mobiele keypads in. Als u een Ultimate 50-licentie hebt (die tot 50 spelers toestaat), wordt het veld ‘Apparaat nummers’ gevuld met 21-50.

### Spelen in groepen

Wanneer u wilt dat uw publiek in groepen strijdt terwijl het mobiele apparaten gebruikt, moet u vooraf een lijst met groepen definiëren. Wanneer een speler verbinding maakt met uw quiz, wordt hem of haar op het apparaat gevraagd de groep te kiezen waarvoor hij of zij speelt.

Door op de knop ‘Groepen’ te klikken, verschijnt een formulier waarin u de groepen en het groepsgedrag kunt instellen:

![Het dialoogvenster Groepen](../assets/images/setup-mobile-groups-dialog.webp){ width="298" loading=lazy }

Met ‘Toevoegen’ en ‘Verwijderen’ voegt u groepen toe of verwijdert u ze, of klik op ‘Importeren’ om de groepsnamen in te lezen uit een Excel-bestand (eerste kolom van het eerste werkblad) of een tekstbestand (één naam per regel). In het onderste gedeelte bepaalt u het gedrag voor vragen met de snelste vinger en voor stemvragen (zie [Keypads groeperen](setting-up-teams-the-teams-tab-page.md#keypads-groeperen) voor de opties). Met ‘Spelers mogen van groep wisselen’ aangevinkt kan een speler die na de start van de quiz opnieuw meedoet een andere groep kiezen; vink het uit om spelers in de groep te houden die ze vóór de eerste vraag hebben gekozen. ‘Toon live groeps antwoordstatistieken’ toont de antwoorden per groep op het scherm terwijl de klok loopt.

### De mobiele app voorzien van uw eigen branding

Wanneer u speelt met de QuizXpress Smart Buzzer-app, klikt u op ‘App branding’ om uw eigen branding in te stellen: de kleuren, de welkomstafbeelding (getoond terwijl spelers op de eerste vraag wachten), de achtergrondafbeelding achter de vragen en het logo in de voettekst. ‘Exporteren’ slaat een branding op in een bestand en ‘Importeren’ leest die weer in, bijvoorbeeld op een andere computer; ‘Herstellen’ zet de QuizXpress-branding terug:

![Het dialoogvenster voor de huisstijl van de app](../assets/images/setup-app-branding-dialog.webp){ width="400" loading=lazy }

## Sectie Mobiele Director

In deze sectie wordt de QR-code getoond waarmee de afstandsbedieningsapp met uw computer wordt verbonden.

De app om de lopende quiz te bedienen is beschikbaar voor Android en iOS. U vindt ze hier:

| Mobile Director voor Android | <https://play.google.com/store/apps/details?id=com.gameshowcrew.quizxpressdirector> |
|-----------------------------|-------------------------------------------------------------------------------------|
| Mobile Director voor iOS     | <https://apps.apple.com/us/app/quizxpress-director/id1493187163>                    |

In de app Mobile remote kunt u meerdere computers registreren om te bedienen. Deze computers worden weergegeven met hun ‘Locatie naam’, die u in de sectie Mobile remote kunt instellen. De standaardnaam is de naam van de computer.

Om de Mobile presenter remote met de computer te verbinden, opent u de app Virtual remote en klikt u op de knop ‘plus’. Op uw mobiele apparaat opent een QR-codescanner. Scan de QR-code die in de sectie Mobile remote wordt getoond, waarna de naam die in het veld ‘Locatie naam’ is ingevoerd wordt toegevoegd aan de lijst met computers in de app Mobile remote.

‘Nieuwe code’ vervangt de QR-code door een nieuwe. Doe dit wanneer iemand die uw quiz niet meer mag bedienen de code heeft gescand: elke afstandsbedieningsapp die met de oude code was geregistreerd, moet de nieuwe code scannen.

!!! warning

    Let op: de app heeft een serverinstelling die moet overeenkomen met de server die u in Quiz Setup hebt geselecteerd. Als u wifi gebruikt, moet u ook de instelling van de app wijzigen naar ‘Wi-Fi’.

## Overige opties – Wachtkamer

Als u een quiz uitvoert met QuizXpress Mobile en meer controle wilt over wie het spel binnenkomt, kunt u de instelling ‘Wachtkamer’ gebruiken. Wanneer deze instelling actief is, zijn spelers die het spel binnenkomen standaard inactief.

Om spelers tot het spel toe te laten, schakelt u ze expliciet in op het tabblad Teams in QuizXpress Director. Een voorbeeld is een pubquiz waarbij spelers een klein bedrag moeten betalen om mee te doen: na ontvangst van de betaling van een speler kan de host die speler inschakelen.
