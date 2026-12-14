# The quiz screen

After the countdown video, the quiz screen appears and the slides of your quiz are played. This page describes what happens on the screen for the different kinds of slides, starting with a voting question, where everybody answers.

## Voting (everybody answers)

The ‘Information Panel’ at the top of the screen shows:

1. The countdown timer. It counts down from the time set for the question in QuizXpress Studio. Below the timer you see the position of the question in the quiz, as question number/total number of questions.
2. The players who have answered. First it shows a grid of squares, one for each keypad, for an overall picture. When only a few keypads are left, it shows their numbers, and when even fewer are left, the names of the players as set in Quiz Setup, so you can see who still has to answer.
3. The number of players who have answered.
4. The number of points for a correct answer. Points may decrease over time, depending on the slide's settings in Studio.

![](../../assets/images/image407.webp){ loading=lazy }

When every player has answered, or the time is up, the system judges all answers and adds or subtracts points. A chart at the top of the screen shows:

| | |
|---|---|
| ![](../../assets/images/image408.webp){ width="368" loading=lazy } | The number of players who answered correctly, who answered incorrectly, and who did not answer at all. |

With the Sony buzzers, a voting question works slightly differently. Instead of a counter at the top of the screen, a panel with the name and avatar of each team pops up as it answers. When everyone has pressed their buzzer, or the countdown has reached zero, QuizXpress Live shows all the chosen answers, judges them, and shows the total scores of all teams:

| ![](../../assets/images/image409.webp){ width="160" loading=lazy } | ![](../../assets/images/image410.webp){ width="166" loading=lazy } | | ![](../../assets/images/image411.webp){ width="155" loading=lazy } |
|---|---|---|---|
| ![](../../assets/images/image412.webp){ loading=lazy } | | ![](../../assets/images/image413.webp){ loading=lazy } | ![](../../assets/images/image414.webp){ loading=lazy } |

Whether each vote is shown on screen is set with ‘Show individual feedback during voting (<20 players)’ on the [Advanced tab](../../setup/other-settings-the-advanced-tab-page.md) of Quiz Setup.

## What you see on every slide

- **Entrance animations.** When the question and answers have an [entrance animation](../../studio/other-functionality/entrance-animations.md), it plays after the slide transition. The countdown starts when everything is on the screen, unless the slide's ‘Countdown during animation’ is on. The first press on Space (or ‘Next’) shows the slide complete at once; the next press advances as usual. To play all slides without these animations, untick ‘Slide animations’ in the menu you get when you right-click the command buttons of [QuizXpress Director](../quizxpress-director/index.md).
- **Animated GIFs** on a slide play during the countdown.
- **Quizzes in two languages** show both languages side by side, or only one of them, as set with ‘Show language’ in the ‘Dual Language’ section of the [Screens tab](../../setup/customizing-the-look-the-screens-tab-page.md) of Quiz Setup. The command line option `-language` overrides this setting (see [Command line options](../command-line-options.md)).
- **Profile pictures.** Players on a phone or tablet who have a profile picture are shown with it in the fastest-finger panel, the bonus screen and the scoreboards.
- **Mobile connection.** When the connection to the mobile keypad server drops, a small notice with a spinner appears in the bottom-right corner while QuizXpress Live reconnects.

## Fastest finger / lock-out { #fastest-finger }

With a fastest-finger question, only the first player to press their buzzer can answer. A wrong answer costs points, and the countdown continues:

- With ‘Lock-out on wrong answer’ on (the usual setting), the player who answered wrong cannot answer this question again, and the other players get a chance to buzz. When nobody can buzz any more, the question ends.
- Without lock-out, the player can buzz again, as many times as the slide's ‘Answer attempts’ allows. When every player has used all attempts, the question ends and the correct answer is shown.
- With ‘Continue after correct answer’, the question goes on after a correct answer, so others can still buzz. The correct answer is only shown when the question ends.

These settings are described under [Advanced slide properties](../../studio/advanced-slide-properties.md).

