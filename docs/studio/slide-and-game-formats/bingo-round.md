# Bingo round

This slide type starts a regular Number Bingo, Emoji Bingo, Music Bingo, or Trivia Bingo game. Players play on the Smart Buzzer app for mobile devices, or on printed cards (see [Paper Bingo cards](#paper-bingo-cards)).

![](../../assets/images/image99.webp){ width="518" loading=lazy }

By selecting the Bingo balls element on the slide, the Bingo contextual tab appears in the ribbon, and you can configure the various aspects of your new bingo game as described in section [Bingo properties](../user-interface-overview/advanced-properties-grid.md#bingo-properties).

QuizXpress supports the following Bingo games:

| ![](../../assets/images/image100.webp){ width="257" loading=lazy } | ![](../../assets/images/image101.webp){ width="259" loading=lazy } |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ![](../../assets/images/image102.webp){ width="257" loading=lazy }                                                                                       | ![](../../assets/images/image103.webp){ width="259" loading=lazy }                                                                                       |

## Creating a Bingo game

You can create a new bingo round either by using the Quiz Wizard, or by manually inserting a bingo slide from the Quiz Slides picker on the INSERT tab of the ribbon.

![](../../assets/images/image104.webp){ width="604" loading=lazy }

For a traditional Number Bingo or Emoji Bingo game, you only need to create that single slide. Just click on the Bingo balls and then select ‘Regular Bingo’ or ‘Emoji Bingo’.

![](../../assets/images/image105.webp){ width="190" loading=lazy }

For a Trivia Bingo round, however, you will also have to create the questions for which the answer (which can be a text or a picture) will appear on the bingo card cells. The questions need to be inserted after the Bingo slide, and you have to terminate the round with an *end-of-round* slide. As each card has 24 cells to fill, you need at least 24 questions. Creating more questions will result in more randomness in the cards. For example, if you only have 24 questions, each card will have ‘Coverall’ at the last question, and everyone will have Bingo. If you create more questions, as with regular Bingo, not all answers will be on the cards.

The types of questions supported in a Trivia Bingo round are number, text, letter, and open questions with a single picture (this will result in a picture bingo cell).

To create text cells on your bingo card, use the ‘open question’ slide template:

![](../../assets/images/image106.webp){ loading=lazy }

And set the Input mode to Number, Letter or Text:

![](../../assets/images/image107.webp){ loading=lazy }

This will result in a bingo cell with the correct answer as set for the question. Using ‘Number’ or ‘Text’ does not make much difference, but when using the type ‘Letter’, only the first letter will appear on the bingo card.

To create a *picture* bingo card cell, choose the following layout:

![](../../assets/images/image108.webp){ loading=lazy }

Select the picture element and check the ‘Hidden’ flag in the ‘Adjust’ section of the ribbon.

![](../../assets/images/image109.webp){ width="298" loading=lazy }

This will make the picture hidden when presenting the quiz to the audience, and it will appear on the Bingo card as a picture cell (you can choose to also show the picture on the big screen during a quiz, but this will make the answer very easy to find on the Bingo card!).

![](../../assets/images/image110.webp){ loading=lazy }

The Quiz Wizard also helps in quickly creating a Trivia- or Music Bingo round. Just start the Quiz Wizard (HOME tab, Quiz Wizard button) and press ‘create a new round’ followed by ‘a Bingo round’. You can now choose from the four types of Bingo and indicate your preferences.

When you are done creating your questions, you can preview a (random) card by right-clicking the bingo slide and selecting Preview (or pressing F5).

Below you find an example of a Trivia Bingo card preview:

![](../../assets/images/image111.webp){ loading=lazy }

When running your quiz, as soon as your Bingo slide is presented, the system creates a set of random cards and distributes them among your players automatically.

For Trivia Bingo there is an option (on the BINGO tab of the ribbon) to randomize the slides in the Bingo round so they appear in a different order every time you play the quiz:

![](../../assets/images/image112.webp){ width="158" loading=lazy }

It is possible to customize the picture that is shown in the center of the Bingo cards on the mobile app and use your own image. For this, select the Bingo element on the Bingo slide, open the advanced properties pane (VIEW tab, put a check before ‘Properties’), click the ‘Center image’ property and click the three dots property to select an image file:

![](../../assets/images/image113.webp){ loading=lazy }

Use your own center image to promote your brand with players!

### Supported Bingo patterns

![](../../assets/images/image114.webp){ width="146" loading=lazy }

You can define up to five subsequent patterns that will lead to Bingo. You can select three patterns by clicking the ‘Pattern’ buttons in the First pattern, Second pattern, and Third pattern section on the BINGO tab in the ribbon. If you want to define a fourth and fifth pattern, this can be done in the Properties pane.

A selection can be made from 13 predefined patterns. There is also the possibility to define custom patterns.

When opening the patterns, an animation is shown for patterns if applicable (for example, the horizontal line pattern is valid for each horizontal line).

When playing a Bingo game, in both the quiz player as well as the mobile phone an animation will be displayed showing the current pattern giving Bingo.

With version 7.1 comes the possibility to create your own bingo patterns. To do so, pick the custom pattern from the ribbon (last entry in the pattern picker), after which you will see the pattern editor:

| ![](../../assets/images/image115.webp){ width="203" loading=lazy } | ![](../../assets/images/image116.webp){ width="205" loading=lazy } |
|---------------------------------------------------------------------------------|---------------------------------------------------------------------------------|
| Pattern variation 1                                                             | Pattern variation 2                                                             |

By clicking on the cells, you create the pattern. A pattern can have multiple variations that all make for a valid bingo (analogous to a horizontal line Bingo for example, where each horizontal line results in a Bingo). In the quiz player as well as on the mobile app the variations will be shown to the players in an animation.

### Blanks per row

To enable blanks, open the properties view in Studio (VIEW->Properties on the ribbon), select the Bingo slide, and look up the property named Blanks per row:

![](../../assets/images/image117.webp){ width="605" loading=lazy }

This value indicates the number of blank cells per row on your card. It can be a value between 0 and 4. When specifying a value of 2, the Bingo card on the mobile device will look like:

![](../../assets/images/image118.webp){ width="128" loading=lazy }

The empty cells act as wildcards when evaluating a Bingo claim. So, in the example card on the left, by just marking 30, 50, and 67, the player could claim a Bingo for a horizontal line. When playing with blanks, one should consider what patterns to play for. For example, playing for a vertical line might not be such a good idea, as there could be columns with only one cell to mark. Also, more complex patterns, like a diamond shape, might never be achievable with certain cards.

### Advanced Options

*Auto advance after claim* – when this option is enabled, the game will move on automatically after a Bingo claim. When not enabled, the game waits for the host to advance.

*Virtual caller* – when enabled, the played numbers will be spoken by the computer (by the default Windows voice synthesizer).

**Using a custom Bingo caller voice**

When enabling the Virtual Caller option, by default the Windows voice synthesizer is used to speak the numbers. You can, however, create your own voice files, for example with the help of a local celebrity. To do so, create a subfolder in the QuizXpress application data folder (in Windows Explorer, enter *%appdata%\quizxpress* in the navigation bar) named ‘bingo’. In this folder, create the mp3 files for each number to speak (e.g., 1.mp3, 2.mp3, 3.mp3, etc.) and optionally a file named ‘welcome.mp3’ that will be played when the Bingo game starts. The system will play these files when a new ball is drawn.

### False Bingo mode

![](../../assets/images/image119.webp){ width="604" loading=lazy }

You can indicate what needs to happen when a false Bingo claim is made. The options are:

- Continue playing – the player that made a false claim can claim another bingo for the same pattern.

- Exclude for patterns – the player that made a false claim can no longer claim bingo for the same pattern. The player must wait until someone else has a valid bingo and the system switches to the next pattern.

- Exclude for round – the player that made a false claim can no longer claim bingo for the remainder of the round (which can be a full game if there is only one Bingo round).

In the properties pane two additional settings for false Bingo claims are available:

Onscreen False Bingo limit – the maximum number of false Bingo claims per pattern that is shown live on screen before the game switches to silent handling. Set it to 0 for no limit.

False Bingo handling – determines how false Bingo claims are handled, On-Screen or Silent. In silent mode, only Bingo claims that will result in a valid Bingo are shown in the quiz player.

### Claim handling

There are two options for handling a Bingo claim:

![](../../assets/images/image120.webp){ width="605" loading=lazy }

Fastest: only the first player to claim a Bingo will be handled; other people pressing Bingo too will be blocked. When it is a valid Bingo, the next pattern will be played. All players are now playing for the new pattern.

Multiple: all the claims made in the few seconds after the first player claimed Bingo are handled. If there was one valid Bingo claim, the pattern switches to the next pattern after all claims are handled.

### Constraints when saving a quiz

There are some constraints when creating a Bingo round. For example, it is important that there are no duplicate cells on the card. The system has a built-in rules checker that checks the quiz before saving:

![](../../assets/images/image121.webp){ width="475" loading=lazy }

It does this automatically for text questions. For picture cells you will have to do this yourself; make sure not to include two questions with the same picture.

## Playing a Bingo game

The quiz player takes care of registering the Bingo cards for all players and listens for Bingo claims coming from the players. Below you can find examples of the different Bingo games.

### Types of Bingo games

![](../../assets/images/image122.webp){ width="424" loading=lazy }**Number Bingo**

The screen will show the last 9 balls that have been played along with their color (indicating the section on the Bingo card) as well as the latest ball that has been drawn. It shows how many balls are left to be drawn as well as the current pattern leading to a Bingo.

![](../../assets/images/image123.webp){ width="423" loading=lazy }**Emoji Bingo**

Emoji Bingo is basically the same as Number Bingo, only instead of 75 numbers, the 75 most commonly used emojis are used.

![](../../assets/images/image124.webp){ width="422" loading=lazy }**Trivia Bingo**

When playing Trivia Bingo, the questions are shown on the big screen along with the current pattern and the countdown clock. The answer, being a text or a picture, has to be found on the card (if there are more questions than numbers on the card, it can be that the answer is \*not\* on a card).

**Music Bingo**

Music (or even video) Bingo is basically the same as Trivia Bingo. Questions with music fragments are shown on screen, and the answers (text or pictures) are on the Bingo card.

The quiz wizard contains specific support for Music Bingo. It allows you to select a folder with mp3 files, from which the Bingo round is automatically constructed.

![](../../assets/images/image125.webp){ width="585" loading=lazy }

### Zooming in on the card

On a small phone, the text and pictures on a Bingo card can be hard to read. Players double-tap the center cell of the card to switch to zoomed mode, in which they can pan and zoom over the card. Tapping the center cell again switches back to the normal view.

![Zoomed Bingo card in the Smart Buzzer app](../../assets/images/bingo-mobile-zoom.webp){ width="300" loading=lazy }

!!! note
    Players can't mark cells while zoomed in: the app can't tell a tap to pan from a tap to mark a cell. They switch back to the normal view to mark cells.

### Played balls on the card

In Number Bingo, the app shows the balls played most recently above the card, so players can check what has been called without looking at the big screen.

![Played balls above the Bingo card in the Smart Buzzer app](../../assets/images/bingo-mobile-played-balls.webp){ width="300" loading=lazy }

### Claiming Bingo

When a player has marked enough cells to complete a pattern, he or she makes a claim by hitting the Bingo button on the mobile app. This results in the player’s name showing on screen and a 3-second countdown while the system validates the claim. There is no need for manual checking.

![](../../assets/images/image126.webp){ loading=lazy }

After validation a thumbs-up or thumbs-down is shown on the big screen as well as on the mobile.

![](../../assets/images/image127.webp){ loading=lazy } ![](../../assets/images/image128.webp){ width="103" loading=lazy }

On a valid Bingo, the player wins points (if configured) and the system switches to the next pattern.

When there is no next pattern to be played, the round ends and the quiz continues at the end-of-round slide (when there is only one round and no end of round slide, the quiz shows the final score screen).

Handling multiple claims looks like:

![](../../assets/images/image129.webp){ loading=lazy }

When a player disconnects from your quiz or loses connection to the session, the Bingo card and marked cells are not lost. When joining the game again, the card will be presented like it was when disconnecting. Also, should the quiz player crash, you can restart the quiz, recover from the stored snapshot and continue the Bingo round.

### Live card view

In QuizXpress Director, on the ‘Teams’ tab, there is an option to view the current Bingo card of the selected player. The card also shows which cells have been played already, marked in green.

To show the card of a player, select the player and press the ‘Show bingo card’ button. So, in case of a dispute, you can always double-check.

![](../../assets/images/image130.webp){ loading=lazy }

### Change Bingo patterns during a Bingo session

In QuizXpress Director, it is now possible to change the patterns of a Bingo round along with some of the other Bingo settings during a quiz (before the round is started). To do so, double-click the Bingo slide on the Questions tab to open the settings for a Bingo round.

![](../../assets/images/image131.webp){ width="605" loading=lazy }

## Paper Bingo cards

Not every audience has a phone in hand. You can print Bingo cards straight from your quiz and run a Bingo round entirely on paper, without phones or keypads for that round. Paper cards work for Number Bingo, Emoji Bingo and Trivia Bingo (including Music Bingo).

!!! warning "The cards are stored in your quiz"
    When you make paper cards, QuizXpress stores every card, with all its squares and its number, in the quiz file, on the Bingo slide. The PDF is only a printout of those cards. When a player calls Bingo, the Director looks the card number up in the quiz that is running. Printed cards therefore only work with the quiz they were made in: **keep the quiz file, the PDF and the printed cards together.** See [Keep the cards and the quiz together](#keep-the-cards-and-the-quiz-together).

### Making paper cards

1. In Quiz Studio, right-click the Bingo balls on the Bingo slide of the round and choose ‘Make paper cards’.
2. Enter the ‘Round name’. It is printed on every card, so a stack can always be told apart from the cards of another round. QuizXpress warns you when another Bingo round in the quiz already has the same name.
3. Set the ‘Number of cards’ and the ‘Cards per page’: 1, 2 or 4. With 2 or 4 cards per page, cut guides are printed on the sheet.
4. Under ‘Options’, choose the ‘Grid color’ and ‘Cell color’ to match your show, the number of ‘Blank cells per row’, and the ‘Font size’ of the answers on Trivia Bingo cards. The preview in the dialog shows a sample card while you change them.
5. Check the ‘Target PDF file’. QuizXpress suggests a name made of the quiz name, the round name and the card series, for example *Pub Quiz - Bingo round 1 - 03.pdf*. Store it in the same folder as the quiz.
6. Click ‘OK’. QuizXpress creates the cards, writes the PDF and opens it, ready to print.
7. **Save the quiz.** The cards are now part of the quiz, but until you save it they exist only in the PDF.

Every card gets its own random layout. Blank cells work as they do on the phone: they count as already marked.

Once a round has paper cards, its Bingo slide shows a fan of cards behind the Bingo balls, so you can tell a paper round from a phone round at a glance. The properties pane of the Bingo slide then shows ‘Paper cards’ (how many), ‘Card series’, ‘Printed card range’ (for example 03-0001 ... 03-0050) and ‘Printed cards status’.

!!! note
    Without a Bingo license you can make up to 4 paper cards, to try it out.

### Card numbers

Each card is printed with the round name and its own number, for example 03-0042. The first part is the card series of the round, the second part the number of the card. Every Bingo round in the quiz gets its own series when its cards are made, so stacks of cards from different rounds can never get mixed up. A series is never handed out twice in the same quiz, not even after you replace or reset the cards of a round.

### Keep the cards and the quiz together

A printed card is just a number and a grid. Whether it has a Bingo is decided by the copy of that card stored in the quiz. So the quiz file, the PDF and the stack of printed cards belong together, like a lock and its keys:

- **Save the quiz right after making the cards.** If you close Studio without saving, the cards in the PDF are not stored in any quiz and can never be checked.
- **Play the show from the quiz file you made the cards in**, or from a copy of it saved after the cards were made. ‘Save As’, copying the file to another PC and [packing the quiz](../other-functionality/packing-and-unpacking-a-quiz.md) all take the cards along. An older copy, from before the cards were made, doesn't know them: the Director reports ‘Unknown card’.
- **Make the cards in one copy of the quiz only.** If you make cards for the same round in two copies of a quiz (say, on your laptop and on the show PC), both get the same series. The numbers look alike, but the cards are different, and a card from one copy is checked against the wrong card in the other. Make the cards once, save, and take that quiz file to the show.
- **Keep the PDF with the quiz.** QuizXpress can't print the same cards a second time: ‘Make paper cards’ always deals new cards. The PDF is the only way to reprint a card that got lost or damaged.
- **Don't edit a Trivia Bingo round after printing its cards.** Changing, adding or removing a question changes which answers can be on a card, so the printed cards no longer match the round. ‘Printed cards status’ then says ‘Round edited since cards were printed’, the rules checker warns you when you save, and the Director shows a warning during the show. Make new cards when that happens. Layout choices such as colours and blank cells don't count: they don't change what a player marks.
- **Throw away replaced cards.** After you replace or reset the cards of a round, the old printed stack is worthless. The Director rejects those cards as ‘Unknown card’, so nobody can win with them, but they will cause confusion at the tables.

### Printing extra cards

Running low on cards during the evening? Right-click the Bingo balls again and choose ‘Make paper cards’. As the round already has cards, QuizXpress asks what to do:

- ‘Yes’ adds more cards to the same series. The numbering carries on from the last card (03-0051, 03-0052, ...), so every card already handed out stays valid. The new PDF holds only the new cards: give it a name of its own, or it overwrites the PDF of the first batch.
- ‘No’ replaces all cards with a new set in a new series. Every card printed before is no longer valid.
- ‘Cancel’ changes nothing.

Save the quiz again afterwards.

‘Reset paper cards’, on the same right-click menu, removes all cards from the round. The round is then played on phones and keypads again.

### Playing a paper round

When Quiz Show reaches a Bingo slide that has paper cards, the round is played on paper: no cards are sent to phones or keypads, and QuizXpress Director opens with the Bingo panel. Balls are drawn and shown on the big screen as usual, and the Director lists the balls played. Should the quiz player crash, restart the quiz and recover from the snapshot: the balls already played are restored.

### Checking a claim

When a player calls Bingo, type the number printed on their card in ‘Paper card #’ and click ‘Validate card’. You can type it as 03-0042, 03 0042, 030042 or 3-42; just the card number (42) means a card of the round that is running.

The Director shows that exact card, in the colours it was printed with and with every ball called so far marked off, plus a clear ‘BINGO’ or ‘No Bingo’. While a card with a Bingo is shown, the draw pauses. Click ‘BINGO!’ to award it: the card number appears on the big screen, as a player's name does with a phone claim, and the round moves on to the next pattern.

If the card belongs to another Bingo round, the Director tells you which round instead of checking it against the wrong cards. A card number that belongs to no round in the quiz (‘Unknown card’) is usually a card from an older set that was replaced, or a card made in another copy of the quiz.

‘Close to Bingo’ shows how many cards have a Bingo, or are one or two squares away from one. Click it to see those cards and click a card to check it: handy to know which tables to watch, or to find a winner who hasn't noticed yet.

With more than one pattern, ‘Next pattern’ moves the round on by hand, and ‘Pause auto advance’ stops the automatic draw until you resume it.
