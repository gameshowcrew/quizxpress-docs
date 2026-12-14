# The launch checker

Every time a quiz starts, QuizXpress Live first checks the quiz, the settings and the computer, to prevent surprises during the show. When everything is fine you see nothing of it. When issues are found, the launch checker window lists them, with the slide they are about (or ‘-’ for the quiz as a whole). The actual messages may differ from the example:

![](../../assets/images/image401.webp){ width="591" loading=lazy }

## What is checked

The checks include, among others:

- **Files**: linked sounds and videos, the music, logo, welcome video, slideshow pictures and folders set in Quiz Setup, and the scores folder.
- **The quiz**: a Trivia Board, Trivia Ladder or Bingo round together with ‘Randomize Questions’ in Quiz Setup, the slide after a wager, a ‘Text’ or ‘Letter’ question without a correct answer, a question whose input type the buzzer system cannot answer, missing fonts and styles, and a quiz in two languages that is not in 4:3.
- **The license**: the buzzer system, mobile keypads and Bingo selected in Quiz Setup must be covered by your license.
- **The computer**: sound playback, the volume of QuizXpress Live in the Windows Volume Mixer (muted or very low), free disk space, an internet connection when mobile keypads are used over the internet, and a local network for the local Wi-Fi server, and text-to-speech voices that are not installed.
- **Settings**: the [quizmaster menu](../controlling-the-quiz.md#quizmaster-help-menu). When it is switched on in Quiz Setup, the launch checker warns you and turns it off for this show, because the audience would see it. You can still open it with F1. In a test run from Studio the menu stays on.

## Ignore, Quit or Edit Skin

Each issue has an icon that tells how serious it is:

- **Warning** or **Error**: you can continue with ‘Ignore’, or stop with ‘Quit’ to fix the issue first. Continuing while there are warnings or errors may cause problems or unexpected behavior during the show.
- **Fatal**: the quiz cannot be played, so ‘Ignore’ is disabled and you can only ‘Quit’. This happens, for example, when the buzzer system or mobile keypads are not covered by your license, when ‘Randomize Questions’ is on for a quiz with a Trivia Board, Trivia Ladder or Bingo round, or when a custom skin refers to a folder that does not exist.

When you use a custom skin, the ‘Edit Skin’ button opens the skin file in Notepad, so you can fix it right away. See [Skinning](../../advanced/skinning/index.md).

!!! note
    With the command line option `-suppressdialogs` the launch checker window is not shown: the issues are written to the log file and the quiz starts. See [Command line options](../command-line-options.md).
