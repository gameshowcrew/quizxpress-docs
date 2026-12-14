# Het systeem instellen

Mobiele keypads werken in een van twee modi: via een van onze servers op internet (servermodus), of op een lokaal wifinetwerk zonder internet (zelfstandige wifimodus). U kiest de modus en alle andere instellingen in Quiz Setup, zie [Ondersteuning voor mobiele keypads instellen](../../setup/setting-up-mobile-keypad-support.md).

## Servermodus

In servermodus maken Quiz Show en de telefoons van de spelers verbinding met een buzzerpad-server op internet. Spelers doen mee met een browser of met de Smart Buzzer-app, zie [Het webgebaseerde mobiele keypad gebruiken](using-the-web-based-mobile-keypad.md) en [De mobiele QuizXpress-apps gebruiken](using-the-mobile-apps.md).

### De server kiezen

Kies de server die het dichtst bij u en uw spelers staat, voor de beste snelheid en zodat het onderhoudsvenster van de server buiten uw quiz valt. Klik in Quiz Setup op het tabblad Mobiel op ‘Configureer proxy / server’ en kies de server bij ‘Primaire server’:

| Server | Locatie |
|---|---|
| https://www.buzzerpad.com | Midden van de VS (de standaard) |
| https://www.buzzerpad.eu | West-Europa |
| https://www.buzzerpad.au | Midden van Australië |

Vink in hetzelfde venster ‘Verbinden via proxy server’ aan als uw netwerk alleen via een proxy toegang tot internet heeft. Spelers gaan naar de server die u hebt gekozen, en de afstandsbedieningsapp moet dezelfde server gebruiken (zie [Afstandsbedieningsapp – Mobile Director](using-the-mobile-apps.md#afstandsbedieningsapp-mobile-director)).

### Een betrouwbare internetverbinding

Servermodus vraagt om een **betrouwbare internetverbinding** met een redelijke snelheid. QuizXpress verstuurt weinig gegevens vergeleken met bijvoorbeeld een videostream, maar een onbetrouwbare verbinding of flinke snelheidsdalingen hebben grote invloed op de quiz. Als u uw quiz ook streamt, stelt de videostream zijn eigen eisen. Sluit uw computer met een kabel op uw router aan voor een stabielere en betrouwbaardere verbinding.

Voer vóór de quiz de ‘Verbindingstest’ uit in Quiz Setup: die toont de pingtijden van de laatste minuut in een grafiek, met de tijd dat de verbinding weg was in rood (zie [Server en verbindingstest](../../setup/setting-up-mobile-keypad-support.md#server-en-verbindingstest)).

Valt de verbinding met de server tijdens de quiz weg, dan toont Quiz Show rechtsonder in het scherm een kleine melding met een korte uitleg en een draaiend wachtsymbool, terwijl de verbinding wordt hersteld. Het webkeypad toont bovenaan ‘Opnieuw verbinden...’ en maakt vanzelf weer verbinding.

### Als er meer spelers komen

U kunt het bereik van mobiele apparaten wijzigen terwijl de quiz loopt: open in QuizXpress Director het tabblad Mobiel, klik op ‘Instellingen’ en daarna op ‘Apparaatbereik wijzigen’ (zie [Het tabblad Mobiel](../quizxpress-director/the-mobile-tab.md#instellingen)).

### Als de computer uitvalt

Valt de computer uit waarop de quiz draait, dan kunt u de quiz op een andere computer voortzetten vanaf de momentopname op een USB-stick. In servermodus loopt de sessie ook door: de pincode blijft gelijk, de telefoons blijven verbonden en spelers houden hun score. Zie [Verdergaan op een andere computer met een USB-stick](../../advanced/quizxpress-live-recovery-mode.md#spelers-met-mobiele-keypads). Dit werkt niet in zelfstandige wifimodus: daar stopt de sessie met de uitgevallen computer.

## Zelfstandige wifimodus

Bij een zelfstandige wifi-opstelling sluit u uw laptop met een netwerkkabel op een router aan. De router is het lokale wifi-toegangspunt voor de telefoons van de spelers, voor uw apparaat met de afstandsbedieningsapp en voor uw laptop:

![](../../assets/images/image355.webp){ width="604" loading=lazy }

De laptop krijgt een IP-adres van de router en heeft geen internetverbinding nodig. Een standaard, degelijke router ondersteunt tot ongeveer 50 spelers; er zijn ook routers die meer verbindingen aankunnen. De telefoons en tablets moeten verbinding maken met dezelfde router. In de Smart Buzzer-app wordt de knop ‘Aanmelden via wifi’ ingeschakeld zodra de telefoon de lopende quiz vindt. Spelers hebben voor deze modus de app nodig: het webkeypad werkt niet op lokaal wifi.

Op een druk wifinetwerk duurt het langer voordat afbeeldingen op de telefoons aankomen. Zet ‘Beeldkwaliteit’ op ‘Gemiddeld’ of ‘Laag’ in de instellingen voor mobiele apparaten van QuizXpress Director (tabblad Mobiel, ‘Instellingen’) om kleinere afbeeldingen te versturen, die sneller aankomen.

!!! note
    Sommige antiviruspakketten hebben zeer strikte firewalls die speciaal moeten worden ingesteld om netwerkverkeer voor QuizXpress toe te staan. Voeg een uitzondering toe die al het verkeer toestaat voor het programma *qxserver.exe* in de installatiemap van QuizXpress. Voor de standaard Windows-firewall is dit niet nodig.