A bar at the bottom of the screen shows the name and avatar of the player who pressed first, the answer that was given and the points gained or lost. A big green checkmark means the answer was correct.

The Information Panel at the top of the screen shows, in separate boxes, the players who buzzed in and the time at which they pressed, ordered from left to right, starting with the fastest. It also shows the points to be gained, which can decrease over time. There is no count of players who answered, as that doesn't apply to a fastest-finger question.

| ![](../../assets/images/image415.webp){ loading=lazy } | ![](../../assets/images/image416.webp){ loading=lazy } |
|---|---|

### Automatic or manual judging

With ‘Auto judge’ on for a multiple-choice question in QuizXpress Studio, QuizXpress Live judges the answer as soon as a player presses a multiple-choice button on their buzzer. Players then answer with the A-B-C-D buttons.

With ‘Auto judge’ off, players buzz in with the big button and give their answer out loud, and you judge it with the keyboard (Y or N), the remote control or QuizXpress Director (see [Controlling the quiz](../controlling-the-quiz.md)). Buzzers without multiple-choice buttons, such as the Sparkle poles, always work this way.

While you judge a spoken answer to a manually judged multiple-choice question, you can press the letter of the answer the player gave (A to F). The answer then appears in the buzzer panel, blinking in the color of that answer, so the audience sees what was said.

### Time to answer { #time-to-answer }

