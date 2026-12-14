# Geld verdienen met ticketverkoop

Met elektronische tickets kunnen alleen spelers met een geldige ticketcode aan uw quiz deelnemen. Dit werkt met het webkeypad op buzzerpad en met de Smart Buzzer-app, bijvoorbeeld om geld te verdienen met (online) quizzen.

Het verkopen van de tickets is aan u. Met diverse webshopplug-ins verkoopt u tickets in uw eigen webshop, of u gebruikt een online ticketplatform zoals <https://www.tickettailor.com/>. QuizXpress heeft alleen een eenvoudig tekstbestand met de ticketcodes nodig.

## Het ticketbestand

1. Maak een tekstbestand met de naam *tickets.txt* in dezelfde map als uw quiz. (Als Windows bestandsextensies verbergt en het bestand *tickets.txt.txt* wordt, werkt dat ook.)
2. Zet op elke regel één ticket. Hoofdletters en kleine letters maken niet uit.
3. Start Quiz Show: die stuurt de tickets naar de server wanneer de quiz begint.

Een regel kan uit maximaal drie delen bestaan, gescheiden door een komma, een puntkomma of een spatie:

| Regel | Betekenis |
|---|---|
| `AG1234F` | Een ticket voor één speler. |
| `AG1234F, 5` | Een ticket dat 5 spelers tegelijk kunnen gebruiken. |
| `AG1234F, 5, Marketing` | Een ticket voor 5 spelers, die in de groep ‘Marketing’ worden geplaatst. |

Regels die met `//` beginnen zijn commentaar, en lege regels worden overgeslagen. Omdat een spatie ook de delen scheidt, mogen groepsnamen in het ticketbestand geen spaties bevatten: een regel met meer dan drie delen wordt overgeslagen.

Voorbeeld:

```
// tickets sold on 12 December
AG1234F
BK5521Q, 2
TEAM01, 6, Marketing
TEAM02, 6, Sales
```

Een ticket kan door maar één speler tegelijk worden gebruikt (of door het aantal spelers op de regel), zodat spelers geen tickets kunnen delen. Een speler die vertrekt en op dezelfde telefoon opnieuw deelneemt, houdt zijn ticket.

## Groepen uit tickets

Een ticket met een groep plaatst de speler automatisch in die groep, zodat de speler er geen hoeft te kiezen. Dit wordt gebruikt als u in Quiz Setup geen groepen hebt gedefinieerd. Hebt u wel groepen gedefinieerd (zie [Spelen in groepen](../../setup/setting-up-mobile-keypad-support.md#spelen-in-groepen)), dan kiezen spelers zelf hun groep, in hetzelfde venster waarin ze hun ticket invoeren.

## Wat spelers zien

Wanneer een speler op ‘GO’ tikt, vraagt de telefoon om het ticket: ‘Ticket vereist’, *Voor deze quiz is een toegangsbewijs vereist. Voer uw ticket in:*. Met groepen heet het venster ‘Ticket en team’ en staat ook de lijst met groepen erin.

- Een ticket dat niet in het bestand staat, geeft *Dit is geen geldig ticket. Controleer of u het juiste ticket heeft ingevoerd.* Na te veel foute pogingen moet de speler even wachten voordat hij het opnieuw kan proberen.
- Een ticket dat al door het maximale aantal spelers wordt gebruikt, geeft *Dit ticket is al in gebruik door*, gevolgd door de naam en het keypadnummer van de speler.

U kunt het ticket ook in de link naar het webkeypad zetten (`ticket=AG1234F`), of een ticketveld op het aanmeldscherm tonen (`tickets=1`). Zie [De buzzerpad-website van uw eigen branding voorzien](branding-the-buzzerpad-website.md#aanpassen-met-url-parameters).

Het ticket dat elke speler heeft gebruikt, staat in de kolom ‘Ticket’ van de [weergave Spelers / Teams](../quizxpress-director/the-teams-view.md) in QuizXpress Director, en ook in de resultaten van de Analyzer.

## De tickets tijdens de quiz bijwerken

U kunt tickets toevoegen terwijl de quiz loopt, bijvoorbeeld als u op het laatste moment nog tickets verkoopt:

1. Sla de nieuwe versie van *tickets.txt* op.
2. Open in QuizXpress Director het tabblad Mobiel en klik op ‘Tickets bijwerken’.

Quiz Show meldt ‘*n* tickets geüpload naar de server.’
