# Koppelingsvraag

Bij een Koppelingsvraag koppelen spelers tekstlabels aan afbeeldingen (bijvoorbeeld landen aan vlaggen of merken aan logo’s). Op de mobiele buzzer ziet dat er als volgt uit:

| ![](../../assets/images/image46.webp){ width="159" loading=lazy } | ![](../../assets/images/image47.webp){ width="161" loading=lazy } | ![](../../assets/images/image48.webp){ width="160" loading=lazy } |
|--------------------------------------------------------------------------------|--------------------------------------------------------------------------------|--------------------------------------------------------------------------------|

Om dit soort vraag te maken, selecteert u een sjabloon met minstens *drie* afbeeldingsplaatshouders en stelt u het vraagtype in op ‘Koppelingsvraag’. Wijs daarna de juiste labels toe aan elke afbeelding:

![](../../assets/images/image49.webp){ loading=lazy }

U kunt ook de Quiz Wizard gebruiken.

![](../../assets/images/image50.webp){ width="390" loading=lazy }

Vul vervolgens de labels in en selecteer de bijpassende afbeeldingen:

![](../../assets/images/image51.webp){ width="390" loading=lazy }

Klik op **Volgende** en voltooi de wizard om de koppelingsvraag te maken.

## Hotspotvragen

Bij dit soort vraag moet de speler een plek (of meerdere plekken) op een afbeelding markeren, en is het antwoord juist wanneer die plek (of plekken) binnen het gebied valt dat de quizontwerper als juist heeft gemarkeerd.

Als we bijvoorbeeld willen dat de spelers Frankrijk op een kaart aanwijzen, kiezen we een sjabloon met één afbeelding:

![](../../assets/images/image52.webp){ width="602" loading=lazy }

Stel het invoertype in op ‘Hotspot’:

![](../../assets/images/image53.webp){ width="251" loading=lazy }

Plaats vervolgens een afbeelding van een kaart in de afbeeldingsplaatshouder en bewerk de hotspotgebieden met de **Hotspot-editor** (klik met de rechtermuisknop op de afbeelding en selecteer **Hotspots bewerken**):

![](../../assets/images/image54.webp){ loading=lazy }Markeer nu het gebied dat het juiste antwoord vormt (hier in rood). Ondersteunde gebiedsvormen zijn onder meer rechthoekige, elliptische en vrije vormen.

Er kunnen meerdere juiste gebieden worden gedefinieerd:![](../../assets/images/image55.webp){ width="602" loading=lazy }

Bij meerdere gebieden ziet het er in de Smart Buzzer-app zo uit:

![](../../assets/images/image56.webp){ width="185" loading=lazy }

Op het quizscherm onthult de afbeelding het juiste antwoord zo:

![](../../assets/images/image57.webp){ loading=lazy }

### Puntentelling bij meerdere hotspots

Wanneer een afbeelding meer dan één hotspot heeft, bepaalt de eigenschap ‘Hotspot evaluatie’ van de slide hoe de markeringen van een speler worden beoordeeld:

- **‘Gedeeltelijke overeenkomst’** (de standaard): spelers krijgen punten voor het deel van de hotspots dat ze hebben gevonden. Bij vier hotspots en 100 punten levert het vinden van twee hotspots 50 punten op. Een hotspot telt maar één keer, hoeveel markeringen er ook in staan.
- **‘Exacte overeenkomst’**: spelers krijgen de punten alleen wanneer ze alle hotspots vinden, zonder een markering ergens anders. Al het andere levert geen punten op.
- **‘Goed min fout’**: spelers krijgen punten voor de hotspots die ze hebben gevonden, en elke foute markering heft één gevonden hotspot weer op. Bij vier hotspots en 100 punten leveren drie gevonden hotspots en één foute markering 50 punten op. Een twijfelgeval weglaten kost niets, gokken wel. Een tweede markering in dezelfde hotspot telt als fout.

De Quiz Wizard biedt dezelfde keuze op de hotspotpagina, zodra er twee of meer hotspots zijn getekend.

!!! note

    Bij ‘Gedeeltelijke overeenkomst’ krijgt een speler die meer markeringen plaatst dan er hotspots zijn een lagere score (om wild gokken met veel markeringen te voorkomen).

!!! tip

    Gebruik ‘Goed min fout’ voor een vraag als “tik op alle 4 zoogdieren” met tien afbeeldingen. Bij ‘Gedeeltelijke overeenkomst’ krijgt een speler die alle tien afbeeldingen markeert nog steeds 40 van de 100 punten; bij ‘Goed min fout’ levert dat niets op.

Bij één hotspot plaatsen spelers één markering en beoordelen alle instellingen die op dezelfde manier.
