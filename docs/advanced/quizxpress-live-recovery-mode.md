# QuizXpress Live recovery mode

To prevent loss of data or having to restart the quiz in case of a system failure, QuizXpress Live has a built-in recovery mechanism. After every completed question, the system saves its entire internal state to disk in a snapshot file, including scores, buzzer assignment data, the current question, etc.

The snapshot file is removed if the application ends *normally*. If the system ends *abnormally* for some reason, the file remains and is detected the next time QuizXpress Live starts. It will then prompt you with a question:

![Snapshot recovery dialog](../assets/images/snapshot-recovery-dialog.webp){ width="410" loading=lazy }

When you answer ‘Yes’, the system reloads the snapshot and you can continue where you left off. Answering ‘No’ starts the system normally and deletes the snapshot. ‘Cancel’ closes QuizXpress Live and keeps the snapshot, so you can still decide later. If the quiz uses mobile keypads, the question also shows the PIN and the server of the session that will be continued. So, whatever happens, you don’t have to bother your audience by replaying part of your quiz.

!!! note
    Recovery mode is not active when you test your quiz from QuizXpress Studio (‘Test’ or ‘Test Current Question’): a test run writes no snapshot. For a real audience, start the quiz with ‘Run Production’ in QuizXpress Studio, by double-clicking the .qx file, or by starting QuizXpress Live and selecting the file.

## Without the question

Two [command line options](../live/command-line-options.md) change this behavior:

- `-nosnapshot` writes no snapshot and doesn't look for one, so the question is never asked.
- `-suppressdialogs` doesn't ask the question and starts the quiz from the beginning.

A custom skin can also answer the question for you, with the `load-snapshot` setting of its `behaviour` element: `Prompt` asks the question (the default), `Restore` always continues from the snapshot, and `Discard` always starts from the beginning and deletes the snapshot. For example:

```xml
<behaviour load-snapshot="Restore" />
```

See [Skinning](skinning/index.md) for how to make a custom skin.

## Continuing on another computer with a USB stick

The snapshot is stored on the computer that runs the quiz, which doesn’t help if that computer itself breaks down. QuizXpress Live can therefore also keep a copy of the snapshot on a USB stick. If the computer fails, you move the stick to a second computer and continue the quiz there, with the scores as they were.

### Preparing the USB stick

1. Create a folder named ‘QuizXpress’ in the root of a USB stick (for example ‘E:\QuizXpress’).
2. Insert the stick in the computer that runs the quiz and leave it there during the show.

That’s all: there is no setting to turn on. Every time QuizXpress Live saves a snapshot, it also copies it to this folder. You can even insert the stick while the quiz is running; the copy is then made at the next question. To check that it works, look in the folder after the first question: it should contain a file with the name of your quiz, ending in ‘.qxsnapshot’.

!!! note
    Use a regular USB stick. Windows usually treats external hard disks and SSDs as fixed drives, and QuizXpress Live skips those. Insert only one stick with a ‘QuizXpress’ folder.

### Preparing the second computer

Do this before the event:

- Install the same version of QuizXpress and make sure it is [activated](../installation/licensing.md).
- Copy the quiz file to it. It must be an exact copy with **exactly the same file name**, because the snapshot is found by the name of the quiz. If your quiz uses linked sounds or videos, copy those too, or use a [packed quiz](../studio/other-functionality/packing-and-unpacking-a-quiz.md) on both computers.
- Transfer your settings with the Export and Import buttons in [Quiz Setup](../setup/index.md).

The USB stick only receives the snapshot, not the quiz itself. You can of course put a copy of the quiz on the same stick.

### When the computer fails

1. Take the USB stick out of the failed computer and insert it in the second computer. If you use buzzers or keypads with a receiver, move the receiver too.
2. Start the quiz on the second computer by double-clicking the .qx file or with ‘Run Production’ in QuizXpress Studio.
3. QuizXpress Live finds the snapshot on the stick and asks if you want to continue from the previous run. Answer ‘Yes’.

The quiz continues at the question where it stopped. Leave the stick in: the second computer now keeps the snapshot on it up to date.

!!! warning
    Don’t answer ‘No’ by mistake: that deletes the snapshot from the USB stick.

### Players with mobile keypads

Players with a phone or tablet don’t have to do anything. The second computer continues the same session on the server: the PIN stays the same, the phones stay connected, and everyone keeps their score. For this to work:

- The second computer must be connected to the internet, with mobile keypads enabled and the local Wi-Fi server turned off in QuizXpress Setup. The server address and the range of device numbers are taken from the snapshot.
- The license on the second computer must allow the same number of mobile keypads.
- The quiz must have been started less than four hours ago.
- Leave the quiz closed on the failed computer. If you continue the old run there, it takes over the session from the second computer.

!!! note
    With the local Wi-Fi server, the session is lost together with the computer it ran on, so players have to join again. The same happens if one of the conditions above isn’t met: the quiz then gets a new PIN. The scores belong to keypad numbers, and these are handed out again in the order in which players join, so a player can end up with the score of someone else. Before you let the players join, open the [Teams view](../live/quizxpress-director/the-teams-view.md) in QuizXpress Director and take a picture of the names and scores. Afterwards, correct the scores with ‘Edit Scores’ where needed.

Physical keypads and buzzers keep their own number, so their scores are always right.

### After the show

When the quiz ends normally, the snapshot is removed from the USB stick as well. The failed computer may still have its own snapshot: if it asks to continue the old run the next time you start this quiz there, answer ‘No’. Snapshots on the computer expire after four days. A snapshot on a USB stick doesn’t expire, so delete any old ‘.qxsnapshot’ files from the stick before your next event.
