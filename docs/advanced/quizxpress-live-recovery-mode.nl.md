# Herstelmodus van QuizXpress Live

Om gegevensverlies of het opnieuw moeten starten van de quiz bij een systeemstoring te voorkomen, heeft QuizXpress Live een ingebouwd herstelmechanisme. Na elke voltooide vraag slaat het systeem zijn volledige interne status op schijf op in een snapshotbestand, inclusief scores, buzzertoewijzingen, de huidige vraag enzovoort.

Het snapshotbestand wordt verwijderd als de toepassing *normaal* wordt afgesloten. Als het systeem om welke reden dan ook *abnormaal* wordt beëindigd, blijft het bestand bestaan en wordt het gedetecteerd wanneer QuizXpress Live de volgende keer start. U krijgt dan een vraag:

![Dialoogvenster voor herstel van een snapshot](../assets/images/snapshot-recovery-dialog.webp){ width="410" loading=lazy }

Als u met ‘Ja’ antwoordt, laadt het systeem de snapshot opnieuw en kunt u doorgaan waar u gebleven was. Met ‘Nee’ start het systeem normaal en wordt de snapshot verwijderd. ‘Annuleren’ sluit QuizXpress Live en bewaart de snapshot, zodat u later nog kunt kiezen. Als de quiz mobiele keypads gebruikt, toont de vraag ook de pincode en de server van de sessie die wordt voortgezet. Wat er ook gebeurt, u hoeft uw publiek dus niet lastig te vallen met het opnieuw afspelen van een deel van uw quiz.

!!! note

    Deze herstelmodus is niet actief wanneer u uw quiz vanuit QuizXpress Studio in testmodus start. Wanneer u uw quiz voor een echt publiek draait, wordt aangeraden hem te starten door te dubbelklikken op het .qx-bestand, door Quiz Show.exe te starten en handmatig een bestand te selecteren, of door de quiz vanuit QuizXpress Studio te starten met ‘Start Productie’.

## Verdergaan op een andere computer met een USB-stick

De snapshot staat op de computer waarop de quiz draait. Daar hebt u niets aan als die computer zelf uitvalt. QuizXpress Live kan daarom ook een kopie van de snapshot op een USB-stick bijhouden. Als de computer uitvalt, steekt u de stick in een tweede computer en gaat u daar verder met de quiz, met de scores zoals ze waren.

### De USB-stick voorbereiden

1. Maak een map met de naam ‘QuizXpress’ in de hoofdmap van een USB-stick (bijvoorbeeld ‘E:\QuizXpress’).
2. Steek de stick in de computer waarop de quiz draait en laat hem daar tijdens de show zitten.

Dat is alles: u hoeft geen instelling aan te zetten. Telkens wanneer QuizXpress Live een snapshot opslaat, wordt deze ook naar deze map gekopieerd. U kunt de stick zelfs plaatsen terwijl de quiz al loopt; de kopie wordt dan bij de volgende vraag gemaakt. Controleer of het werkt door na de eerste vraag in de map te kijken: daar moet een bestand staan met de naam van uw quiz, eindigend op ‘.qxsnapshot’.

!!! note
    Gebruik een gewone USB-stick. Windows behandelt externe harde schijven en SSD’s meestal als vaste schijven en die slaat QuizXpress Live over. Plaats maar één stick met een map ‘QuizXpress’.

### De tweede computer voorbereiden

Doe dit vóór het evenement:

- Installeer dezelfde versie van QuizXpress en zorg dat deze [geactiveerd](../installation/licensing.md) is.
- Kopieer het quizbestand ernaartoe. Het moet een exacte kopie zijn met **precies dezelfde bestandsnaam**, omdat de snapshot op de naam van de quiz wordt gezocht. Gebruikt uw quiz gekoppelde geluiden of video’s, kopieer die dan ook, of gebruik op beide computers een [ingepakte quiz](../studio/other-functionality/packing-and-unpacking-a-quiz.md).
- Zet uw instellingen over met de knoppen Exporteren en Importeren in [QuizXpress Setup](../setup/index.md).

Op de USB-stick komt alleen de snapshot, niet de quiz zelf. U kunt natuurlijk wel een kopie van de quiz op dezelfde stick zetten.

### Als de computer uitvalt

1. Haal de USB-stick uit de uitgevallen computer en steek hem in de tweede computer. Gebruikt u buzzers of keypads met een ontvanger, sluit dan ook de ontvanger daarop aan.
2. Start de quiz op de tweede computer door te dubbelklikken op het .qx-bestand of met ‘Start Productie’ in QuizXpress Studio.
3. QuizXpress Live vindt de snapshot op de stick en vraagt of u verder wilt gaan waar u gebleven was. Antwoord met ‘Ja’.

De quiz gaat verder bij de vraag waar hij stopte. Laat de stick zitten: de tweede computer houdt de snapshot erop nu bij.

!!! warning
    Antwoord niet per ongeluk met ‘Nee’: daarmee wordt de snapshot van de USB-stick verwijderd.

### Spelers met mobiele keypads

Spelers met een telefoon of tablet hoeven niets te doen. De tweede computer gaat verder met dezelfde sessie op de server: de pincode blijft gelijk, de telefoons blijven verbonden en iedereen houdt zijn score. Daarvoor geldt:

- De tweede computer moet verbonden zijn met internet, en in QuizXpress Setup moeten mobiele keypads zijn ingeschakeld en moet de lokale wifi-server uit staan. Het serveradres en het bereik van apparaatnummers komen uit de snapshot.
- De licentie op de tweede computer moet hetzelfde aantal mobiele keypads toestaan.
- De quiz moet minder dan vier uur geleden zijn gestart.
- Laat de quiz op de uitgevallen computer gesloten. Als u daar de oude sessie voortzet, neemt die computer de sessie over van de tweede computer.

!!! note
    Bij de lokale wifi-server gaat de sessie verloren met de computer waarop deze draaide, dus spelers moeten opnieuw deelnemen. Dat gebeurt ook als niet aan een van de bovenstaande voorwaarden is voldaan: de quiz krijgt dan een nieuwe pincode. De scores horen bij keypadnummers, en die worden opnieuw uitgedeeld in de volgorde waarin spelers deelnemen. Een speler kan daardoor de score van iemand anders krijgen. Open daarom de [weergave Teams](../live/quizxpress-director/the-teams-view.md) in QuizXpress Director en maak een foto van de namen en scores voordat u de spelers laat deelnemen. Corrigeer de scores daarna waar nodig met ‘Scores bewerken’.

Fysieke keypads en buzzers houden hun eigen nummer, dus hun scores kloppen altijd.

### Na de show

Als de quiz normaal eindigt, wordt de snapshot ook van de USB-stick verwijderd. De uitgevallen computer kan nog een eigen snapshot hebben: als die computer bij de volgende start van deze quiz vraagt of u verder wilt gaan, antwoordt u met ‘Nee’. Snapshots op de computer verlopen na vier dagen. Een snapshot op een USB-stick verloopt niet, dus verwijder oude ‘.qxsnapshot’-bestanden van de stick vóór uw volgende evenement.
