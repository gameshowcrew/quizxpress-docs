# Starting a quiz

There are three ways to run your quiz for an audience:

1. In QuizXpress Studio, click ‘Run Production’ on the ‘Quiz Show’ tab of the ribbon.
2. Double-click the quiz file (extension ‘.qx’) in Windows Explorer, or right-click it and choose ‘Play quiz’ (in Windows 11 you find it under ‘Show more options’).
3. Start ‘QuizXpress Live!’ from the Windows Start menu and select the quiz file to play.

## Production run or test run

Studio's ‘Test’ and ‘Test Current Question’ buttons start the quiz as a test run, to check your quiz while you make it (see [Testing your quiz](../../studio/testing-your-quiz.md)). A test run differs from a real show:

- It writes no recovery snapshot, so after a crash you cannot continue where you were (see [Recovery mode](../../advanced/quizxpress-live-recovery-mode.md)).
- It uses Studio's test options: skipping the welcome and countdown screens (‘Quickstart’), simulating the audience (‘Simulate Keypads’), the window mode, and starting at the current question.
- The [quizmaster menu](../controlling-the-quiz.md#quizmaster-help-menu) is shown when it is switched on in Quiz Setup. In a real show the [launch checker](the-launch-checker.md) turns it off.

Always use ‘Run Production’, or open the quiz file directly, when you play for a real audience.

## When the quiz file cannot be opened

If the quiz file is empty, is not a quiz at all (for example a zip file renamed to ‘.qx’) or is damaged, QuizXpress Live tells you which of these is the case. When a damaged quiz has a backup next to it (‘quiz.qx.bak’, which Studio makes every time you save), QuizXpress Live offers to play that backup instead. The backup is the quiz as it was saved the time before; it is played as it is, and both files stay unchanged.

## The screens of a show

A show goes through these screens, each described on its own page:

1. [The launch checker](the-launch-checker.md), only when something needs your attention.
2. [The welcome screen](the-welcome-screen.md).
3. [The keypad and buzzer registration screen](the-keypad-and-buzzer-registration-screen.md).
4. [The countdown screen](the-countdown-screen.md).
5. [The quiz screen](the-quiz-screen-voting-everybody-answers.md), with in between [the leaderboard](the-leaderboard.md), [the round winners](round-winners-screen.md) and [the chart](chart-screen.md).
6. [The final score screen](the-final-score-screen.md).
