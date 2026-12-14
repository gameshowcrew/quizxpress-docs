# The Players / Teams view

The ‘Players / Teams’ tab provides an overview of all the players/teams currently active on the system. You see their name, the (optional) group they're in, the assigned keypad, the score, the last response, the total time spent answering and whether a player is enabled. Players are ranked by score; with equal scores, the total time spent on all questions decides. Click a column header to sort on that column.

![](../../assets/images/image443.webp){ width="592" loading=lazy }

Two columns only appear when they are used:

- **Avatar** – the profile picture a player chose on a mobile or web buzzer. Point at a picture to see it larger, with a ‘Reject Avatar’ button below it.
- **Ticket** – the ticket of each player, when you [sell tickets](../using-mobile-keypads/making-money-by-selling-tickets.md) for the session.

## Finding a player

With many players, use the search fields above the list: ‘Search players…’ filters on the name, ‘Search groups…’ on the group. Type part of the text; upper and lower case don't matter. For more control, type a regular expression between slashes: for example, `/^[^0-9]*$/` finds names without a number. While a filter is active, the bar shows how many players are shown, for example ‘3 of 20’. Press Esc or click the clear button to show all players again.

## Toolbar

- **Refresh** – reload the list.
- **Disable** / **Enable** – disable or enable the selected player(s). A disabled player can't answer, but stays in the score overviews.
- **Disable Others** – disable all other players, so only the selected player(s) can answer.
- **Edit Team** – edit the selected player in the ‘Edit player/team data’ window (see below). Double-clicking a player does the same. With several players selected, it opens ‘Edit multiple player/team data’ (see below).
- **Add Team** – add a new player/team during the quiz, in the same window. This comes in handy when a new player joins while the quiz show is already in progress. If the keypad is out of range for the receiver's current configuration (for example, keypad 105 when your keypad configuration is ‘1-100’), Director offers to extend the range; the receiver then restarts.
- **Delete Team** – delete the selected player/team. Unlike disabling, this removes the player for good: it is no longer shown in score overviews.
- **Undo last question** – undo the score changes of the last question, for example when the quiz contains an error.
- **Edit Scores** – edit the scores of all players in a table:

    ![](../../assets/images/image446.webp){ width="229" loading=lazy }

- **Reset Scores** – reset all scores and the total time spent to 0.
- **Import Scores** – import the players, their scores and optionally their keypads from a previous session. Only available on the welcome screen. After the import, the keypad registration screen is skipped.
- **Show Bingo card** – during a Bingo round, show the Bingo card of the selected player. The played cells are marked green; you can't see which cells the player marked.

    ![](../../assets/images/image445.webp){ width="201" loading=lazy }

## Editing a player

The ‘Edit player/team data’ window has the player's ‘Name’, ‘Group’, ‘Keypad’ and ‘Score’, the ‘Galaxy device’ and ‘Scoreboard’ numbers (only available when Galaxy devices or wireless scoreboards are enabled), and ‘Notes’ (the notes entered for the team in Quiz Setup). The keypad of a mobile player can't be changed.

![](../../assets/images/image444.webp){ width="355" loading=lazy }

## Editing several players at once

Select several players with Shift+click and/or Ctrl+click, then click ‘Edit Team’ to open ‘Edit multiple player/team data’:

![](../../assets/images/image447.webp){ width="478" loading=lazy }

Enter a group name (or select an existing group from the list) to put the selected players in a group, or fill in ‘Score Addition’ to add or subtract points for all of them.

## Context menu

Right-click a player for these commands:

- **Enable**, **Disable**, **Disable others**, **Enable all** (enables every player).
- **Edit**, **Delete**.
- **Add points** / **Subtract points** – each with a submenu of preset values (1, 2, 5, 10, 25, 50, 100), useful for activities outside the quiz. After you used a value, it is also offered directly at the top of the menu (for example ‘Add 5 points’), as a shortcut.
- **Add points & animate** / **Subtract points & animate** – the same, with a big green check mark or a big red cross in the center of the quiz screen.
- **Vote** – while a multiple choice question is counting down: enter an answer for the player, for example for testing.
- **Buzz-in!**, **Buzz & Correct**, **Buzz & Incorrect** – while an open (fastest finger) question is counting down: let the player buzz in, and optionally judge the answer right away.
- **Gentle AI Roast** / **Mean AI Roast** – if you're up for some fun, let AI ‘roast’ a player publicly after they've given a wrong answer, gently or as mean as an AI can be. The roast takes the question, the player's name and the wrong answer into account and is read aloud with an AI-generated voice.
- **Reject Avatar** – remove the player's profile picture. The player can choose a new one.
- **Block Avatar** – remove the profile picture and ignore new ones from this player.

!!! note
    The AI roast requires 5 AI credits (available from our shop) and a working internet connection.
