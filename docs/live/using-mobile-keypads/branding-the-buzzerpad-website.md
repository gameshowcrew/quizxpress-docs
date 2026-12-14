# Branding the buzzerpad website

There are three ways to give the buzzerpad website (the web keypad) your own look:

1. **Your own domain.** We can register a domain for you and run a branded version of the website on it. Contact us at info@gameshowcrew.com for details and pricing.
2. **URL parameters.** You add parameters to the link to the website (see the table below). Link to it from your own website, so your players don't have to deal with the long link, or hide the parameters with a link shortener such as https://tinyurl.com/.
3. **An iFrame.** You embed the website in an iFrame on your own page and pass the parameters in the iFrame's link. This also lets you show your broadcast stream (for example YouTube) on the same page. If you need more information about this, contact us at info@gameshowcrew.com.

The welcome image of the App Branding in Quiz Setup is also shown on the web keypad, while players wait for the first question (see [Branding the mobile app](../../setup/setting-up-mobile-keypad-support.md#branding-the-mobile-app)). Branding is not available with a QuizXpress Home license.

## The QR code

When you show a QR code on screen (press Q in Quiz Show), players who scan it go to the web keypad with the PIN filled in. To brand that page too, add your parameters to the QR code in QuizXpress Director: on the Mobile tab, click ‘Settings’ and enter the parameters under ‘QR code display settings’ at ‘URL extension (parameters)’, without the leading `?` (for example `compact=1&themecolor=E46C0A`). ‘Custom URL (optional)’ replaces the address of the server in the QR code, for example with the address of your own page or short link. See [The Mobile tab](../quizxpress-director/the-mobile-tab.md#settings).

## Customizing with URL parameters

These are the parameters the website accepts:

| Name | Description | Example |
|---|---|---|
| name | The player name. | name=John |
| fname | The player name, and the name field can't be changed. | fname=Peter |
| themecolor | The main color of the site, in hexadecimal without `#`. It also turns off the pulsing animation of the login screen. | themecolor=FE5602 |
| logincolor | The background color of the login box, in hexadecimal without `#`. | logincolor=FFFFFF |
| loginbordercolor | The border color of the login box, in hexadecimal without `#`. | loginbordercolor=E46C0A |
| about | The about text on the login screen. Encode spaces and other special characters (a space is `%20`). | about=About%20QuizXpress |
| abouturl | The web address the about text links to. It also hides the ‘Install our app’ link. | abouturl=https://www.quizxpress.com |
| gotext | The text on the GO button (encode it like the about text). | gotext=ENTER |
| compact | Pass 1 for a more compact login screen. | compact=1 |
| logo | The full web address of your own logo, starting with `http://` or `https://`. Make the logo 120 pixels high, with a transparent background. Any other value removes the logo. | logo=https://www.quizxpress.com/logo.png |
| pin | The PIN, so the player doesn't need to enter it. The PIN field is then hidden. | pin=12345 |
| ticket | The ticket code (see [Making money by selling tickets](making-money-by-selling-tickets.md)). | ticket=AG1234F |
| tickets | Pass 1 to show a ‘TICKET’ field on the login screen, so players enter their ticket there instead of in a popup after tapping GO. Not used together with *ticket*. | tickets=1 |
| uid | A fixed user identity as a GUID (hexadecimal format XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX). | uid=aed6373a-db53-499d-9428-a7ad22289272 |
| connect | Pass 1, together with *pin* and *fname* (or *name*), to sign in automatically. | pin=12345&fname=Player1&connect=1 |

For example:

[https://buzzerpad.eu/?compact=1&logo=https://quizxpress.com/files/quiztime.png&themecolor=E46C0A&about=About%20Quiz%20Time](https://buzzerpad.eu/?compact=1&logo=https://quizxpress.com/files/quiztime.png&themecolor=E46C0A&about=About%20Quiz%20Time)

This looks as follows:

![](../../assets/images/image397.webp){ width="286" loading=lazy }

The ‘Quiz Time’ logo was uploaded to the quizxpress.com website so it could be used as a custom logo. Store your logo on your own website.
