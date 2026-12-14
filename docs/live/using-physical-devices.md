# Using physical devices

A full-blown QuizXpress system setup with hardware might look as follows:

![](../assets/images/image349.webp){ width="514" loading=lazy }

In this setup, all QuizXpress-supported hardware elements are used: keypads/buzzers, Galaxy wristbands, and scoreboards. As you can see, a separate receiver is used for each type of device.

Which buzzer system you use, and the numbers of the keypads taking part, is set on the [Buzzers tab](../setup/configuring-your-hardware-the-buzzers-tab-page.md) of Quiz Setup. To check that every keypad or buzzer works, and to check the batteries of the QuizXpress dome buzzers, use [Buzzer Test](../setup/testing-your-buzzer-setup.md).

## Using the QuizXpress keypads, buzzers and buzzer poles

Both QuizXpress keypad types, the regular and the Plus keypad, have six buttons and a fastest-finger button. When a question is presented, pressing one of the buttons lights up the red transmission indicator light on the top right-hand side of the keypad, meaning it is sending its choice to the wireless receiver attached to the computer running QuizXpress Live. While the red light keeps lighting up, the keypad is trying to send the choice to the receiver. When the top left-hand green light flashes, the signal was successfully processed. If the transmission was unsuccessful, the red LED flashes a few times.

### The QuizXpress Device Programmer

The QuizXpress keypads are paired with a single receiver, and each receiver has a unique serial number (so if you want to order a backup receiver, be sure to provide the serial number). The QuizXpress Device Programmer pairs a keypad with the connected receiver and gives it a number. You find it in the Windows Start menu as ‘QuizXpress Device Programmer’, and in QuizXpress Studio under ‘External’ in the ‘Tools’ group of the ‘Home’ tab.

| ![](../assets/images/image350.webp){ width="287" loading=lazy } | ![](../assets/images/image351.webp){ width="288" loading=lazy } |
|---|---|

To start, connect the receiver to the computer and choose the receiver type in the receiver dropdown box (for example ‘Basic Receiver’, ‘Plus Receiver’, ‘Buzzer Receiver’ or ‘Torch Receiver’). Enter the range of numbers you are going to program and press ‘Connect’. A green checkmark appears when the connection to the receiver was successful.

The name of the button that programs a device depends on the receiver type: ‘Set Keypad’, ‘Set Buzzer’ or ‘Set Torch’.

### Keypads and the remote control

You can program the number (id) of a single keypad, or semi-automatically for a whole set of keypads (you still have to press the ‘hand’ and ‘B’ buttons on each keypad). To program a single keypad, enter the number in the ‘Keypad to set’ field, click ‘Set Keypad’, and within 4 seconds press both the ‘hand’ and ‘B’ buttons on the keypad (see the picture on the right).

Setting a keypad's number also pairs the keypad with the connected receiver.

To pair the QuizXpress remote control, click ‘Set Remote’ and press the Power and Up buttons on the remote at the same time.

### Buzzers

To program the QuizXpress buzzers, click ‘Set Buzzer’. The yellow light on the receiver lights up. Now press the B button and the big button together, and keep the big button pressed until it flashes. Once it flashes, wait until the yellow light goes off, then press the buzzer. The buzzer's number now appears in the programmer.

To program the QuizXpress Galaxy RGB buzzers, follow the same steps, but press C and the big button instead of B and the big button, until the buzzer flashes.

The buzzers make a sound of their own. To hear only the sounds from the computer, see ‘Disable sound on buzzers (hardware)’ on the [Sound tab](../setup/configuring-sounds-the-sounds-tab-page.md) of Quiz Setup. The lights of the Galaxy RGB buzzers and the Torches are controlled from the [Galaxy tab](quizxpress-director/the-galaxy-tab.md) of QuizXpress Director.

### Torches

To program the QuizXpress Torches, choose ‘Torch Receiver’, enter the number in the ‘Torch to set’ field and click ‘Set Torch’.

### Sparkle buzzer poles and the Luminous quiz table

The Sparkle buzzer poles and the Luminous quiz table use the same receiver as the QuizXpress buzzers.

To program a Sparkle buzzer pole:

1. Switch off the buzzer.
2. Click ‘Set Buzzer’ in the Device Programmer.
3. Press the buzzer button on the Sparkle and switch the Sparkle on again.
4. It flashes, to show it is programmed with the number shown in the programmer.

![](../assets/images/image352.webp){ width="106" loading=lazy }

To program a Luminous quiz table:

1. Switch off the Luminous.
2. Click ‘Set Buzzer’ in the Device Programmer.
3. Press the small black button next to the On/Off button on the Luminous and switch the Luminous on again.
4. It flashes, to show it is programmed with the number shown in the programmer.

## Using the Fleetwood Reply Systems keypads

| ![](../assets/images/image353.webp){ width="193" loading=lazy } | Fleetwood Reply Mini keypads have five buttons. When a question is shown, pressing one of the buttons lights up the transmission indicator light at the top of the keypad, meaning it is sending its choice to the wireless receiver attached to the computer running QuizXpress Live. When the light turns red, the response has not been received, and the participant should try again. When the light turns green, the signal has been successfully processed. |
|---|---|

## Using the Sony buzzers

Sony Buzz!™ buzzers come in two flavors: wired and wireless. They have four colored buttons, for the multiple-choice answers A (blue), B (orange), C (green) and D (yellow), and one big red button that can light up.

In QuizXpress Live, the multiple-choice answers have the same colors as the four buttons on the buzzer.

| ![](../assets/images/image354.webp){ width="65" loading=lazy } | Once a question is shown in QuizXpress Live, the red buttons of all buzzers light up (except those of players already dismissed from the game), meaning the buzzers are waiting for input. |
|---|---|

On a multiple-choice question, either [voting](starting-a-quiz/the-quiz-screen-voting-everybody-answers.md) or [fastest finger](starting-a-quiz/the-quiz-screen-voting-everybody-answers.md#fastest-finger), a player presses one of the colored buttons to answer. On an open question (which is always fastest finger), the red button must be pressed to answer.

On a fastest-finger question, the red light of the player who pressed first starts blinking. On an open question, the player tells their answer to the quizmaster, who judges it. On a multiple-choice question, the player has already answered with one of the colored buttons, and QuizXpress Live judges the answer and adds or subtracts points.

If the answer was wrong, the countdown continues. The player who answered incorrectly can no longer answer the current question, so their buzzer does not light up until the next question is shown.