You can limit how long the player who buzzed in has to give their answer: set ‘Time to answer’ for the slide in QuizXpress Studio (see [Question](../../studio/slide-and-game-formats/question.md#time-to-answer-on-fastest-finger-questions)). Without it, the player can take as long as the quizmaster allows.

As soon as a player buzzes in, a bar along the top of the screen runs down from right to left, going from green via amber to red. In QuizXpress Director the ‘Answer is Wrong’ button shows the same bar, so you can see how much time is left.

![Time to answer bar at the top of the screen, three teams in line](../../assets/images/time-to-answer-bar.webp){ loading=lazy }

If you haven’t judged the answer when the time runs out, it counts as a wrong answer:

- The player loses the ‘Points to lose on no answer’ of the question, not the points for a wrong answer.
- As with any wrong answer, the player is locked out (unless the slide’s lock-out mode allows another try, see [Advanced slide properties](../../studio/advanced-slide-properties.md)).
- With ‘Allow the 'next in line' to answer fastest finger questions after a wrong answer’ switched on in Quiz Setup ([the Advanced tab page](../../setup/other-settings-the-advanced-tab-page.md)), the next player who buzzed gets a turn, with a new bar. In the example above Team 2 would be next, then Team 3.

## Billboard

A Billboard slide is a static display: players cannot interact with it. You design it like a normal question, with text, colors, pictures, sounds and videos.

Useful applications of a Billboard slide include:

- announcing a round;
- showing the question as a preview before a voting question;
- showing marketing information in pictures, sounds or videos.

## End of Round

A slide of type ‘End of Round’ marks the end of a round. Players do not answer it; you could use it to display the text ‘End of Round 3’, designed with video, sound and pictures like any other slide.

An End of Round slide has an ‘End of round action’ (see [End of round](../../studio/slide-and-game-formats/end-of-round.md)):

- ‘No action’: only the slide is shown.
- ‘Disable one loser’: dismisses the player with the fewest points. If several players are tied at the bottom, you select the one to dismiss with the arrow keys or the remote control. The selected player is highlighted with a blinking red light. Press the spacebar or Enter, or the bottom button on the remote, to dismiss the selected player. How you decide between tied players is up to you, for example with an estimation question.
- ‘Quizmaster selects losers’: you select any number of players to dismiss, one by one, with the keyboard or the remote. The ‘play’ button at the bottom of the screen continues the quiz when you are done. The button with the rotating arrow undoes the dismissals, so you can start over.
- ‘Dismiss % of losers’: the system dismisses the set percentage of players with the lowest scores, and then shows the scores of the players who are left.
- ‘Show scores’: shows [the leaderboard](the-leaderboard.md) of the whole quiz.
- ‘Show round scores’: shows the leaderboard of this round.
- ‘Show Round Winners’: shows the winner of each round so far (see [Round winners screen](round-winners-screen.md)).
- ‘Reset scores’: sets all scores back to 0.

![](../../assets/images/image417.webp){ loading=lazy }

A round is the set of slides between:

- the first slide of the quiz and the first End of Round slide (round 1);
- two End of Round slides;
- the slide after the last End of Round slide and the last slide of the quiz.

The example below shows a quiz with three rounds.

![](../../assets/images/image418.webp){ width="595" loading=lazy }

An End of Round slide also ends a ‘Last Man Standing’ round: all players who were dismissed by Last Man Standing questions can play again.

!!! note
    You can also enable and disable players in QuizXpress Director, add new players during a quiz, and change scores. See [QuizXpress Director](../quizxpress-director/index.md).

## Test Question

A ‘Test Question’ behaves like a normal question, except that no points are added or subtracted. Use it to show the players how the system works, for example as the first question of the quiz.

## Demographic

A ‘Demographic’ slide divides the players into groups that compete against each other, for example in a ‘battle of the sexes’ or ‘marketing versus finance’ quiz.

Set the type of the slide to ‘Demographic’ in QuizXpress Studio and enter the group name (for example ‘Males’) in the ‘Demographic group’ field. Use a layout with a question and no answers, and ask the players of that group to press their buzzer, for example ‘Please press your buzzer if you are male’. See [Demographic groups](../../studio/slide-and-game-formats/demographic-groups.md).

!!! note
    You can also divide the players into groups before the quiz starts, in Quiz Setup. See [Grouping keypads](../../setup/setting-up-teams-the-teams-tab-page.md#grouping-keypads).

## Last Man Standing

A ‘Last Man Standing’ question dismisses every player who answers it incorrectly from the round. If one player is left, that player wins the round, and the quiz moves on to the next End of Round slide, or to the end of the quiz. If all remaining players answer incorrectly, none of them is dismissed.

## Audience response questions

An audience response question collects opinions or statistics from your audience. The answers are recorded but do not affect the scores. Afterwards, press C to show a chart with the distribution of the answers.

![](../../assets/images/image419.webp){ width="604" loading=lazy }

## Wager question

With a wager question, players bet part of their score on the next question, as in Jeopardy. In QuizXpress Studio a wager slide looks like this:

![](../../assets/images/image420.webp){ loading=lazy }

The question text is ‘Please place your bet for the next question…’ by default, but you can change it. Each answer stands for a percentage of the player's score. For example, a player who answers ‘C’ here bets 66% of their score: a correct answer to the next question adds 66% to their score, a wrong answer takes it off. With five answers the percentages are 0%, 25%, 50%, 75% and 100%. You can change the percentage of an answer with its ‘Wager’ property.

With ‘Wager Type’ set to ‘Points’, each answer stands for a number of points instead of a percentage.

In a Trivia Board round, a wager is played together with the question that follows it, when the players choose that tile. See [Wager](../../studio/slide-and-game-formats/wager.md) and [Trivia Board round](../../studio/slide-and-game-formats/trivia-board-round.md).

## Other slide types

These slide types also play on the quiz screen; they are described with their settings in the Studio part of the manual:

- [Majority Rules](../../studio/slide-and-game-formats/majority-rules.md)
- [Speed Round](../../studio/slide-and-game-formats/speed-round.md)
- [Pairing question](../../studio/slide-and-game-formats/pairing-question.md)
- [Trivia Board round](../../studio/slide-and-game-formats/trivia-board-round.md)
- [Trivia Ladder round](../../studio/slide-and-game-formats/trivia-ladder-round.md)
- [Trivia Feud](../../studio/slide-and-game-formats/trivia-feud.md)
- [Bingo round](../../studio/slide-and-game-formats/bingo-round.md)
- [Minigames](../../studio/slide-and-game-formats/minigame.md)
