# QuizXpress Director

QuizXpress Director is a tool that gives you advanced control over the running quiz show. It has a separate user interface that can run on your primary screen while the quiz show runs on the attached beamer, TV set, or LED screen. Set your Windows desktop to ‘extended mode’ for this (press Windows key + P and choose ‘Extend’).

![](../../assets/images/image441.webp){ loading=lazy }

The QuizXpress Director user interface consists of a command area (left panel), where all the currently available command buttons are listed, and a set of tabs, each with a distinct function.

## Opening Director

There are two ways to open the Director window:

1. Tick ‘Open QuizXpress Director on startup’ on the Advanced tab of Quiz Setup to open Director every time the quiz show starts. See [Open QuizXpress Director on startup](../../setup/other-settings-the-advanced-tab-page.md#open-quizxpress-director-on-startup).
2. At any time during the quiz show, press the ‘D’ key.

For multi-screen configurations, Director opens on the screen opposite to where the quiz show is running. So, if your quiz show runs on the beamer and you have extended your desktop in Windows, Director opens on your laptop screen. You can also explicitly set the target screen for the quiz show in Quiz Setup (‘Screens’ section).

You can always close Director if you no longer need it, and return to it with the ‘D’ key at any time.

!!! note
    If you started a minigame from within Director, end that game before you close Director, or you lose control over it.

## The command area

The left panel lists the commands that are available at this moment, such as ‘Next (Space)’, ‘Chart (C)’ or ‘Scores (S)’. The list changes as the quiz moves on.

When a slide script writes to the script console or fails, a ‘Script’ button with the number of errors appears among the command buttons. Click it to open the script console. See [Testing and debugging](../../advanced/scripting/debugging.md#during-a-show).

Right-click the command buttons for these options:

| Option | What it does |
|---|---|
| ‘Theme’ | ‘Light’, ‘Dark’ or ‘Automatic (follow Windows)’ colors for Director. See [Director theme and options](quizxpress-director-dark-mode.md). |
| ‘Slide animations’ | Plays the [entrance animations](../../studio/other-functionality/entrance-animations.md) of the question and answers set in Quiz Studio. On by default; untick it to show the slides without them. |
| ‘Script errors’ | How visible the script console is, and ‘Open script console’. See [Testing and debugging](../../advanced/scripting/debugging.md#during-a-show). |

## The tabs

| Tab | What it shows | When it is shown |
|---|---|---|
| [‘Questions’](the-questions-view.md) | Overview of the loaded quiz and controls to navigate between slides | Always |
| [‘Players / Teams’](the-teams-view.md) | Overview of all players/teams and their scores | Always |
| [‘Manual Scoring’](the-manual-scoring-view.md) | Buttons to quickly add or subtract points for one or more players | Always |
| [‘Responses’](the-responses-view.md) | Real-time overview of the responses | Not with a paper-based skin |
| [‘Analyzer’](the-analyzer-view.md) | The answers and points of every question played so far | Not with a paper-based skin |
| [‘Round scores’](the-round-scores-view.md) | Scores and winners per round | Only when the quiz has an end-of-round slide |
| [‘Extensions’](the-extensions-view-mini-games-and-plugins.md) | Installed mini games and plugins, with controls to start, stop and configure them | Not in the Home edition and not in headless mode |
| [‘Media Player’](the-media-player-tab.md) | Media files (sound, video, pictures) to play or show, plus a [sound board](the-media-player-tab.md#the-sound-board) to play files with one click | Always |
| [‘Mobile’](the-mobile-tab.md) | Connected mobile devices and commands to control mobile connections | Only with mobile keypads enabled in Quiz Setup |
| ‘Chat’ | Chat messages from players, and your replies. See [Instant chat](the-mobile-tab.md#instant-chat) | When you open the chat on the Mobile tab or a player sends a chat message |
| [‘Hardware’](the-hardware-tab.md) | Connection status of the receivers of buzzers/keypads, scoreboards and Galaxy devices | Only with a buzzer system, wireless scoreboards or Galaxy devices set up in Quiz Setup; not in headless mode |
| [‘Galaxy’](the-galaxy-tab.md) | Manual control of the Galaxy LED devices | Only with Galaxy devices enabled in Quiz Setup; not in headless mode |

### Tabs of a slide

Some slides add a tab of their own while they are played:

| Tab | Slide | More information |
|---|---|---|
| ‘Number Bingo’, ‘Trivia Bingo’ or ‘Emoji Bingo’ | Bingo round. The tab opens by itself when the round starts; when Director is on the same screen as the show, it opens on that tab once you open Director. It lists the balls played, checks paper cards and awards a Bingo. | [Bingo round](../../studio/slide-and-game-formats/bingo-round.md#playing-a-bingo-game) |
| ‘Trivia Feud’ | Trivia Feud. Reveal answers, show a cross, give the points to the playing team, set a points multiplier or pick two random teams. | [Trivia Feud](../../studio/slide-and-game-formats/trivia-feud.md#manual-mode) |
| ‘Reveal Word Game’ | Word game set to manual control. Reveal letters, a vowel, a consonant, a word or everything, and pick the player. | [Word Game](../../studio/adding-multimedia-content/word-game.md) |

## Vote statistics

When a question with voting ends, a bar at the bottom of the window shows how many players answered correctly (green), did not vote, and answered incorrectly (red). Close it with the cross on the right; it also disappears when you go to the next slide. The bar is not shown for Bingo rounds, Nearest Wins questions and with paper-based skins.

![The vote statistics bar at the bottom of Director](../../assets/images/director-vote-statistics.webp){ loading=lazy }

## Messages in Director

Director shows some messages in a bar at the top of its window, never on the projected screen:

- ‘Quiz Show is running low on memory’: restart Quiz Show at a suitable moment, for example between two rounds. It can continue where you left off, with the scores.
- ‘The new theme is used the next time the Director opens.’: shown after you change the theme.

Close a bar with its cross.

## Mobile Director app

There is also a mobile app, Mobile Director (‘QuizXpress Director’ in the app stores), with mostly the same functionality. It lets you control the quiz from your phone or tablet, so you can move around and interact with your audience more freely. Connect it with ‘Pair with Host Remote’ on the [Mobile tab](the-mobile-tab.md). See [Remote control app – Mobile Director](../using-mobile-keypads/using-the-mobile-apps.md#remote-control-app-mobile-director).
