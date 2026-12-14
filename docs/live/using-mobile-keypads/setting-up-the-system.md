# Setting up the system

Mobile keypads run in one of two modes: through one of our servers on the internet (server mode), or on a local Wi-Fi network without internet (stand-alone Wi-Fi mode). You choose the mode and all other settings in Quiz Setup, see [Setting up mobile keypad support](../../setup/setting-up-mobile-keypad-support.md).

## Server mode

In server mode, Quiz Show and the players' phones connect to a buzzerpad server on the internet. Players can join with a browser or with the Smart Buzzer app, see [Using the web based mobile keypad](using-the-web-based-mobile-keypad.md) and [Using the QuizXpress mobile apps](using-the-mobile-apps.md).

### Choosing the server

Choose the server nearest to you and your players, for the best speed and so that its maintenance window falls outside your quiz. In Quiz Setup, click ‘Configure proxy / server’ on the Mobile tab and pick the server at ‘Server to use’:

| Server | Location |
|---|---|
| https://www.buzzerpad.com | Central US (the default) |
| https://www.buzzerpad.eu | Western Europe |
| https://www.buzzerpad.au | Central Australia |

In the same dialog, tick ‘Connect via proxy server’ when your network only reaches the internet through a proxy. Players browse to the server you chose, and the remote control app must use the same server (see [Remote control app – Mobile Director](using-the-mobile-apps.md#remote-control-app-mobile-director)).

### A reliable internet connection

Server mode needs a **reliable internet connection** with decent speed. QuizXpress sends little data compared to, for example, a video stream, but an unreliable connection or severe speed drops have a major impact on the quiz. If you also stream your quiz, the video stream adds its own requirements. Connect your computer to your router with a cable for a more constant and reliable connection.

Before the quiz, run the ‘Connectivity test’ in Quiz Setup: it shows the ping times of the last minute in a chart, with the time the connection was down marked in red (see [Server and connectivity test](../../setup/setting-up-mobile-keypad-support.md#server-and-connectivity-test)).

When the connection to the server drops during the quiz, Quiz Show shows a small notice in the bottom-right corner of the screen, with a short explanation and a spinner, while it reconnects. The web keypad shows ‘Reconnecting...’ at the top and connects again by itself.

### When more players turn up

You can change the range of mobile devices while the quiz runs: in QuizXpress Director, open the Mobile tab, click ‘Settings’ and then ‘Change device range’ (see [The Mobile tab](../quizxpress-director/the-mobile-tab.md#settings)).

### When the computer fails

If the computer that runs the quiz fails, you can continue the quiz on another computer from the snapshot on a USB stick. In server mode the session continues too: the PIN stays the same, the phones stay connected and players keep their score. See [Continuing on another computer with a USB stick](../../advanced/quizxpress-live-recovery-mode.md#players-with-mobile-keypads). This does not work in stand-alone Wi-Fi mode, where the session stops with the failed computer.

## Stand-alone Wi-Fi mode

In a stand-alone Wi-Fi setup, you connect your laptop to a router with a network cable. The router is the local Wi-Fi access point for the players' phones, for your device with the remote control app, and for your laptop:

![](../../assets/images/image355.webp){ width="604" loading=lazy }

The laptop gets an IP address from the router and doesn't need an internet connection. A standard, decent router supports up to about 50 players; routers that handle more connections are also available. The phones and tablets must connect to the same router. In the Smart Buzzer app, the ‘Join local Wifi game’ button is enabled once the phone finds the running quiz. Players need the app for this mode: the web keypad does not work on local Wi-Fi.

On a busy Wi-Fi network, pictures take longer to reach the phones. Set ‘Image quality’ to ‘Medium’ or ‘Low’ in the Mobile Settings of QuizXpress Director (Mobile tab, ‘Settings’) to send smaller pictures, which arrive faster.

!!! note
    Some antivirus packages come with very strict firewalls that need special setup to allow network traffic for QuizXpress. Add an exception that allows all traffic for the program *qxserver.exe* in the QuizXpress installation folder. This is not needed for the standard Windows firewall.
