# Making money by selling tickets

With electronic tickets, only players with a valid ticket code can join your quiz. This works with the web keypad on buzzerpad and with the Smart Buzzer app, for example to earn money with (online) quizzes.

Selling the tickets is up to you. Several web shop plugins let you sell tickets in your own web shop, or you can use an online ticket platform such as <https://www.tickettailor.com/>. QuizXpress only needs a plain text file with the ticket codes.

## The tickets file

1. Create a text file named *tickets.txt* in the same folder as your quiz. (If Windows hides file extensions and the file ends up as *tickets.txt.txt*, that works too.)
2. Put one ticket on each line. Upper and lower case don't matter.
3. Start Quiz Show: it sends the tickets to the server when the quiz starts.

A line can have up to three parts, separated by a comma, a semicolon or a space:

| Line | Meaning |
|---|---|
| `AG1234F` | A ticket for one player. |
| `AG1234F, 5` | A ticket that 5 players can use at the same time. |
| `AG1234F, 5, Marketing` | A ticket for 5 players, who are put in the group ‘Marketing’. |

Lines that start with `//` are comments and empty lines are skipped. Because a space also separates the parts, group names in the tickets file must not contain spaces: a line with more than three parts is skipped.

Example:

```
// tickets sold on 12 December
AG1234F
BK5521Q, 2
TEAM01, 6, Marketing
TEAM02, 6, Sales
```

A ticket can be used by only one player at a time (or by the number of players on its line), so players cannot share tickets. A player who leaves and joins again on the same phone keeps their ticket.

## Groups from tickets

A ticket with a group puts the player in that group automatically, so they don't have to choose one. This is used when you have not defined groups in Quiz Setup. If you did define groups (see [Playing in groups](../../setup/setting-up-mobile-keypad-support.md#playing-in-groups)), players choose their group themselves, in the same window where they enter their ticket.

## What players see

When a player taps ‘GO’, the phone asks for the ticket: ‘Ticket required’, *This quiz requires an access ticket. Please enter your ticket:*. With groups, the window is called ‘Ticket and team’ and also has the list of groups.

- A ticket that is not in the file gives *This ticket is not valid. Please make sure you have entered the correct ticket.* After too many wrong attempts, the player has to wait before trying again.
- A ticket that is already used by as many players as allowed gives *This ticket is already in use by* followed by the player's name and keypad number.

You can also put the ticket in the link to the web keypad (`ticket=AG1234F`), or show a ticket field on the login screen (`tickets=1`). See [Branding the buzzerpad website](branding-the-buzzerpad-website.md#customizing-with-url-parameters).

The ticket each player used is shown in the ‘Ticket’ column of the [Teams view](../quizxpress-director/the-teams-view.md) in QuizXpress Director, and is also in the Analyzer results.

## Updating the tickets during the quiz

You can add tickets while the quiz is running, for example when you sell tickets at the last moment:

1. Save the new version of *tickets.txt*.
2. In QuizXpress Director, open the Mobile tab and click ‘Update Tickets’.

Quiz Show reports ‘Uploaded *n* tickets to the server.’
