# The final score screen

When the last slide has finished, it's time to announce the final results. Which final scoreboard is used is set on the [Scoreboards tab](../../setup/scoreboards-tab.md#final-scoreboard) of Quiz Setup: the ‘Classic’ final score screen, or the ‘Revealing Scoreboard’.

## Classic

A drum roll plays, and the top three teams are shown one by one.

![](../../assets/images/image434.webp){ loading=lazy }

The buttons at the bottom of the screen move through the score list: one screen ahead or back, or straight to the first or last screen. The rotating arrow scrolls the list automatically every few seconds. The button with the cross closes QuizXpress Live (or hover the mouse over the top right of the screen).

When QuizXpress Director is open, these buttons are not shown. Use the buttons in Director, the keyboard or the remote control instead.

| Key | What it does |
|---|---|
| Space | Next: shows the next screen of the list. |
| PageDown / PageUp | One screen ahead or back. |
| Home / End | The first or the last screen. |
| G / I | The group scores or the individual scores, when the players are divided into groups. |

To create more suspense, tick ‘Show top three teams in the order 3-2-1 by pressing next on end score screen’ on the [Scoreboards tab](../../setup/scoreboards-tab.md#final-scoreboard) of Quiz Setup (only available for the Classic scoreboard):

![](../../assets/images/image435.webp){ width="341" loading=lazy }

No scores are shown at first. Each press on ‘Next’ on the remote control, ‘Next’ in Director or the spacebar reveals third place, then second, then first, and then the rest of the list.

### Groups

When the players are divided into groups (see [Demographic](the-quiz-screen-voting-everybody-answers.md#demographic)), the final score screen shows the group scores first. Switch between group scores and individual scores with the two leftmost buttons at the bottom: the button with ‘two heads’ shows the group scores, and the button with ‘one person’/‘two persons’ toggles between individual and group scores.

![](../../assets/images/image436.webp){ loading=lazy }

## Revealing Scoreboard

The Revealing Scoreboard builds up suspense by revealing the ranking one place at a time, from the bottom up to the winner. It can scroll by itself or wait for you at every place, and it can show the top 3 on a full-screen podium. These choices are set on the [Scoreboards tab](../../setup/scoreboards-tab.md#revealing-scoreboard-settings) of Quiz Setup.

| Key | What it does |
|---|---|
| Space | Reveals the next place. |
| Backspace | Starts the reveal again from the beginning. |
| Enter | Continues the automatic scrolling after it was stopped. |

| | |
|---|---|
| ![Revealing Scoreboard: places 6 to 4](../../assets/images/revealing-scoreboard.webp){ loading=lazy } | ![Revealing Scoreboard: the top 3 full screen](../../assets/images/revealing-scoreboard-top3.webp){ loading=lazy } |

When the players are divided into groups, the Revealing Scoreboard shows the group totals first. The ‘Group ranking’ and ‘Individual ranking’ buttons in QuizXpress Director switch between the two.

## Ending or restarting automatically

On both final scoreboards, the quiz can end or restart by itself:

- ‘Automatically restart the quiz’ on the [Advanced tab](../../setup/other-settings-the-advanced-tab-page.md#automatically-restart-the-quiz) of Quiz Setup restarts the quiz after the set delay.
- The command line options `-autoexit` (together with `-autorun`) and `-autorewind` close QuizXpress Live or restart the quiz. See [Command line options](../command-line-options.md).
