# Command line options

You can start QuizXpress Live (‘Quiz Show.exe’ in the QuizXpress program folder) from a command window, a batch file or a shortcut, with the quiz file and one or more options. Type the options exactly as shown, in lower case, each starting with a hyphen. Put a value with spaces between double quotes.

For example, to start a quiz full screen in a borderless window:

```
"Quiz Show.exe" -windowed -borderless "C:\My quizzes\quiz1.qx"
```

## Starting the show

| Option | What it does |
|---|---|
| `-quickstart` | Skips the welcome screen and the countdown screen. |
| `-startwith=<n>` | Starts the quiz at slide number n, counted from 1. For example, `-startwith=5` starts at the 5th slide. |
| `-settingsfile=<file>` | Loads the settings from this file instead of the current Quiz Setup settings. Use it to switch easily between configurations, for example team setups, saved with the ‘Export’ button in [Quiz Setup](../setup/index.md). |
| `-preferredskin=<name>` | The skin to use when the skin in Quiz Setup is set to ‘Let Quiz Show choose’. Studio passes the preferred skin of the quiz. A skin chosen in Quiz Setup always wins. |
| `-language=<0, 1 or 2>` | For a quiz in two languages: 0 shows both languages, 1 only the primary language, 2 only the secondary language. Overrides ‘Show language’ on the [Screens tab](../setup/customizing-the-look-the-screens-tab-page.md) of Quiz Setup. |
| `-nosnapshot` | Writes no recovery snapshot, and does not offer to continue from an earlier one. See [Recovery mode](../advanced/quizxpress-live-recovery-mode.md). |
| `-production` | Starts the quiz as a production run, as Studio's ‘Run Production’ does. |
| `-keepconnections` | When the quiz restarts, the players' phones are not told that the quiz restarts, so they stay connected. |

## Window and screen

| Option | What it does |
|---|---|
| `-windowed` | Starts in a normal window, so you can still use other applications. |
| `-borderless` | Together with `-windowed`: a window without a border or title bar that fills the screen, so it looks like full screen. You can also switch to this mode with the M key during the show. |
| `-location=<x;y;width;height>` | Starts in a borderless window at this position and size, in pixels. For example, `-location=0;0;1920;1080`. |
| `-screen=<name>` | Starts on this monitor, for example `-screen=DISPLAY2`. |
| `-forcedirectoron=<x;y;width;height>` | Opens QuizXpress Director at the start, borderless, at this position and size. |
| `-nosplash` | Shows no splash screen while QuizXpress Live starts. |
| `-nomirror` | Shows no reflection on the welcome screen. |
| `-showfps` | Shows the number of frames per second, to measure performance. |
| `-preload` | Loads all pictures, sounds and videos of the quiz at the start, instead of when they are needed. Only use it when you notice delays during the quiz: it needs a lot of memory, so it is not suitable for large quizzes. |

## Unattended runs

| Option | What it does |
|---|---|
| `-autorun` | Simulates an audience: virtual players answer every question and the quiz moves on by itself, so you can check the whole quiz without operating it. |
| `-autoexit` | Together with `-autorun`: closes QuizXpress Live after the final score screen. |
| `-autorewind` | Starts the quiz again from the welcome screen after the final score screen. |
| `-replay=<file>` | Plays the quiz again with the answers recorded in this results file (the XML file used by the [Analyzer](../analyzer/index.md)). Implies `-autorun`. |
| `-silent` | Plays no sound at all. |
| `-suppressdialogs` | Shows no dialogs: no launch checker (its messages go to the log file), no question to continue from a snapshot, and no other messages. For runs without anybody at the computer. |
| `-suppresswillexpiredialog` | Does not show the message that your license is about to expire. |
| `-scorefile=<file>` | Writes the results to this CSV file at the end of the quiz: the answers, scores and times of every team. On multiple-response questions, every chosen answer is counted. |
| `-singleuser=<name>` | Starts QuizXpress Live for a single player with this name. QuizXpress Solo uses this option. |
