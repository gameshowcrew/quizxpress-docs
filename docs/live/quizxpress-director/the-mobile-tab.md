# The Mobile tab

The ‘Mobile’ tab shows all currently connected mobile devices. It is only shown when mobile keypads are enabled in Quiz Setup (see [Setting up mobile keypad support](../../setup/setting-up-mobile-keypad-support.md)).

![](../../assets/images/image455.webp){ loading=lazy }

## Toolbar

- **Refresh** – reload the list of connected devices.
- **Select Jingle** – let the player on the selected device choose a team jingle. Select exactly one device.
- **Send message** – send a text message to the selected player(s).
- **Blacklist player** – block the selected player so they can no longer connect to the current session. Select exactly one device.
- **Latency Test** – check the connection quality of all devices (see below).
- **Pair with Host Remote** – show the QR code to scan with the Mobile Director app (the quizmaster remote), to add this computer to the computers it can control. See [Remote control app – Mobile Director](../using-mobile-keypads/using-the-mobile-apps.md#remote-control-app-mobile-director).
- **Update Tickets** – send the tickets to the server again. Only shown when you [sell tickets](../using-mobile-keypads/making-money-by-selling-tickets.md) for the session.
- **Connection status** – a Wi-Fi symbol shows whether Quiz Show is connected to the mobile server. When it is not, the text next to it says ‘Connecting...’, ‘Reconnecting...’ or ‘Disconnected’.
- **Session PIN** – the PIN players enter to join (when running in server mode).
- **Settings** – open the ‘Mobile Settings’ window (see below).
- **Chat** – ‘Open chat for all’ or ‘Close chat for all’ (see below).
- **Close Session** – disconnect all mobile players and close the mobile session. These players are disabled and the mobile keypads stay off for the rest of the show. This can't be undone, so Director asks you to confirm. Only available when a hardware buzzer system is also set up, so the show can go on with that.

## Latency test

The latency test is mostly used when running in local Wi-Fi mode, to test whether all your players have a solid connection to your router. It sends a ping to all devices and measures the time it takes to receive a response. This is plotted behind each mobile device in a chart like this:

![](../../assets/images/image456.webp){ loading=lazy }

When a device is very slow or disconnected, the chart turns red, and you can warn the player to move closer to the access point. The test stops by itself after 30 seconds; click ‘Latency Test’ again to stop it earlier. Don't run the test during your quiz: it uses Wi-Fi bandwidth and server capacity.

## Instant chat

To chat with the players, click ‘Chat’ and choose ‘Open chat for all’:

![](../../assets/images/image457.webp){ width="171" loading=lazy }

Players then see a chat button on their phone.

![](../../assets/images/image458.webp){ width="163" loading=lazy } ![](../../assets/images/image459.webp){ width="166" loading=lazy }

With the chat button, players send chat messages to the quizmaster. They appear on the ‘Chat’ tab of Director, which is added as soon as you open the chat or a player sends a message. You see the messages per player and can reply to each player individually with ‘Send’. Right-click a message to copy it or the whole conversation.

![](../../assets/images/image460.webp){ width="416" loading=lazy }

Choose ‘Close chat for all’ to end the chat.

!!! note
    Chat is only available for players on the buzzerpad website (web buzzer), not in the Smart Buzzer app.

## Settings

The ‘Settings’ button opens the ‘Mobile Settings’ window:

![](../../assets/images/image461.webp){ width="332" loading=lazy }

### Messages

Optional messages to the devices that help players understand what's happening:

- ‘Send confirmation to mobile device when vote is received’ – reports each received answer back to the device, for example ‘We received answer D’.
- ‘Send a message when answer is not provided or not in time’ – only sends a warning when no answer was received, or the answer was not processed in time (for example, due to latency in the video stream).
- ‘Send a message when points are won or lost on open questions’
- ‘Show the right/wrong indicator after each question’ – the device shows whether the player answered correctly or incorrectly.

### Game PIN indicator

Show the game PIN on the quiz screen during the quiz: ‘Hidden’, ‘Top-Left’, ‘Top-Right’, ‘Bottom-Left’ or ‘Bottom-Right’. Tick ‘Show server address (URL)’ to show the address of the buzzer website with it. The indicator is not used in Wi-Fi mode, since no PIN is used in that mode. It looks like this:

![](../../assets/images/image462.webp){ width="310" loading=lazy }

### Mobile device settings

- ‘Mute sound’ – the keypads play no sounds.
- ‘Use simple keypad layout’ – the buzzerpad website only shows a 7-button keypad (legacy mode).
- ‘Show pictures’ – also show the pictures of the slides on the phones. With ‘Image quality’ you choose how large they are: ‘Default’, ‘Medium’ or ‘Low’. Medium and Low send smaller pictures, so they arrive faster on a busy Wi-Fi network.

### QR code display settings

Choose what the QR code on the quiz screen points to: ‘Show server URL’ (the web buzzer, as set in Quiz Setup) or ‘Show link to mobile app stores’ (the Smart Buzzer app in the iOS and Android app stores).

- ‘Custom URL (optional)’ – another address to show in the QR code and the PIN indicator, instead of the server address.
- ‘URL extension (parameters)’ – extra parameters added to the URL of the web buzzer, which can be used to brand the web keypad. See [Branding the buzzerpad website](../using-mobile-keypads/branding-the-buzzerpad-website.md).

### Server delay

This section is folded away unless a delay is set; click its title to open it.

The slider (0 to 20 seconds) delays all commands sent to the mobile devices, to synchronize them with your broadcast stream. Keep it at 0 when not streaming. For example, if the latency of your YouTube stream is about 3 seconds, set the delay to 3 seconds: when the countdown starts in the players' YouTube stream, it also starts on their device. Without the delay, the countdown on the device would start 3 seconds before the timer starts on YouTube, which is confusing.

With ‘Extend answer time with … seconds’ ticked, the system keeps accepting answers after the countdown has ended, for the time set with the slider. This compensates for stream latency: with a 5-second delay, the players at the other end of the stream still see the clock tick for 5 seconds after it has stopped in the studio, and their answers in those last 5 seconds still count.

## Changing the mobile device range during the quiz

Suppose you launched an online quiz for up to 20 players (device range ‘1-20’), and 10 minutes into your introduction another 15 players want to join. You don't have to restart the quiz and let everyone register again with a new PIN: you can change the mobile device range while the quiz is running.

On the Mobile tab, click ‘Settings’, then ‘Change device range’, and enter the ‘New range’ (for example ‘1-200’ or ‘80,90-100’). Click ‘Change now’.

![](../../assets/images/image463.webp){ loading=lazy }

Director checks the new range and asks for confirmation, then updates the server. It refuses a range with more devices than your license allows, and a range that overlaps the range of your hardware buzzers. When you make the range smaller, for example from ‘1-50’ to ‘1-20’, Director lists the device IDs that will be dropped: those players are disconnected and disabled.

The new range is kept when you continue the quiz from a snapshot, with the same PIN.
