# Using the web based mobile keypad

The web keypad is for quizzes where you have internet and don't want your players to install the Smart Buzzer app. Players join with any web browser on their phone or tablet.

## Joining a quiz

1. In Quiz Setup, you chose the server (‘Configure proxy / server’ on the Mobile tab), for example https://www.buzzerpad.com. See [Choosing the server](setting-up-the-system.md#choosing-the-server).
2. When the quiz starts, Quiz Show shows the server's address and a 5-digit PIN on screen.
3. Players browse to that address, enter the PIN at ‘GAME PIN’ and their name at ‘NICKNAME’, and tap ‘GO’.

Players can also scan a QR code instead of typing the address. Press Q in Quiz Show, click ‘Show QR Code’ in QuizXpress Director, or choose ‘Show/hide QR code’ in the right-click menu of the quiz screen. The QR code opens the buzzerpad website with the PIN already filled in: the PIN field is hidden and players only enter their name.

![](../../assets/images/image356.webp){ loading=lazy }

What the QR code shows is set in the Mobile Settings of QuizXpress Director (Mobile tab, ‘Settings’), under ‘QR code display settings’: ‘Show server URL’ shows the code for the web keypad and ‘Show link to mobile app stores’ a code that leads to the Smart Buzzer app. ‘Custom URL (optional)’ replaces the server address, for example with your own short link, and ‘URL extension (parameters)’ adds parameters to brand the web keypad (see [Branding the buzzerpad website](branding-the-buzzerpad-website.md)).

On a phone, the login screen also has an ‘Install our app’ link, which opens the Smart Buzzer app in the App Store or Google Play.

The web keypad uses the language of the browser: English, Dutch, French, German, Italian, Spanish, Portuguese, Korean, Latvian, Polish, Russian or Turkish. Other languages get English.

### Profile picture

On buzzerpad.com, buzzerpad.eu and buzzerpad.au, the login screen has a round button for a profile picture. Tapping it offers ‘Select’ (a picture from the phone), ‘Take Picture’ (with the camera, when the phone has one) and ‘Clear’. The picture is only sent to the quiz when you ticked ‘Allow profile pictures’ in Quiz Setup. Quiz Show then shows it on the scoreboards, in the fastest finger panel and on the bonus screen. If the picture is refused, the player sees ‘Your profile picture was rejected.’ Branded websites on their own domain don't have this button.

### Data collection form

If you set up data collection fields in Quiz Setup (see [Data collection with custom fields](../../setup/setting-up-mobile-keypad-support.md#data-collection-with-custom-fields)), players get a form right after joining. Fields can hold text, a number, a date, an e-mail address, a phone number or a yes/no switch. Mandatory fields are marked with *. Players tick a box to consent to the collection of their data; if they submit without it, they are asked to consent first. ‘SKIP’ is only there when no field is mandatory. The form is shown once per quiz: a player who joins again with the same PIN doesn't see it again, and the browser remembers the answers for the next quiz.

### Choosing a group

If you defined groups in Quiz Setup (see [Playing in groups](../../setup/setting-up-mobile-keypad-support.md#playing-in-groups)), players get ‘Please select your team’ after tapping ‘GO’ and choose their group from the list. In a quiz with tickets, they enter the ticket in the same window, ‘Ticket and team’. The group is shown after the player's name at the top of the keypad.

### Tickets

In a quiz with tickets, players get ‘Ticket required’ after tapping ‘GO’ and enter their ticket code. See [Making money by selling tickets](making-money-by-selling-tickets.md).

## Playing

At the top right of the keypad, players see the number of their keypad and, below it, the PIN of the quiz.

Some screens of the web keypad:

| ![](../../assets/images/image357.webp){ width="142" loading=lazy } | ![](../../assets/images/image358.webp){ width="141" loading=lazy } | ![](../../assets/images/image359.webp){ width="141" loading=lazy } |
|---|---|---|
| Login screen | Simple web keypad | Numeric question |
| ![](../../assets/images/image360.webp){ width="161" loading=lazy } | ![](../../assets/images/image361.webp){ width="159" loading=lazy } | ![](../../assets/images/image362.webp){ width="158" loading=lazy } |
| Promotion | Ordered question | Picture question |
| ![](../../assets/images/image363.webp){ width="163" loading=lazy } | ![](../../assets/images/image364.webp){ width="158" loading=lazy } | ![](../../assets/images/image365.webp){ width="154" loading=lazy } |
| Picture effect | Text question with picture | Multiple choice question with pictures |

Besides these, the web keypad has screens for:

- **Pairing questions**: players tap an item in one column and then its match in the other; a line connects the pair. ‘SUBMIT’ is enabled once every item has a match, ‘CLEAR’ starts again.
- **Hotspot questions**: players tap the area on the picture, then ‘SUBMIT’.
- **Bingo**: the player's Bingo card, on which they mark the called numbers, with a ‘BINGO!’ button to claim. If the host asks for it, players confirm the claim first. See [Bingo round](../../studio/slide-and-game-formats/bingo-round.md).
- **Thumbs up/thumbs down**: when the host asks the other players to judge a fastest finger answer, they vote ‘Yup’ or ‘Nope’ (see [Thumbs Up/Thumbs Down](using-the-mobile-apps.md#thumbs-upthumbs-down)).
- **Promotions**: pictures you send from the Media Player tab of QuizXpress Director with ‘Show on Mobile’ (see [Promotions](using-the-mobile-apps.md#promotions)), and the welcome image of the [App Branding](../../setup/setting-up-mobile-keypad-support.md#branding-the-mobile-app) while players wait for the first question.
- **Response chart**: when you show the chart of the answers on screen, the phones show it too.
- **Scores**: the intermediate scores and the final scores, revealed in steps.

### Jokers

If the quiz has jokers (see [Jokers](../../studio/other-functionality/jokers.md)), a joker button appears at the bottom right of the question screen. Players tap it and choose the joker to play.

### Chat

When you open a chat from the Mobile tab of QuizXpress Director, a chat button appears on the players' phones, so they can send you messages. See [Instant chat](../quizxpress-director/the-mobile-tab.md#instant-chat).

## Leaving and coming back

The browser remembers the PIN, the name and a user ID. A player who closes the page, or whose phone loses its connection, comes back on the same keypad with the same score by opening the website again and tapping ‘GO’. The back button of the browser asks ‘Leave quiz?’ first, as a reminder that the player can come back at any time.

This only works when the browser can store data. The login screen warns that private or incognito browsing is not supported: in those modes the data is erased when the browser closes, and the player may lose their points.

When the connection is slow, the keypad shows ‘Slow connection detected. If you are on Wi-Fi, please move closer to your router.’

!!! note
    We also offer to host the web keypad on your own domain, with your own company's branding. Please contact us for more information.
