# A quiz file won't open

Very rarely a quiz file gets damaged, for example when the computer loses power or a USB stick is pulled out while the quiz is being saved or copied. Quiz Studio and Quiz Show then can't open the quiz. QuizXpress helps you get your work back in two ways.

## Opening the backup

Every time you save a quiz, Quiz Studio first keeps the previous version next to it, with the extension `.bak`: saving `My quiz.qx` also leaves `My quiz.qx.bak` in the same folder. It holds the quiz as it was at the save before the last one.

When a quiz can't be opened because the file is damaged or empty, and that backup is there, QuizXpress tells you so, shows when the backup was saved, and asks whether to open the backup:

- **Quiz Studio** opens the backup as a copy, with ‘(backup)’ added to its name: `My quiz (backup).qx`, in the same folder. The damaged file and the backup itself stay as they are, so you can always try again. Check the copy, then save it under the name you want.
- **Quiz Show** plays the backup as it is, so the show can go on.

Click ‘No’ to leave everything as it is.

!!! note
    The backup is the version before your last save, so the changes of that last save are not in it. If you need the backup, open it soon: your next save of the same quiz replaces it.

!!! tip
    When you copy a quiz to another computer or a USB stick, copy the `.bak` file with it. And keep your own copies of important quizzes, for example in a cloud folder, as described in [Tips and tricks](../tips-and-tricks.md).

## Quiz settings back to their defaults

Sometimes only the quiz settings in the file are damaged: the defaults that new slides start with. The slides themselves are fine. Quiz Studio then opens the quiz anyway, with default settings, and shows a bar below the ribbon: ‘The quiz settings could not be read and are back to their defaults.’

All slides are as you saved them. Check the quiz settings that you changed yourself, then save the quiz: this repairs the file.

## If there is no backup

If no backup is found, QuizXpress shows an error message and the quiz can't be opened. Look for another copy of the quiz (on a USB stick, in a cloud folder or in an e-mail you sent), or contact us: send the damaged file and we'll see what can be recovered.
