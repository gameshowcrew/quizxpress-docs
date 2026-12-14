# Controlling the quiz

During a quiz, the quizmaster gives QuizXpress Live commands, for example to:

- show a chart;
- show the scores and scroll through them;
- go to the next question;
- judge given answers (correct or incorrect).

You give these commands with the keyboard, with a wireless remote control (the QuizXpress quizmaster remote or a PowerPoint presenter), or from [QuizXpress Director](quizxpress-director/index.md) and the Director mobile app.

To learn the commands, you can let QuizXpress Live show them on screen in the [quizmaster help menu](#quizmaster-help-menu).

## Using the keyboard

### Always

| Key | What it does |
|---|---|
| Space | Next: the next screen or question. When a slide's [entrance animation](../studio/other-functionality/entrance-animations.md) is running, the first press shows the slide complete. |
| D | Opens QuizXpress Director, or brings it to the front. |
| M or F | Switches between full screen and a normal window. When Director is open, M works like its ‘Fullscreen (M)’ button. |
| Q | Shows or hides the QR code and PIN that players use to join (with mobile keypads). |
| F12 | Resets and reconnects the buzzer system, for example after the receiver was unplugged by accident. |
| Alt+F4 | Closes QuizXpress Live. |

You can also right-click the QuizXpress Live window for a menu with some of these commands (see [The context menu](starting-a-quiz/the-welcome-screen.md#the-context-menu)). Closing the window with ‘Exit’ in that menu, or with the window's close button, asks for confirmation first.

### Registration screen

| Key | What it does |
|---|---|
| Space, Enter, B or PageDown | Starts the quiz. |
| Esc or F5 | Resets the registration. |
| F1 | Registers all keypads configured in Quiz Setup at once. |

See [The keypad and buzzer registration screen](starting-a-quiz/the-keypad-and-buzzer-registration-screen.md).

### During a question

| Key | What it does |
|---|---|
| P | Pauses or resumes the countdown. While paused, Space skips to the next question. |
| + / - on the numeric keypad | While paused: adds or removes a second on the countdown (not more than the time of the question). |
| Y or J | Judges the given answer as correct. |
| N | Judges the given answer as incorrect. |
| A to F | While you judge a spoken answer to a manually judged multiple-choice question: shows the answer the player gave (see [Automatic or manual judging](starting-a-quiz/the-quiz-screen-voting-everybody-answers.md#automatic-or-manual-judging)). |
| L | Shows the Trivia Ladder full screen, or back. |
| F1 | Shows the [quizmaster help menu](#quizmaster-help-menu) (when the countdown is not running: before it starts, while paused, or after the question). |

### After a question

| Key | What it does |
|---|---|
| S | Shows or hides [the leaderboard](starting-a-quiz/the-leaderboard.md). Shift+S starts with the lowest ranks. |
| Ctrl+S | Shows the round scores. Shift+Ctrl+S starts with the lowest ranks. |
| F5 | Shows the leaderboard. |
| Ctrl+E | Shows the [round winners](starting-a-quiz/round-winners-screen.md) (per group when the players are divided into groups). |
| C or F9 | Shows or hides the [chart of answers](starting-a-quiz/chart-screen.md). |
| G or F10 | Shows or hides the [group chart](starting-a-quiz/chart-screen.md#group-chart). |
| A or F6 | Shows or hides the [response grid](starting-a-quiz/chart-screen.md#response-grid). |
| E or F7, R or F8, T, W | Opens a [score control screen](starting-a-quiz/the-leaderboard.md#score-control-screens). |
| Esc | Closes the chart, leaderboard, response grid, bonus panel or quizmaster menu. |

### Leaderboard and score control screens

| Key | What it does |
|---|---|
| Up / Down arrow | Scrolls the list. |
| PageUp / PageDown | Scrolls one page. |
| Home / End | The first or the last team (End also on the leaderboard). |
| + / - on the numeric keypad | Adds or subtracts 1 point for the selected team; with Ctrl 10 points, with Alt 100 points. |
| Pause | Starts or stops scrolling the list automatically. |
| Enter | Closes the score control screen and keeps the changes. |
| Esc | Closes the score control screen and discards the changes. |

### End of Round: dismissing players

| Key | What it does |
|---|---|
| Up / Down arrow | Selects the player to dismiss. |
| Space or Enter | Dismisses the selected player. |
| Esc | Cancels: nobody is dismissed. |

See [End of Round](starting-a-quiz/the-quiz-screen-voting-everybody-answers.md#end-of-round).

### Keys in QuizXpress Director

When the Director window has the focus, these keys work as well: Space (next), P (pause or resume), C (chart), A or F6 (response grid), G (group chart), Y (correct), N (wrong), S and Ctrl+S (scores and round scores), E, R, T and W (score control screens), M (full screen), F1 (register all keypads on the registration screen) and F12 (reset the buzzer system). While you judge a spoken answer to a manually judged multiple-choice question, A to F show the given answer, as on the quiz screen.

## Using your mobile phone or tablet

With a license for the mobile apps, you can control the quiz from your smartphone or tablet with the Mobile Director app. See [Remote control app – Mobile Director](using-mobile-keypads/using-the-mobile-apps.md#remote-control-app-mobile-director).

## Using the remote-control device

The QuizXpress hardware system includes a wireless quizmaster remote for the most important commands:

![](../assets/images/image437.webp){ width="397" loading=lazy }

!!! note
    The range of the remote control differs from that of the keypads and is about 10 meters.

If you don't use QuizXpress hardware but, for example, the Sony buzzers, you can also use a generic PowerPoint presenter, such as a Labtec® 2.4 GHz wireless notebook presenter or a Logitech R400, with the following functions:

| ![](../assets/images/image438.webp){ loading=lazy } | ![](../assets/images/image439.webp){ width="328" loading=lazy } |
|---|---|

## Quizmaster help menu { #quizmaster-help-menu }

The quizmaster help menu shows the commands that are available at that moment, with their keys, in a ring on the screen. It is meant for learning to operate the system.

![](../assets/images/image440.webp){ loading=lazy }

The menu appears by itself when ‘Show the quizmaster menu after 5 seconds’ is ticked on the [Advanced tab](../setup/other-settings-the-advanced-tab-page.md#show-the-quizmaster-menu-after-5-seconds) of Quiz Setup. This option is off by default. Because the audience would see the menu too, it only appears by itself in a test run from QuizXpress Studio: in a real show the [launch checker](starting-a-quiz/the-launch-checker.md) warns you and turns it off for that show.

You can always open the menu with F1 when the countdown is not running (before it starts, while paused, or after the question). Esc closes it.

The menu has these commands:

- ‘Advance [Space]’: go to the next slide.
- ‘Skip to End’: go to the end of the quiz (the final score screen).
- ‘Team Control [E,R,T]’: show the score control screens, where you can change points and dismiss teams.
- ‘Exit [Alt+F4]’: close QuizXpress Live.
- ‘Disconnect Base’ / ‘Reconnect Base’: disconnect or reconnect the wireless receiver.
- ‘Chart [C]’: show a chart of all answers (disabled in the example, because the question was a fastest-finger question).
- ‘Demographic Chart [G]’: show the results of each group (only when the players are divided into groups).
- ‘Scores [S]’: show the leaderboard.
