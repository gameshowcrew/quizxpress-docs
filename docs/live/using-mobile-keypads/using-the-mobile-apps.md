# Using the QuizXpress mobile apps

QuizXpress Mobile has two apps, both available for Android and iOS:

- **QuizXpress Smart Buzzer**, the app for the players. Before your first quiz, ask your players to install the free app from their phone's app store: they search for *QuizXpress Smart Buzzer*, install it, and they're good to go.
- **QuizXpress Director**, the app for the host. With it you control the quiz (show the next question, reveal the answer, show intermediate scores or charts), manage teams (change scores or team names), start minigames, play sounds from a sound pad and more.

![](../../assets/images/image366.webp){ width="226" loading=lazy }

## QuizXpress Smart Buzzer app

When players start the app, they enter their name and choose how to join the game:

![](../../assets/images/image367.webp){ width="177" loading=lazy }

- ‘Join game with PIN’: for a quiz over the internet. Players enter the PIN that Quiz Show shows on screen.
- ‘Join local Wifi game’: for a quiz on a local Wi-Fi network (see [Stand-alone Wi-Fi mode](setting-up-the-system.md#stand-alone-wi-fi-mode)). The button is enabled once the phone finds the quiz running on the Wi-Fi network it is connected to.
- ‘Join by QR scan’: players scan the QR code that Quiz Show shows on screen.

Once players have joined, the app shows the welcome image of your branding (see [Branding the mobile app](../../setup/setting-up-mobile-keypad-support.md#branding-the-mobile-app)).

If you set a Jingles folder in Quiz Setup, players see a list of all sound fragments in it, and each player chooses a jingle. Quiz Show plays it:

- with the bonus points: the jingle of the player who was first to give the correct answer, when the bonus points screen is shown;
- on a fastest finger question: the jingle of the player who pressed first, while that player's name appears on screen;
- with the intermediate scores: the jingle of the player ranked first, when the leaderboard is shown.

!!! note
    As quizmaster, you can let a player choose a jingle at any time with ‘Select Jingle’ on the Mobile tab of QuizXpress Director.

### Question types

The Smart Buzzer supports a range of question types:

| ![](../../assets/images/image368.webp){ width="96" loading=lazy } | ![](../../assets/images/image369.webp){ width="96" loading=lazy } | ![](../../assets/images/image370.webp){ width="96" loading=lazy } | ![](../../assets/images/image371.webp){ width="96" loading=lazy } | ![](../../assets/images/image372.webp){ width="95" loading=lazy } |
|---|---|---|---|---|
| Fastest finger | Multiple choice: regular, ordered, multiple answers, eliminator | First letter | Full text | Numeric |
| ![](../../assets/images/image373.webp){ width="98" loading=lazy } | ![](../../assets/images/image374.webp){ width="99" loading=lazy } | ![](../../assets/images/image375.webp){ width="100" loading=lazy } | ![](../../assets/images/image376.webp){ width="100" loading=lazy } | ![](../../assets/images/image377.webp){ width="98" loading=lazy } |
| Multiple choice with picture | Multiple choice with picture effect | Fastest finger with picture | Multiple choice with picture answers: regular, ordered, multiple answers | Numeric or first letter with picture |

The ‘First letter’ screen shows the parts of a question screen:

- At the top left, the number of the player's keypad.
- At the top right, the player's name.
- The top bar, with the number of the question (for example the first question of 21), a trophy with the number of points that can be won (approximate; when the points decrease over time, this number goes down), and a clock that counts down the seconds left. During the last 5 seconds the clock blinks.
- Below it, the letter grid to answer the question.

The app also plays Bingo: regular Bingo and Trivia Bingo with app version 1.6 or later, custom Bingo patterns with version 1.8 or later. See [Bingo round](../../studio/slide-and-game-formats/bingo-round.md).

### Feedback and scores

After each question, the Smart Buzzer shows whether the player was right or wrong, and whether they won bonus points:

| ![](../../assets/images/image378.webp){ width="109" loading=lazy } | ![](../../assets/images/image381.webp){ width="109" loading=lazy } | ![](../../assets/images/image382.webp){ width="109" loading=lazy } |
|---|---|---|
| Correct answer | Bonus points animation | Bonus points won |

On a fastest finger question with a limited number of attempts, the phone of a player who has used all attempts turns grey after the last wrong answer. When nobody can buzz any more, the question ends on the phones too.

Scores are shown on the phone as well. The final scores come in two or three steps: first an announcement, then the player's place in the top 3 (if they are in it), and finally their own score and rank.

| ![](../../assets/images/image383.webp){ width="136" loading=lazy } | ![](../../assets/images/image384.webp){ width="137" loading=lazy } | ![](../../assets/images/image385.webp){ width="137" loading=lazy } | ![](../../assets/images/image386.webp){ width="137" loading=lazy } |
|---|---|---|---|
| Intermediate scores | Announcing the final scores | Place in the top 3 | Score, rank and top 3 |

### App or web keypad

Players need the app to play over local Wi-Fi, and only the app lets them choose a jingle. For a quiz over the internet, the web keypad on buzzerpad works just as well without installing anything (see [Using the web based mobile keypad](using-the-web-based-mobile-keypad.md)). Ask players who use the app to install the latest version from the app store.

## Promotions

Both the Smart Buzzer app and the web keypad can show ‘promotional’ pictures during the quiz or during a break. You send them from the Media Player tab of QuizXpress Director (see [The Media Player tab](../quizxpress-director/the-media-player-tab.md)). First add your picture to the list of media, then select it and click ‘Show on Mobile’ in the toolbar.

![](../../assets/images/image387.webp){ width="526" loading=lazy }

## Thumbs Up/Thumbs Down

In this game mode, players earn extra points by judging another player's spoken answer to an open question. It is meant for situations where you can talk with the players directly (so not for a streamed quiz). It works as follows:

1. A fastest finger question is presented to the players. A buzzer appears on all phones.
2. One player thinks they know the answer and buzzes; all others are locked out.
3. On the Director screen or in the Director app, a judgment popup appears with ‘Wrong’, ‘Poll’ and ‘Right’ buttons.

    ![](../../assets/images/image388.webp){ width="145" loading=lazy }

4. You listen to the player's answer. You can judge it right away, or tap ‘Poll’ to let the other players vote whether *they* think the answer is right.
5. On the other players' phones, a thumbs up/thumbs down poll appears for 10 seconds (on the web keypad with the buttons ‘Yup’ and ‘Nope’). Players vote, or abstain, in which case they cannot lose points.
6. You judge the answer with ‘Right’ or ‘Wrong’. The player who buzzed wins or loses points (depending on the question's settings). The other players win or lose 50% of the question's points, depending on whether they judged the answer correctly.

This keeps all players engaged in a fastest finger round: not only the fastest player, but everyone can win points.

## Remote control app – Mobile Director

To control the quiz from your tablet or phone, use the QuizXpress Director app for iOS and Android.

### Registering your computer

You register each computer you want to control once:

1. In the app, tap the yellow ‘plus’ button at the bottom right. A QR code scanner opens.
2. Scan the QR code of the computer. You find it in Quiz Setup, on the Mobile tab under ‘Mobile host remote’ (see [Mobile host remote section](../../setup/setting-up-mobile-keypad-support.md#mobile-host-remote-section)), and while the quiz runs in QuizXpress Director, with ‘Pair with Host Remote’ on the Mobile tab.
3. The computer appears in the app's list with its ‘Location name’ from Quiz Setup (by default the name of the computer).

‘New code’ in Quiz Setup replaces the QR code. Every app that registered the old code then has to scan the new one.

After starting a quiz, tap the computer in the list: the app connects to the quiz session.

!!! note
    The server selected in the app must be the same as the server selected in Quiz Setup. Tap the menu button ![](../../assets/images/image390.webp){ .inline-icon width="23" } at the top left of the app, tap ‘Settings’ and check ‘Mobile server to connect to’. For how to choose the server (or local Wi-Fi) in Quiz Setup, see [Choosing the server](setting-up-the-system.md#choosing-the-server).

| Mobile server to connect to | Server in Quiz Setup |
|---|---|
| Central US | https://www.buzzerpad.com |
| Western Europe | https://www.buzzerpad.eu |
| Central Australia | https://www.buzzerpad.au |
| Local Wi-Fi | On local Wi-Fi (without server) |

### The tabs of the app

Once connected to the running quiz, the Director app has 5 tabs:

| ![](../../assets/images/image391.webp){ width="103" loading=lazy } | ![](../../assets/images/image392.webp){ width="114" loading=lazy } | ![](../../assets/images/image393.webp){ width="113" loading=lazy } | ![](../../assets/images/image394.webp){ width="116" loading=lazy } | ![](../../assets/images/image395.webp){ width="115" loading=lazy } |
|---|---|---|---|---|
| Remote control | Start, stop and control minigames | Navigate the questions of the quiz | Players and scores | Sound Pad to play sound effects |

### Remote control

The remote control tab controls the quiz. It has these buttons:

- **Leaderboard**: shows the current ranking. The top 22 are shown first; Up and Down scroll through the scores. The E, R and T buttons show the extended score screens (see [Score control screens](../starting-a-quiz/the-leaderboard.md#score-control-screens)).
- **Response Grid**: shows a grid with, for each player, whether they answered the current multiple choice question right or wrong, or not at all.
- **Chart**: shows a chart with the number of votes for each answer.
- **Round Scores**: shows the scores of the current round.
- **Round Winners**: shows the winner of each round.
- **Pause/Resume**: pauses or resumes the countdown.
- **Stop**: ends the current question while the clock is paused.
- **Up/Down**: scrolls the ranking when there are more than 22 players.
- **Next**: goes to the next slide, the next step of a minigame or the next end of question action (see [End of Question actions](../../setup/end-of-question-actions.md)).
- **Right/Wrong**: judges the spoken answer to a fastest finger question.
- **Volume**: changes the playback volume of Quiz Show.

!!! note
    The E, R and T buttons and the volume control are available in the Android app.

When you connect the app to Quiz Center, you can filter the list of quizzes.

### Minigames

The minigames tab starts minigames on the fly. Select a minigame and press the button. Advance through the minigame with the arrow button.

### Questions

The questions tab shows all questions with their correct answers, notes and a thumbnail of the slide. Visited slides are yellow; the current question is green. On a Trivia Feud slide, the app also shows the survey answers.

The toolbar at the bottom has these buttons:

- **Pause**: pauses and resumes the countdown.
- **Stop**: ends a question while the timer is paused.
- **Chart**: shows a response chart of the current question.
- **Leaderboard**: shows the current intermediate scores.
- **Current/List**: switches between the details of the current question and the list of all questions.
- **Next** (arrow): goes to the next slide.

After each ‘everyone answers’ question, the app shows the number of players who answered correctly (green), incorrectly (red) and not at all (blue).

![](../../assets/images/image396.webp){ width="189" loading=lazy }

### Players

The players tab shows all players and their scores. The buttons at the top:

- Refresh the page.
- Edit a player: name, score, keypad number (for a physical keypad).
- Add a player: name, score, keypad number (for a physical keypad).
- Disable a player.
- Delete a player.

### Sound Pad

The Sound Pad tab plays up to 12 different sound effects in Quiz Show. The sound effects come from a folder that you set in Quiz Setup (see [Configuring sounds – the Sounds tab page](../../setup/configuring-sounds-the-sounds-tab-page.md)).
