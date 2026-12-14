# Het tabblad Mobiel

Het tabblad ‘Mobiel’ toont alle momenteel verbonden mobiele apparaten. Het wordt alleen getoond wanneer mobiele keypads zijn ingeschakeld in Quiz Setup (zie [Ondersteuning voor mobiele keypads instellen](../../setup/setting-up-mobile-keypad-support.md)).

![](../../assets/images/image455.webp){ loading=lazy }

## Werkbalk

- **Vernieuwen** – de lijst met verbonden apparaten opnieuw laden.
- **Selecteer Jingle** – de speler op het geselecteerde apparaat een teamjingle laten kiezen. Selecteer precies één apparaat.
- **Bericht versturen** – een tekstbericht naar de geselecteerde speler(s) sturen.
- **Speler uitsluiten** – de geselecteerde speler blokkeren, zodat hij niet meer met de huidige sessie kan verbinden. Selecteer precies één apparaat.
- **Latencytest** – de verbindingskwaliteit van alle apparaten controleren (zie hieronder).
- **Koppelen met afstandsbediening** – de QR-code tonen die u met de Mobile Director-app (de afstandsbediening van de quizmaster) scant om deze computer toe te voegen aan de computers die de app kan bedienen. Zie [Afstandsbedieningsapp – Mobile Director](../using-mobile-keypads/using-the-mobile-apps.md#afstandsbedieningsapp-mobile-director).
- **Tickets bijwerken** – de tickets opnieuw naar de server sturen. Alleen zichtbaar wanneer u voor de sessie [tickets verkoopt](../using-mobile-keypads/making-money-by-selling-tickets.md).
- **Verbindingsstatus** – een wifisymbool toont of Quiz Show met de mobiele server verbonden is. Is dat niet zo, dan staat ernaast ‘Verbinden...’ of ‘Verbroken’.
- **Sessie-PIN** – de PIN die spelers invoeren om mee te doen (in servermodus).
- **Instellingen** – het venster ‘Instellingen voor mobiele apparaten’ openen (zie hieronder).
- **Chat** – ‘Chat openen voor iedereen’ of ‘Chat sluiten’ (zie hieronder).
- **Sessie Sluiten** – alle mobiele spelers loskoppelen en de mobiele sessie sluiten. Hun spelers worden uitgeschakeld en de mobiele keypads blijven de rest van de show uit. Dit kan niet ongedaan worden gemaakt, dus Director vraagt u om bevestiging. Alleen beschikbaar wanneer er ook een hardwarebuzzersysteem is ingesteld, zodat de show daarmee verder kan.

## Latencytest

De latencytest wordt vooral gebruikt in de lokale wifimodus, om te testen of al uw spelers een stabiele verbinding met uw router hebben. Hij stuurt een ping naar alle apparaten en meet hoe lang het duurt voordat er een antwoord binnenkomt. Dit wordt achter elk mobiel apparaat uitgezet in een grafiek zoals deze:

![](../../assets/images/image456.webp){ loading=lazy }

Wanneer een apparaat erg traag is of de verbinding is verbroken, wordt de grafiek rood, en kunt u de speler waarschuwen dichter bij het toegangspunt te gaan staan. De test stopt na 30 seconden vanzelf; klik nogmaals op ‘Latencytest’ om hem eerder te stoppen. Laat de test niet draaien tijdens uw quiz: hij gebruikt wifibandbreedte en servercapaciteit.

## Direct chatten

Om met de spelers te chatten, klikt u op ‘Chat’ en kiest u ‘Chat openen voor iedereen’:

![](../../assets/images/image457.webp){ width="171" loading=lazy }

Spelers zien dan een chatknop op hun telefoon.

![](../../assets/images/image458.webp){ width="163" loading=lazy } ![](../../assets/images/image459.webp){ width="166" loading=lazy }

Met de chatknop sturen spelers chatberichten naar de quizmaster. Die verschijnen op het tabblad ‘Chat’ van Director, dat wordt toegevoegd zodra u de chat opent of een speler een bericht stuurt. U ziet de berichten per speler en kunt elke speler afzonderlijk antwoorden met ‘Verzend’. Klik met de rechtermuisknop op een bericht om het bericht of het hele gesprek te kopiëren.

![](../../assets/images/image460.webp){ width="416" loading=lazy }

Kies ‘Chat sluiten’ om de chat te beëindigen.

!!! note
    Chat is alleen beschikbaar voor spelers op de buzzerpad-website (webbuzzer), niet in de Smart Buzzer-app.

## Instellingen

De knop ‘Instellingen’ opent het venster ‘Instellingen voor mobiele apparaten’:

![](../../assets/images/image461.webp){ width="332" loading=lazy }

### Berichten

Optionele berichten naar de apparaten die spelers helpen begrijpen wat er gebeurt:

- ‘Stuur een bevestiging naar het mobiele apparaat wanneer het anwoord is ontvangen’ – meldt elk ontvangen antwoord terug aan het apparaat, bijvoorbeeld ‘We hebben antwoord D ontvangen’.
- ‘Stuur een bericht als het antwoord niet of niet op tijd wordt gegeven’ – stuurt alleen een waarschuwing wanneer er geen antwoord is ontvangen, of het antwoord niet op tijd is verwerkt (bijvoorbeeld door latency in de videostream).
- ‘Stuur een bericht wanneer er punten zijn gewonnen of verloren bij open vragen’
- ‘Toon correct/incorrect na iedere vraag’ – het apparaat toont of de speler juist of onjuist heeft geantwoord.

### Spel PIN indicator

Toon de spel-PIN tijdens de quiz op het quizscherm: ‘Verborgen’, ‘Linksboven’, ‘Rechtsboven’, ‘Linksonder’ of ‘Rechtsonder’. Vink ‘Toon server URL’ aan om ook het adres van de buzzerwebsite te tonen. De indicator wordt niet gebruikt in wifimodus, omdat in die modus geen PIN wordt gebruikt. Hij ziet er zo uit:

![](../../assets/images/image462.webp){ width="310" loading=lazy }

### Instellingen mobiel apparaat

- ‘Geluid dimmen’ – de keypads spelen geen geluiden af.
- ‘Gebruik eenvoudige layout (zes meerkeuze knoppen en snelste drukker knop)’ – de buzzerpad-website toont alleen een keypad met 7 knoppen (verouderde modus).
- ‘Toon afbeeldingen’ – toont de afbeeldingen van de slides ook op de telefoons. Met ‘Beeldkwaliteit’ kiest u hoe groot ze zijn: ‘Standaard’, ‘Gemiddeld’ of ‘Laag’. Gemiddeld en Laag sturen kleinere afbeeldingen, die op een druk wifinetwerk sneller aankomen.

### Weergave van de QR-code

Kies waar de QR-code op het quizscherm naar verwijst: ‘Toon server URL’ (de webbuzzer, zoals ingesteld in Quiz Setup) of ‘Toon download link voor de mobiele app’ (de Smart Buzzer-app in de iOS- en Android-appstores).

- ‘Aangepaste URL (optioneel)’ – een ander adres om in de QR-code en de PIN-indicator te tonen, in plaats van het serveradres.
- ‘URL uitbreiding (parameters)’ – extra parameters die aan de URL van de webbuzzer worden toegevoegd, waarmee u het webkeypad een eigen huisstijl kunt geven. Zie [De buzzerpad-website van uw eigen branding voorzien](../using-mobile-keypads/branding-the-buzzerpad-website.md).

### Server vertraging

Deze sectie is ingeklapt, tenzij er een vertraging is ingesteld; klik op de titel om haar te openen.

De schuifregelaar (0 tot 20 seconden) vertraagt alle opdrachten die naar de mobiele apparaten worden gestuurd, om ze te synchroniseren met uw uitzendstream. Houd hem op 0 wanneer u niet streamt. Is de latency van uw YouTube-stream bijvoorbeeld ongeveer 3 seconden, zet de vertraging dan op 3 seconden: wanneer het aftellen in de YouTube-stream van de spelers begint, begint het ook op hun apparaat. Zonder de vertraging zou het aftellen op het apparaat 3 seconden eerder beginnen dan de timer op YouTube, wat verwarrend is.

Met ‘Verleng de antwoordtijd met … seconden’ aangevinkt blijft het systeem na afloop van het aftellen nog antwoorden accepteren, gedurende de tijd die met de schuifregelaar is ingesteld. Zo compenseert u de streamlatency: bij een vertraging van 5 seconden zien de spelers aan de andere kant van de stream de klok nog 5 seconden tikken nadat die in de studio al is gestopt, en hun antwoorden in die laatste 5 seconden tellen nog mee.

## Het bereik van mobiele apparaten tijdens de quiz wijzigen

Stel, u heeft een online quiz gestart voor maximaal 20 spelers (apparaatbereik ‘1-20’), en 10 minuten na het begin van uw introductie willen er nog 15 spelers meedoen. U hoeft de quiz niet te herstarten en iedereen opnieuw te laten registreren met een nieuwe PIN: u kunt het bereik van mobiele apparaten wijzigen terwijl de quiz loopt.

Klik op het tabblad Mobiel op ‘Instellingen’, dan op ‘Apparaatbereik wijzigen’, en voer het ‘Nieuw bereik’ in (bijvoorbeeld ‘1-200’ of ‘80,90-100’). Klik op ‘Nu wijzigen’.

![](../../assets/images/image463.webp){ loading=lazy }

Director controleert het nieuwe bereik en vraagt om bevestiging, en werkt dan de server bij. Een bereik met meer apparaten dan uw licentie toestaat wordt geweigerd, net als een bereik dat overlapt met het bereik van uw hardwarebuzzers. Maakt u het bereik kleiner, bijvoorbeeld van ‘1-50’ naar ‘1-20’, dan toont Director de apparaat-ID’s die vervallen: die spelers worden losgekoppeld en uitgeschakeld.

Het nieuwe bereik blijft behouden wanneer u de quiz vanaf een snapshot voortzet, met dezelfde PIN.
