# De buzzerpad-website van uw eigen branding voorzien

Er zijn drie manieren om de buzzerpad-website (het webkeypad) een eigen uiterlijk te geven:

1. **Uw eigen domein.** Wij kunnen een domein voor u registreren en daarop een versie van de website met uw branding draaien. Neem contact met ons op via info@gameshowcrew.com voor details en prijzen.
2. **URL-parameters.** U voegt parameters toe aan de link naar de website (zie de tabel hieronder). Verwijs ernaar vanaf uw eigen website, zodat uw spelers niet met de lange link te maken krijgen, of verberg de parameters met een linkverkorter zoals https://tinyurl.com/.
3. **Een iFrame.** U sluit de website in een iFrame op uw eigen pagina in en geeft de parameters door in de link van het iFrame. Zo kunt u ook uw uitzending (bijvoorbeeld via YouTube) op dezelfde pagina tonen. Als u hierover meer informatie nodig hebt, neem dan contact met ons op via info@gameshowcrew.com.

De welkomstafbeelding van de app-branding in Quiz Setup wordt ook op het webkeypad getoond, terwijl spelers op de eerste vraag wachten (zie [De mobiele app voorzien van uw eigen branding](../../setup/setting-up-mobile-keypad-support.md#de-mobiele-app-voorzien-van-uw-eigen-branding)). Branding is niet beschikbaar met een QuizXpress Home-licentie.

## De QR-code

Als u een QR-code op het scherm toont (druk op Q in Quiz Show), komen spelers die de code scannen op het webkeypad met de pincode al ingevuld. Om ook die pagina van uw branding te voorzien, voegt u uw parameters toe aan de QR-code in QuizXpress Director: klik op het tabblad Mobiel op ‘Instellingen’ en voer de parameters onder ‘Weergave van de QR-code’ in bij ‘URL uitbreiding (parameters)’, zonder het `?` aan het begin (bijvoorbeeld `compact=1&themecolor=E46C0A`). ‘Aangepaste URL (optioneel)’ vervangt het adres van de server in de QR-code, bijvoorbeeld door het adres van uw eigen pagina of korte link. Zie [Het tabblad Mobiel](../quizxpress-director/the-mobile-tab.md#instellingen).

## Aanpassen met URL-parameters

Dit zijn de parameters die de website accepteert:

| Naam | Beschrijving | Voorbeeld |
|---|---|---|
| name | De spelersnaam. | name=John |
| fname | De spelersnaam; het naamveld kan niet worden gewijzigd. | fname=Peter |
| themecolor | De hoofdkleur van de site, hexadecimaal zonder `#`. Zet ook de pulserende animatie van het aanmeldscherm uit. | themecolor=FE5602 |
| logincolor | De achtergrondkleur van het aanmeldvak, hexadecimaal zonder `#`. | logincolor=FFFFFF |
| loginbordercolor | De randkleur van het aanmeldvak, hexadecimaal zonder `#`. | loginbordercolor=E46C0A |
| about | De ‘over’-tekst op het aanmeldscherm. Codeer spaties en andere speciale tekens (een spatie is `%20`). | about=About%20QuizXpress |
| abouturl | Het webadres waarnaar de ‘over’-tekst linkt. Verbergt ook de link ‘Installeer onze app’. | abouturl=https://www.quizxpress.com |
| gotext | De tekst op de GO-knop (codeer die net als de ‘over’-tekst). | gotext=ENTER |
| compact | Geef 1 door voor een compacter aanmeldscherm. | compact=1 |
| logo | Het volledige webadres van uw eigen logo, beginnend met `http://` of `https://`. Maak het logo 120 pixels hoog, met een transparante achtergrond. Elke andere waarde verwijdert het logo. | logo=https://www.quizxpress.com/logo.png |
| pin | De pincode, zodat de speler die niet hoeft in te voeren. Het pincodeveld wordt dan verborgen. | pin=12345 |
| ticket | De ticketcode (zie [Geld verdienen met ticketverkoop](making-money-by-selling-tickets.md)). | ticket=AG1234F |
| tickets | Geef 1 door om een veld ‘TICKET’ op het aanmeldscherm te tonen, zodat spelers hun ticket daar invoeren in plaats van in een pop-up nadat ze op GO hebben getikt. Niet samen met *ticket* gebruikt. | tickets=1 |
| uid | Een vaste gebruikersidentiteit als GUID (hexadecimaal formaat XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX). | uid=aed6373a-db53-499d-9428-a7ad22289272 |
| connect | Geef 1 door, samen met *pin* en *fname* (of *name*), om automatisch aan te melden. | pin=12345&fname=Player1&connect=1 |

Bijvoorbeeld:

[https://buzzerpad.eu/?compact=1&logo=https://quizxpress.com/files/quiztime.png&themecolor=E46C0A&about=About%20Quiz%20Time](https://buzzerpad.eu/?compact=1&logo=https://quizxpress.com/files/quiztime.png&themecolor=E46C0A&about=About%20Quiz%20Time)

Dit ziet er als volgt uit:

![](../../assets/images/image397.webp){ width="286" loading=lazy }

Het logo ‘Quiz Time’ is naar de website quizxpress.com geüpload zodat het als eigen logo kon worden gebruikt. Zet uw logo op uw eigen website.
