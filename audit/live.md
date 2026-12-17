# Docs audit: Quiz Show (Live)

Audit of the English pages in `docs/live/` (34 pages) and `advanced/quizxpress-live-recovery-mode.md`
against the 8.6 source (`iQ3D`, `iQSettings`, `Web/qxbroker`, `Web/qxserver`, `iQSetup` mobile settings)
and `Installer/ReleaseNotes.txt`. Date: 2026-12-14. Decide per row: **D**ocument, **S**kip, or **C**ode bug.
Translations (fr/es/nl) follow from the English changes.

Status: **missing** = not in the docs at all, **partial** = mentioned but incomplete,
**wrong** = the docs contradict 8.6, **text** = conversion leftover / layout fault, **check** = needs a run or Bart's knowledge.

Numbering: A = show screens and controls, B = Director, C = mobile keypads. (A.23 does not exist.)

## Most important

- **Command line (A.77, A.80-A.83):** the documented `-noborder` does not exist, the option is `-borderless` (`iQ3D/Helpers/CommandLineOptions.cs:224`), so the page's own example opens a bordered window. About 15 options are undocumented.
- **Web keypad auto sign-in (C.41):** the docs say `autoconnect=1`, the site reads `connect` (`Views/Home/v2/Index.cshtml:51`).
- **Keyboard table (A.62-A.71):** F and M both toggle borderless/windowed; D, Q, L, Enter, Home/End, numpad +/-, A-F and Space (finish an entrance animation) are missing; the quizmaster menu is off by default.
- **Director overview (B.10-B.14):** 7 of 12+ views listed; Manual Scoring, Analyzer, Chat, Hardware, Galaxy and the slide tabs (Bingo, Trivia Feud, Reveal Word Game) are missing; "Teams" is now "Players / Teams". Dark mode page (B.65-B.67) describes a menu item that is now a Theme submenu (Light/Dark/Automatic).
- **Final scoreboard (A.57, A.58):** the revealing final scoreboard is not mentioned; the 3-2-1 option moved to the Scoreboards tab.
- **Ticketing (C.47-C.49):** tickets can carry a use count and a group, `//` comments; the button is "Update Tickets"; the page ends mid-sentence.
- **Servers (C.18, C.35):** three buzzerpad servers, the docs name two (buzzerpad.au is missing).

## 1. Show screens, keys, command line, recovery mode

Source root: C:\Work\Release86. Docs root: C:\Users\bart_\source\repos\quizxpress-docs\docs.

#### live/index.md

| # | Status | Finding | Evidence | Decision |
|---|---|---|---|---|
| A.1 | partial | Overview only names devices and streaming. It doesn't say that Quiz Show is now the "Live" app, and it has no pointers to the Director, recovery mode, command line or keyboard pages. Nothing on it is wrong. | page content | |
| A.2 | text | "QuizXpress Online Streaming guide, available on our website": the guide is not linked. Is it still on the site? | page line 3 | |

#### live/using-physical-devices.md

| # | Status | Finding | Evidence | Decision |
|---|---|---|---|---|
| A.3 | missing | QuizXpress Torch buzzers (8.0.1) are not covered: no programming steps. The programmer has its own button text for them. | ReleaseNotes 8.0.1 "Support for new 'QuizXpress Torch' type buzzers"; Tools/Programmer/GalaxyBuzzerProgrammer.cs:174 `ManualButtonTorch`; BuzzerHAL/Factory.cs:87 `Device.Torch305V` | |
| A.4 | wrong | The page tells you to click 'Set' to program a keypad and to pair the remote. The buttons are now called 'Set Keypad' and 'Set Remote'. It also says 'Set Buzzer', but that label is device-specific (ManualButtonBuzzer). | Tools/Programmer/ProgrammerForm.resx ("Set Keypad", "Set Remote"); ProgrammerForm.cs:142 `buttonSet.Text = manualButton` | |
| A.5 | missing | There is no pointer to the BuzzerTest tool's battery test for dome buzzers (8.6), or to Setup's "Testing your buzzer setup" page. | ReleaseNotes 8.6 "BuzzzerTest now includes a battery test for QuizXpress dome buzzers" | |
| A.6 | missing | The Galaxy RGB buzzers' controllable LED and the option to turn buzzer sound effects on or off are not mentioned (they may belong on the Setup pages). | ReleaseNotes 8.0.2 Galaxy RGB; 8.0.3 "enable or disable sound effects for physical buzzers within the Quiz Setup" | |
| A.7 | text | Image352 is inline inside a list bullet ("- ![]...Switch off the Luminous"), a conversion leftover. "Sony BuzzTM" should be "Sony Buzz!™". The Sony section links "fastest finger or voting" to live/index.md, which explains neither. | page lines 44, 59, 66 | |
| A.8 | text | The Reply and Sony text still says "Quiz Show" while the rest of the page says "QuizXpress Live". | lines 54, 61, 68 | |

#### live/testing-with-virtual-keypads.md

| # | Status | Finding | Evidence | Decision |
|---|---|---|---|---|
| A.9 | partial | Randomizer is a submenu with Off / One key per second / Ten keys per second, not an on/off toggle. | VirtualKeypad/KeypadForm.resx (Randomizer, Off, One key per second, Ten keys per second); KeypadForm.cs:412/428 timer 1000/100 ms | |
| A.10 | check | "External Tools dropdown in Studio": Studio has Tools > Virtual Keypad ("Launch a new virtual keypad"). Check the exact ribbon path. | IQDesigner/MainForm.resx `buttonItemToolsVirtualKeypad.Text` | |

#### live/starting-a-quiz/index.md

| # | Status | Finding | Evidence | Decision |
|---|---|---|---|---|
| A.11 | partial | It doesn't explain the difference between Run Production and a test run from Studio. A test run passes -testrun -nosnapshot (plus -quickstart / -autorun / -startwith from Studio options), so there is no recovery snapshot, and the quizmaster menu, launch checker and script console behave differently. | IQDesigner/Commands/MainFormCommands.cs:6346-6390 | |
| A.12 | missing | Damaged or empty quiz file: Show now offers to play the quiz.qx.bak backup, and it explains why a file cannot be opened (empty, zip, damaged). | ReleaseNotes 8.6 ENH lines 25 and 35 | |
| A.13 | text | "ribbon QUIZ SHOW -> Run Production": ribbon tab titles are no longer in capitals since 8.5. Also check that the Explorer 'Play' verb still exists. | ReleaseNotes 8.5 "ribbon tab titles are no longer in capital letters" | |

#### live/starting-a-quiz/the-launch-checker.md

| # | Status | Finding | Evidence | Decision |
|---|---|---|---|---|
| A.14 | missing | Fatal issues disable 'Ignore': the quiz cannot be started. The checker has three severities (Warning, Error, Fatal). Examples of Fatal: a Trivia Board/Ladder slide problem, no license for the selected buzzer system or for mobile, a bad skin path. | iQ3D/Dialogs/LaunchCheckerForm.cs:73-77 (`buttonIgnore.Enabled = false`), :139-144; Helpers/LaunchChecker.cs:455,503,734,743,917 | |
| A.15 | missing | 'Edit Skin' button (opens the custom skin in Notepad when a custom skin exists) is not mentioned. | LaunchCheckerForm.resx "&Edit Skin"; LaunchCheckerForm.cs:32,128-130 | |
| A.16 | missing | The checker turns the quizmaster help menu off in production runs (warning CheckerQuizmasterMenuOnInProductionMode: "...will be disabled for this session. You can still open the menu with F1"). | Helpers/LaunchChecker.cs:370-385 | |
| A.17 | partial | The checks listed (videos, directories, sounds) are a small subset. Real checks also cover: no internet or local IP with mobile, license (buzzer/mobile/Bingo), Windows volume muted/low, the sound device, low disk space, missing fonts and styles, a dual-language quiz not in 4:3, Trivia Board/Ladder/Bingo shuffle conflicts, wager follow-up slide, Text/Letter question without a correct answer, input type incompatible with the buzzer system, TTS voice missing, Nahimic, slideshow images too big. | resx keys Checker* in iQ3D/Properties/Resources.resx; LaunchChecker.cs:100-130 | |
| A.18 | partial | When it runs: always in production, and in a test run unless -quickstart is set. -suppressdialogs logs the messages instead of showing them. | Program.cs:3791-3807 `checker.Check(..., IsProduction \|\| !QuickStart)` | |
| A.19 | check | 8.6 no longer plays a test sound in the launch checker (crash fix). Only relevant if the docs mention a sound test (they don't). | ReleaseNotes 8.6 FIX line 75 | |

#### live/starting-a-quiz/the-welcome-screen.md

| # | Status | Finding | Evidence | Decision |
|---|---|---|---|---|
| A.20 | missing | The welcome screen can be switched off: Quiz Setup, Screens tab, "Show the QuizXpress welcome screen". -quickstart also skips it. | iQSetup/SetupForm.resx checkBoxShowWelcomeScreen.Text; SetupForm.Designer.cs:1444 (tabPageScreens); CommandLineOptions QuickStart | |
| A.21 | missing | Right-click context menu of the Quiz Show window: Open Director (D), Advance (Space), Fullscreen (M), Show/hide QR code (Q, internet mobile server only), Exit (asks for confirmation). | iQ3D/Program.cs:1428-1460, CloseWithConfirm 1515 | |
| A.22 | text | Note ends with a stray `*` ("...set correctly in Quiz Setup.*"). The image is indented as a blockquote ("> ![]"). | page lines 15, 21 | |

#### live/starting-a-quiz/the-keypad-and-buzzer-registration-screen.md

| # | Status | Finding | Evidence | Decision |
|---|---|---|---|---|
| A.24 | wrong | The threshold between the grid screen and the counter screen is 150 configured keypads, not 100. Headings "less than 100" and "more than 100" are wrong. | iQ3D/ScreenManager.cs:26 `SignonScreenThreshold = 150`, :174-177 | |
| A.25 | wrong | The note says F1 assigns all 100 buzzers and F2 the configured ones. On the grid screen, F1 and F2 both sign in the keypads configured in Quiz Setup. On the counter screen (more than 150), F1 assigns all keypads and F2 does nothing. | Screens/BuzzerSignOnScreen.cs:1050-1056 (both `AssignDefined`); BuzzerSignOnCounterScreen.cs:782 | |
| A.26 | missing | Esc (and F5 from a presenter remote) resets registration on every registration screen. Space/Enter/B/PageDown start the quiz. | BuzzerSignOnScreen.cs:1035-1048; BuzzerSignOnCounterScreen.cs:767-779; BuzzerAssignmentScreen.cs:809-823 | |
| A.27 | missing | The screen is skipped entirely when Quiz Setup's Advanced tab option "Automatically register all configured keypads and skip the registration screen" is on. It is also skipped for paper-based skins, headless mode, and buzzer systems that need no sign-on (mobile, keyboard). | ScreenManager.cs:163-169; iQSetup/SetupForm.resx checkBoxAutoRegisterKeypads.Text; SetupForm.Designer.cs:1732 (panel3 on tabPageAdvanced) | |
| A.28 | missing | Profile pictures of mobile/web players are shown on the registration tiles (8.6). | ReleaseNotes 8.6 "Profile pictures for players on mobile/web buzzers..."; BuzzerSignOnScreen.cs:139 ProfilePicOffset, :219 AvatarReceived | |
| A.29 | partial | The Sony assignment carousel is used for any buzzer system without fixed IDs when 'anonymous teams' is off, not only Sony. With anonymous teams the grid or counter screen is used. | ScreenManager.cs:180-196 | |
| A.30 | missing | The "more than 100" section says "See below for a screenshot" but there is no image. | page line 38 | |
| A.31 | text | Notes start lowercase ("for testing purposes", "no buzzer assignment") and end with a stray `*`. | lines 34, 44 | |

#### live/starting-a-quiz/the-countdown-screen.md

| # | Status | Finding | Evidence | Decision |
|---|---|---|---|---|
| A.32 | wrong | The option is on the **Advanced** tab, not 'Screens', and is labelled "Show 3 - 2 - 1 'Quiz!' countdown screen". | iQSetup/SetupForm.Designer.cs:1715 `panel3.Controls.Add(checkShow321Countdown)`, :1701 panel3 on tabPageAdvanced; SetupForm.resx checkShow321Countdown.Text | |
| A.33 | check | The quiz screen page says the countdown video "can be replaced with your own video in Quiz Setup". The video comes from the skin (CountDownScreenSkin), and there is no Quiz Setup video setting for it. | Screens/CountdownScreen.cs:46; no countdown-video setting in iQSettings/Settings.cs | |
| A.34 | missing | -quickstart skips this screen. | CommandLineOptions QuickStart; ScreenManager.cs:65 | |

#### live/starting-a-quiz/the-quiz-screen-voting-everybody-answers.md

| # | Status | Finding | Evidence | Decision |
|---|---|---|---|---|
| A.35 | wrong | "This timer counts down from the time indicated when creating the quiz in QuizXpress Live": it should say QuizXpress **Studio**. | line 5 | |
| A.36 | missing | Slide entrance animations (8.6). Quiz Show plays them after the slide transition, and the countdown waits for them. The first Space press finishes the animation instead of advancing. The Director's "Slide animations" setting turns them off. | QuizScreen.cs:10539-10542 (`if (_slide1.HasEntrance && _entranceRunning) FinishEntrance`); Resources.resx SlideAnimationsDirectorMenu "Slide animations"; CLAUDE.md "Slide rendering and entrance animations" | |
| A.37 | missing | Dual language. Quiz Setup's Screens tab, Dual Language setting, chooses what is shown: both languages side by side (default), primary only or secondary only. -language overrides it. | ReleaseNotes 8.6 line 4; CommandLineOptions.ApplyDualLanguageSetting | |
| A.38 | missing | Profile pictures of mobile players in the fastest-finger panel and the bonus screen (8.6). | ReleaseNotes 8.6 line 8 | |
| A.39 | missing | Verbal answer on manually judged multiple choice. While the quizmaster judges a buzz, pressing A-F shows the spoken answer in the buzzer panel, blinking in the answer colour. | QuizScreen.cs:10126-10190 `ShowVerbalAnswer`; DirectorForm.cs:3983-3987 | |
| A.40 | partial | End of Round actions: the list misses "Show the winners and scores of all rounds" (8.5, `ShowRoundWinnerScores`). "Show scoreboard/Show round scores" and "Reset scores" are glued as plain paragraphs instead of list items. | IQLib/Slide.cs:146-156 EndOfRoundActionEnum; ReleaseNotes 8.5 "new end-of-round action: Show the winners and scores of all rounds"; page lines 107-109 | |
| A.41 | wrong | The fastest-finger text says that without lock-out a single player's wrong answer ends the question. Fixed in 8.6: the timer continues. Also with a limited number of attempts the question ends when everyone has used them, and 'Continue after correct answer' no longer shows the correct answer early. The text "If they answer incorrectly ... the countdown continues" only partly covers this. | ReleaseNotes 8.6 FIX lines 87-91 | |
| A.42 | missing | Missing slide types that play on this screen: Majority Rules, Trivia Board, Trivia Ladder, Bingo, Trivia Feud, Speed Round, Pairing, Hotspot, minigames. At least link to the Studio slide format pages. | IQLib/Slide.cs:117-135 SlideType; ReleaseNotes 8.6 (Pairing, Hotspot), 8.0.1 (Speed Round, Trivia Feud) | |
| A.43 | missing | Wager: points-based wagers ("Wagers can also be used with a number of points" is one line) and wagers in a Trivia Board round (8.5) are not explained. | ReleaseNotes 8.5 "use wagers in a Jeopardy Board round"; Slide.WagerTypeEnum | |
| A.44 | missing | Mobile connection lost: since 8.6 a small notice with a spinner shows in the bottom-right corner, no longer a large red box. | ReleaseNotes 8.6 ENH line 42 | |
| A.45 | missing | Animated GIFs on a slide play during the countdown (8.6). | ReleaseNotes 8.6 ENH line 43 | |
| A.46 | text | Conversion leftovers: an invisible soft hyphen at the start of the H1 ("# ­The quiz screen"); "On the next page you see a picture" (Word leftover); "team\player", "Players\Teams", "activated\deactivated" backslashes; notes and bullets wrapped in `*...*` (lines 59-63, 127, 141); the raw HTML table for image408. "[QuizXpress Director](...)for" is missing a space. | lines 1, 48, 59-63, 127, 141, 17-34 | |
| A.47 | text | The heading says "Fastest Finger/ Lock-out" (stray space). The quiz screen section is called "voting" but the page covers every slide type, so the title is misleading. | line 44 | |

#### live/starting-a-quiz/the-leaderboard.md

| # | Status | Finding | Evidence | Decision |
|---|---|---|---|---|
| A.48 | missing | Rank differences: Setup's Scoreboards tab, "Show rank differences on intermediate scoreboards", shows places gained or lost. Link setup/scoreboards-tab.md. | iQSetup/ScoreboardSettingsControl.resx "Show rank differences on intermediate scoreboards"; Settings.ShowDeltas | |
| A.49 | missing | When playing in groups, S shows group totals by default. The leaderboard is also shown on the players' phones (round scores are not), and the leader's jingle plays when the slide has no media. | QuizScreen.cs:3666-3735 (ShowScore, ShowScoresOnMobileDevices, JingleHelper); 8.5 "group scores are now also shown on player devices" | |
| A.50 | missing | Profile pictures of mobile players in the scoreboards (8.6). | ReleaseNotes 8.6 line 8 | |
| A.51 | partial | Keys: Esc also closes the leaderboard. Home/End jump to the top or bottom. Ctrl-E with groups shows the round winners per group. | QuizScreen.cs:10102-10112, 10396-10418, 9927-9931 | |
| A.52 | wrong | The score control screens take '+' and '-' from the **numeric keypad** only (Keys.Add / Keys.Subtract). The + and - on the main keyboard do nothing (see bugs). Ctrl gives 10 points, Alt gives 100. The Pause key dismisses or pauses the selected team. | QuizScreen.cs:10087-10100, DeltaPointsFromKey 10371-10378, 10029-10034 | |
| A.53 | check | "Initially shows the top 20": the count depends on the skin (IntermediateScorePanelSkin margins and single/two columns, two columns from 10 teams). | QuizScreen.cs:2437-2457 | |
| A.54 | text | The raw HTML table for the score-screen images uses `../../../assets` paths and leaves a doubled heading/table layout from conversion. The note starts lowercase. | lines 17-46, 70 | |

#### live/starting-a-quiz/round-winners-screen.md

| # | Status | Finding | Evidence | Decision |
|---|---|---|---|---|
| A.55 | partial | It shows the winners per round, as groups when groups are present. The same view is available as an End of Round action (8.5). There is no screenshot. | QuizScreen.cs:9927-9931 RoundWinners/RoundWinnersGroups; Slide.EndOfRoundActionEnum.ShowRoundWinnerScores | |

#### live/starting-a-quiz/chart-screen.md

| # | Status | Finding | Evidence | Decision |
|---|---|---|---|---|
| A.56 | missing | F9 is the same as C and F10 the same as G. Esc closes the chart. The A/F6 response grid (with options: show response time, keypad numbers, mark correct/wrong) is a separate results view that is not documented. | QuizScreen.cs:10061-10080, 9901-9907; Resources.resx ResponseGridShowTime/ResponseGridShowKeypad/ResponseGridShowCorrectness | |

#### live/starting-a-quiz/the-final-score-screen.md

| # | Status | Finding | Evidence | Decision |
|---|---|---|---|---|
| A.57 | missing | The Revealing final scoreboard (Quiz Setup, Scoreboards tab, Final Scoreboard = Revealing Scoreboard) is not mentioned at all. It reveals places from the bottom up, auto or step by step, with a full-screen top 3. Keys: Space next, Backspace restart, Esc close, Enter resumes auto-scroll. In groups it shows group totals first, and Groups/Individuals in the Director switches between them. Link setup/scoreboards-tab.md. | iQSetup/ScoreboardSettingsControl.cs; Screens/ReverseScoreScreen.cs:195-212; ReverseScoreScreenControl.xaml.cs:1003-1090; ReleaseNotes 8.6 FIX lines 97, 117-119 | |
| A.58 | wrong | The "show top three one by one" option is on the **Scoreboards** tab, not Advanced. Its current label is "Show top three teams in the order 3-2-1 by pressing next on end score screen", and it is only enabled when Classic is selected. | iQSetup/SetupForm.resx tabPageScoreboards.Text; ScoreboardSettingsControl.resx; ScoreboardSettingsControl.cs:54 | |
| A.59 | missing | Keys: Home/End (first/last page), I individual / G group scores, PageUp/PageDown. With a remote: Esc/F5 restart the quiz, '.' (R400 black-screen button) closes. | Screens/ScoreScreen.cs:2463-2507 | |
| A.60 | missing | -autoexit / -autorewind and Setup's automatic restart also apply to the revealing scoreboard (8.6). | ReverseScoreScreen.cs:56-80; ReleaseNotes 8.6 FIX line 97 | |
| A.61 | text | "a ruffle plays": should be "a drum roll plays". | line 3 | |

#### live/controlling-the-quiz.md

| # | Status | Finding | Evidence | Decision |
|---|---|---|---|---|
| A.62 | wrong | F is documented as "toggle full-screen exclusive/windowed" and M as "maximized/normal". In code, F and M both call `SwitchWindowState`, which toggles between borderless full-screen (windowed) and a normal window. There is no exclusive-mode toggle. When the Director is open, M goes to its Fullscreen button. | Program.cs:3182-3183, 2656-2672 (HandleSpecialKeys), 2866-2888 (SwitchWindowState) | |
| A.63 | missing | D opens or brings forward the Director (windowed mode). | Program.cs:3184-3185, 2626-2654 | |
| A.64 | missing | Q shows or hides the QR code / PIN panel (mobile keypads enabled). | Program.cs:3186-3189; context menu 1447-1454 | |
| A.65 | wrong | F1 and F2 on the registration screen: see A.25 (both sign in the configured keypads; "all 100" does not exist). | BuzzerSignOnScreen.cs:1050-1056 | |
| A.66 | wrong | "Escape: Reset; Sony buzzers only": Esc (and F5) reset every registration screen. | BuzzerSignOnScreen.cs:1046-1048; BuzzerSignOnCounterScreen.cs:777-779 | |
| A.67 | missing | Keys not in the table: Enter (commit the score control screen; continue while dismissing players), Esc (close chart, scoreboard, menu, response grid or bonus panel; cancel the score control screen), Home/End (scoreboard and team control), L (Trivia Ladder full screen), numpad +/- while paused (add or remove a second on the countdown), A-F (show the verbal answer, A.39), F5 (scores), F7=E, F8=R, F9=C, F10=G, Pause key (dismiss the selected team), PageUp/PageDown (scroll; with "use remote control" on: correct/wrong/next), B / '.' (next, presenter remotes). | QuizScreen.cs:9868-10113 | |
| A.68 | missing | Space finishes a running slide entrance animation before it advances (8.6). | QuizScreen.cs:10539-10542 | |
| A.69 | partial | Ctrl-E with demographic groups shows round winners per group. Shift-Ctrl-S is documented correctly. | QuizScreen.cs:9927-9931, 10421-10431 | |
| A.70 | wrong | Score control '+'/'-': numpad only (A.52). "Press the Pause screen" should be "Press the Pause key". | QuizScreen.cs:10087-10100, 10029 | |
| A.71 | wrong | The quizmaster hints are **off** by default (`_showQuizmasterHelp = false`), not on. The Setup label is "Show the quizmaster menu after 5 seconds". In production runs the launch checker switches them off for the session anyway, leaving F1 only. | iQSettings/Settings.cs:190, 2357; iQSetup/SetupForm.resx checkBoxShowHelp.Text; LaunchChecker.cs:377-384 | |
| A.72 | partial | The help menu also has 'Disconnect Base' (no shortcut key). The menu strings are "Team Control [E,R,T]" and "Exit [Alt+F4]". F1 works when Idle, Paused, Waiting for countdown or Timed out. | Controls/QuizmasterHelpControl.cs:62-69; Resources.resx Menu*; QuizScreen.cs:9870-9878 | |
| A.73 | missing | The Director's hotkeys (Space, P, C, A/F6, G, Y, N, S/Ctrl-S, E/R/T/W, M, F1 register all, F12) work while the Director has focus. In the Director J is **not** a synonym for Y. | Dialogs/DirectorForm.cs:3995-4111 | |
| A.74 | missing | Alt-F4 closes without confirmation, but the window's close button and the context-menu Exit ask "Are you sure you want to exit the quiz player?". | Program.cs:1510-1526; Resources.resx ConfirmExit | |
| A.75 | text | The bullet list of help-menu items has the bold spanning the whole line from "Team Control" on (the conversion put the `**` around the description). The remote note is wrapped in `*...*`. "Judge given questions" should be "Judge given answers". | lines 11, 133, 158-168 | |
| A.76 | text | "As a learning function, quizmaster hints can be shown after each question to be configured in Quiz Setup": garbled sentence. | line 15 | |

#### live/command-line-options.md

| # | Status | Finding | Evidence | Decision |
|---|---|---|---|---|
| A.77 | wrong | The option is `-borderless`, not `-noborder`, which is not parsed at all. The example "–windowed –noborder" therefore runs a normal bordered window. The example also uses en-dashes (–) and curly quotes, which break when copied. M toggles, see A.62. | iQ3D/Helpers/CommandLineOptions.cs:224-225; Program.cs:1353-1367; iQShell/Mainform.cs:316 uses "-windowed -borderless" | |
| A.78 | wrong | `-singleuser` needs a value: `-singleuser=<name>` (IsArgWithVal). A bare -singleuser is ignored. | CommandLineOptions.cs:239-244 | |
| A.79 | partial | `-startwith=<n>` is 1-based (Studio passes CurrentSlide + 1), so "<0..n>" is misleading. | CommandLineOptions.cs:72-80; MainFormCommands.cs:6382 | |
| A.80 | missing | `-language=0\|1\|2` (0 = both languages, 1 = primary, 2 = secondary) overrides Setup's Dual Language setting. | CommandLineOptions.cs:311-318, Language enum; ReleaseNotes 8.6 line 4, 8.0.2 | |
| A.81 | missing | `-silent` (no sound). `-nosplash` (no startup splash screen). `-suppressdialogs` (no launch checker dialog, no snapshot question, no plugin dialogs; for unattended runs). `-autorewind` (restart from the welcome screen after the final score). | CommandLineOptions.cs:233, 270-289; Program.cs:263, 408, 3793; ScoreScreen.cs:273, 354 | |
| A.82 | missing | `-location=X;Y;W;H` (borderless window at those coordinates). `-forcedirectoron=X;Y;W;H` (Director full screen at those coordinates). | CommandLineOptions.cs:291-309; Program.cs:1342-1350, 1536-1580 | |
| A.83 | missing | `-keepconnections` (keep mobile connections open on a restart). `-nomirror` (no reflection on the welcome screen). `-preferredskin=<name>` (Studio passes the quiz's preferred skin). `-replay=<analyzer file>` (replays recorded answers; implies -autorun). `-production` (production mode: launch checker, quizmaster menu off). `-suppresswillexpiredialog`. `-debugconsole` (statistics console). | CommandLineOptions.cs:229-334; ScreenManager.cs:67, 416; WelcomeScreen.cs:526; BuzzerEmulator.cs:86-97 | |
| A.84 | check | Decide whether to document the internal or diagnostic switches: -testrun and -studiofile= (set by Studio), -debugqlm and -debugvf (diagnostic logging), -exclusive (parsed but unused), -bugtrap (no effect, always on). -mcp/-nomcp are `#if DEBUG` only (iQ3D/Debugging/DebugMcpHost.cs) and must NOT be documented. | CommandLineOptions.cs; DebugMcpHost.cs:25-56 | |
| A.85 | partial | `-autorun`: the emulator answers **and presses Next**, and it must be spelled exactly in lower case (see bugs). `-autoexit` also ends the revealing scoreboard (8.6). | CommandLineOptions.cs:255; ReleaseNotes 8.6 line 97 | |
| A.86 | partial | `-scorefile=<file>` writes a CSV. It was broken before 8.6 (fixed); multiple-response answers are counted per answer. | ReleaseNotes 8.6 FIX line 101 | |
| A.87 | text | Italic or escaped option names in the table (`\-*nosnapshot*`, `*-windowed*`) render inconsistently. Use code formatting. "–nosnapshot", "–startwith=5" and "–autorun" use en-dashes. | lines 7-19 | |
| A.88 | check | `-preload`: loading on demand is the default since 8.5; check that the option is still useful (quizzes up to 2 GB, 32-bit address space). | CommandLineOptions.cs:85-87; Program.cs:2031; CLAUDE.md memory section | |

#### advanced/quizxpress-live-recovery-mode.md

| # | Status | Finding | Evidence | Decision |
|---|---|---|---|---|
| A.89 | missing | The skin can make the snapshot question automatic: BehaviourSkin `LoadSnapshot` = Prompt / Restore / Discard. | Program.cs:412-435 | |
| A.90 | missing | -nosnapshot and -suppressdialogs both skip the recovery question, and -nosnapshot also writes no snapshot. Link command-line-options. | Program.cs:408; QuizScreen.cs:870, 7290, 11408 | |
| A.91 | partial | The note says recovery is off "in test mode" from Studio. Correct: Studio adds -nosnapshot to test runs. 'Run Production' passes -production, and double-clicking the file works too. | MainFormCommands.cs:6349-6352, 6389 | |
| A.92 | check | "The quiz must have been started less than four hours ago" (mobile session continuation): could not find a 4-hour limit in iQ3D/Web code; check it. The 4-day snapshot expiry is confirmed. | SnapShot.cs:247 (`> 4 * 24` hours); no 4h constant found | |
| A.93 | check | The USB copy goes to removable drives only (DriveType.Removable), as the docs say. OK. | Helpers/SnaphotShipper.cs:115 | |
| A.94 | text | The first note starts lowercase ("this recovery mode..."). | line 13 | |

#### Images

| Image | Page | Shows | Verdict | Action |
|---|---|---|---|---|
| image349 | using-physical-devices | Low-res system diagram: keypads, Galaxy cubes, wristbands, receivers, scoreboards | outdated (pixelated, no Galaxy RGB/Torch) | |
| image350 | using-physical-devices | Device Programmer v5.0.0.0, Plus Receiver, keypad picture | outdated (version 5.0.0.0) but layout and labels match | |
| image351 | using-physical-devices | Device Programmer, hand+B arrows on keypad | outdated (v5.0.0.0); layout current | |
| image352 | using-physical-devices | Luminous table product photo | not a screenshot | |
| image353 | using-physical-devices | Fleetwood/KeyPoint Reply kit product photo | not a screenshot | |
| image354 | using-physical-devices | Sony Buzz buzzer illustration | not a screenshot | |
| image398 | testing-with-virtual-keypads | VK "Connecting..." | current | |
| image399 | testing-with-virtual-keypads | VK "Connected" | current | |
| image400 | testing-with-virtual-keypads | VK context menu with Randomizer submenu | current (matches resx) | |
| image401 | the-launch-checker | Launch checker, one linked-sound warning, Ignore/Quit | current (no severity variety; shows typo "where detected") | |
| image402 | the-welcome-screen | Welcome screen, blue skin, numbered callouts 1-5 | outdated (old blue skin; default skin is Techno since 8.5) | |
| image403 | the-keypad-and-buzzer-registration-screen | Sony assignment carousel, old blue skin | outdated (old skin) | |
| image404 | the-keypad-and-buzzer-registration-screen | Grid registration 1-108, none signed in, purple skin | check (purple skin; no profile pictures) | |
| image405 | the-keypad-and-buzzer-registration-screen | Grid with 1-100 ticked | check (as 404) | |
| image406 | the-countdown-screen | 3-2-1 countdown frame "3" | current | |
| image407 | the-quiz-screen-voting-everybody-answers | Screenshot of a whole desktop: PowerPoint/Word with a tiny quiz slide and callouts 1-4 | outdated / wrong capture (unreadable, not Quiz Show) | |
| image408 | the-quiz-screen-voting-everybody-answers | Info panel: timer 12, 3/3, correct/wrong/no-answer bars | check (old skin?) | |
| image409-411 | the-quiz-screen-voting-everybody-answers | Sony voting sequence, small blurry neon-skin frames | outdated (low-res) | |
| image412-414 | the-quiz-screen-voting-everybody-answers | Sony voting result frames with team score boxes ("Equipe 1"...; French team names) | outdated (French names, old) | |
| image415 | the-quiz-screen-voting-everybody-answers | Fastest finger wrong answer (John Trivialta, B, -02) | check (no profile picture, pre-8.6 panel) | |
| image416 | the-quiz-screen-voting-everybody-answers | Fastest finger correct answer (A, +06) | check (as 415) | |
| time-to-answer-bar | the-quiz-screen-voting-everybody-answers | 8.6 time-to-answer bar, 3 teams in line | current | |
| image417 | the-quiz-screen-voting-everybody-answers | 20-team scoreboard (two columns), used for "Disable one player" | check (no rank differences/profile pictures; no red selection shown) | |
| image418 | the-quiz-screen-voting-everybody-answers | Round diagram (Question/End of Round boxes) | not a screenshot (Word spell-check underlines visible: "Round", "final") | |
| image419 | the-quiz-screen-voting-everybody-answers | Old Studio (2016 ribbon, capital tabs, old properties grid) with beer audience-response slide | outdated (old Studio UI) | |
| image420 | the-quiz-screen-voting-everybody-answers | Old Studio with wager slide 0/33/66/100 % | outdated (old Studio UI, old properties grid) | |
| image421 | the-leaderboard | Score control 'T' screen | current (purple skin) | |
| image422 | the-leaderboard | Score control 'R' screen | current | |
| image423 | the-leaderboard | Score control 'E' screen | current | |
| image424 | the-leaderboard | Score control 'W' screen (50 teams) | current | |
| image425-432 | the-leaderboard | Toolbar icons (pause, play, minus, plus, reset, scroll, ok, cancel) | current (icons; skin-dependent) | |
| image433 | chart-screen | Answer bar chart (Adele question) | check (old chart style; 8.5 changed default chart formatting) | |
| image434 | the-final-score-screen | Classic final score top 3 with nav buttons | current (classic) | |
| image435 | the-final-score-screen | Checkbox "Show top three teams using the spacebar on end score screen" | outdated (old label, old Advanced tab; now on Scoreboards tab with a new label) | |
| image436 | the-final-score-screen | Group final score (The Girls/The Boys) | current (classic) | |
| image437 | controlling-the-quiz | QuizXpress remote button map | current (diagram) | |
| image438 | controlling-the-quiz | Logitech R400 mapping slide, mentions "version 3.3.3 only" | outdated (text refers to 3.3.3) | |
| image439 | controlling-the-quiz | Labtec presenter mapping | not a screenshot (diagram; OK) | |
| image440 | controlling-the-quiz | Quizmaster help menu ring on a fastest-finger slide | current | |
| snapshot-recovery-dialog | quizxpress-live-recovery-mode | Snapshot recovery Yes/No/Cancel with PIN and server | current (8.6) | |

#### Suspected code bugs

- `-autorun` is matched case-sensitively (`argument == "-autorun"`), while every other option uses `IsArg` (case-insensitive). "-AutoRun" is silently ignored. iQ3D/Helpers/CommandLineOptions.cs:255.
- `-exclusive` is parsed but `CommandLineOptions.Exclusive` is never read. Studio passes it for "Fullscreen" test runs (MainFormCommands.cs:6360), so that setting has no effect. `-bugtrap` is a no-op (`_bugtrap` defaults to true).
- Registration grid screen: F1 and F2 both call `AssignDefined()`. A distinct "assign all" for F1 is missing. BuzzerSignOnScreen.cs:1050-1056.
- Score control +/-: only `Keys.Add`/`Keys.Subtract` (numpad) are handled. Main-keyboard `Oemplus`/`OemMinus` do nothing, which laptops without a numpad cannot work around. QuizScreen.cs:10087-10100.
- F10 toggles pause on the audience emulator in release builds as well as showing the group chart (QuizScreen.cs:10069-10076). This debug side effect is outside `#if DEBUG`.
- The Director does not map J to "correct" (Y only), unlike Quiz Show. DirectorForm.cs:4066.
- UI string typos (iQ3D): LaunchCheckerForm.resx label1 "Some issues **where** detected" (should be "were"); Resources.resx CheckerJingleFolder and CheckerSoundpadFolder "does not **exists**"; CheckerMultiLanguageWrongAspect "set  to 4:3" (double space); CheckerNoMobileSupport "This  is" (double space); ReleaseNotes "BuzzzerTest".
- Device Programmer OnAir pairing UI uses hard-coded English strings ("Pairing new Buzzers", "Start Pairing", "Stop Pairing", "pairing..."). This is a hidden feature, but it is not localized. Tools/Programmer/ProgrammerForm.cs:755-782.

## 2. QuizXpress Director

Source: `iQ3D/Dialogs/DirectorForm*.cs` + `DirectorForm.resx`, `iQ3D/Controls/*`, `iQ3D/Properties/Resources.resx`, `Installer/ReleaseNotes.txt` (RN line numbers = line in file).

8.6 Director tabs, in order (`DirectorForm.Designer.cs` 262-273, labels from `DirectorForm.resx`): Questions, **Players / Teams**, **Manual Scoring**, Responses, **Analyzer**, Round scores (only with end-of-round slides), Extensions (not in Home edition/headless), Media Player, Mobile (only with mobile keypads), **Chat** (appears when a player chats), **Hardware** (buzzers/scoreboards/Galaxy present), Galaxy (Galaxy enabled). Then per-slide custom tabs from `SlideItem.GetDirectorControl`: **Number/Trivia/Emoji Bingo** (`BingoSlideItem.cs:2279`), **Trivia Feud** (`TriviaFeudItem.cs:1181`), **Reveal Word Game** (`RevealWordGame.cs:558`, only with ManualControl). Trivia Board tab is commented out (`TriviaBoardItem.cs:1741`). Responses + Analyzer are removed for paper-based skins (`DirectorForm.cs:1741`).

Command buttons context menu (`DirectorForm.cs:268-293`): **Theme** (Light / Dark / Automatic (follow Windows)), **Slide animations** (check, setting `SlideAnimations`), **Script errors** (4 modes + Open script console, `DirectorForm.ScriptConsole.cs:99-105`). Also a **Theme** drop-down button on the Questions toolbar (`DirectorForm.Theme.cs:28-38`). Notification bars: low memory (`DirectorForm.Memory.cs`, Warning), theme change (`DirectorForm.Theme.cs`, Information). Script button with error count in command list.

#### Director tabs without a page

| # | Tab/panel | What is on it | Proposal | Decision |
|---|---|---|---|---|
| B.1 | Hardware tab | Keypads/Buzzers: status + Reconnect; Scoreboards: status, Show ID, Show Score, Reconnect, Brightness slider (Dim-Bright); Galaxy: status + Reconnect (`DirectorHardwareControl.resx`, `.cs:64-220`). Shown when a buzzer system, scoreboards or Galaxy is configured (`DirectorForm.cs:1733`) | New page `the-hardware-tab.md` (short, one screenshot) + row in index table | |
| B.2 | Chat tab | Player list + conversation + Send (`ChatControl`); appears on first incoming chat (`DirectorForm.cs:237, 337`) | Only described inside the-mobile-tab "Instant chat"; add row to index table and link to that section | |
| B.3 | Bingo tab (Number/Trivia/Emoji Bingo) | `BingoDirectorHostControl`: balls played, paper-card validation, who's close, BINGO! award; opens automatically (only comes forward when on another screen, RN 84) | Documented in studio/slide-and-game-formats/bingo-round.md; add a "Slide-specific tabs" section to index linking there | |
| B.4 | Trivia Feud tab | `TriviaFeudDirectorControl`: reveal answers, cross, playing team wins, multiplier, random two teams (RN 233) | Documented in trivia-feud.md; link from index "Slide-specific tabs" | |
| B.5 | Reveal Word Game tab | `RevealWordGameControl` (manual reveal letters/vowel/consonant/word/all, pick player) | Documented in word-game.md; link from index | |
| B.6 | Script console (Script button + "Script errors" menu, `ScriptConsoleForm`) | Button with error badge; modes Automatic/Indicator/Open on error/Do not show; Open script console | Documented in advanced/scripting/debugging.md; mention + link on index (command area) | |
| B.7 | Low memory NotificationBar | "Quiz Show is running low on memory" / "Restart Quiz Show at a suitable moment..." (`LowMemoryDirectorMessage/Detail`, RN 40) | Short "Messages in the Director" section on index | |
| B.8 | Command-area context menu: Slide animations | Turns off entrance animations of question/answers in the show (`SlideAnimationsDirectorMenu`, `Settings.SlideAnimations`) | Add to index (or dark-mode page renamed to "Director options") | |
| B.9 | Vote statistics panel | Green/blue/red bar under the tabs with counts correct / no vote / incorrect after a question, close button (`DirectorForm.cs:5139-5156`, visible in image455) | Describe on index or questions page | |

#### index.md

| # | Status | Finding | Evidence | Decision |
|---|---|---|---|---|
| B.10 | missing | Views table lists 7 tabs; missing Manual Scoring, Analyzer, Chat, Hardware, Galaxy (all have/need pages) and slide-specific tabs (Bingo, Trivia Feud, Reveal Word Game) | `DirectorForm.Designer.cs:262-273`, `GetDirectorControl` overrides | |
| B.11 | wrong | Tab is labelled "Players / Teams", not "Teams" | `DirectorForm.resx` `tabPageTeams.Text` | |
| B.12 | missing | Visibility conditions incomplete: Mobile only with mobile keypads, Extensions hidden in Home/headless, Galaxy/Hardware only with that hardware, Responses/Analyzer hidden for paper skins | `DirectorForm.cs:1712-1745` | |
| B.13 | wrong | Setup checkbox is "Open QuizXpress Director on startup", not "Enable QuizXpress Director" (Advanced tab is right) | `iQSetup/SetupForm.resx` `checkBoxEnableDirector.Text` | |
| B.14 | missing | Command area: no word on its context menu (Theme, Slide animations, Script errors), the Script button, or the notification bars | `DirectorForm.cs:268-293`, `.ScriptConsole.cs`, `.Memory.cs` | |
| B.15 | text | "on Windows 10, press Windows key + P" - Win+P also on Windows 11; drop version | - | |
| B.16 | check | Mobile app called "QuizXpress Director" here; Mobile tab button says "Pair with Host Remote", controlling-the-quiz.md says "Mobile Director" - align naming | `MobileKeypadsControl.resx` `toolStripButtonShowQR` | |
| B.17 | text | Table header row is the "Questions" row (first row rendered as header, bold markup in cells) - conversion leftover | index.md table | |

#### the-questions-view.md

| # | Status | Finding | Evidence | Decision |
|---|---|---|---|---|
| B.18 | missing | Theme drop-down button on the right of the Questions toolbar (Light/Dark/Automatic) | `DirectorForm.Theme.cs:28-38` | |
| B.19 | partial | Double-click on a normal question opens Edit question (not only minigames); Bingo slide double-click opens round settings; Trivia Ladder/Board/full-screen video say "There is nothing to edit on this slide" | `DirectorForm.cs:4898-4960`, `EditQuestionNotApplicable` | |
| B.20 | missing | Right pane (`SlideViewControl`): correct answers in green, notes below, zoom buttons, Bingo slide shows pattern/game type/paper cards | `SlideViewControl.cs:35,45,104-137` | |
| B.21 | missing | Vote statistics panel (correct/no vote/incorrect) | `DirectorForm.cs:5139` | |
| B.22 | check | "visited (green), current (yellow)" still correct (also in dark theme) | `DirectorForm.cs:64-67,1612` | |
| B.23 | text | Bullets fully bold (Go to question, Go to end, Edit question, Layout) while "Edit timing" is not - leftover; bold only the button name | page | |

#### the-teams-view.md

| # | Status | Finding | Evidence | Decision |
|---|---|---|---|---|
| B.24 | missing | Filter bar above the grid: "Search players…" / "Search groups…", regular expressions between slashes, count "x of y", Esc clears | `Controls/TeamFilterBar.cs`, `TeamFilter*` resx keys | |
| B.25 | missing | Profile pictures (8.6): Avatar column, enlarged preview on hover, context menu "Reject Avatar" / "Block Avatar" | `DirectorForm.cs:1236-1290,1972-1994`; RN 8 | |
| B.26 | missing | Context menu items not described: Enable / Disable / Disable others / Enable all / Edit / Delete; on open questions "Buzz-in!", "Buzz & Correct", "Buzz & Incorrect" | `DirectorForm.cs:1795-1960`, `DirectorContextMenu*` | |
| B.27 | missing | Refresh button; Ticket column (ticket sales) | `toolStripButtonRefreshTeams`, `TeamGridHeaderTicket` | |
| B.28 | partial | Import Scores only works on the welcome screen; imports teams, scores, optionally keypads | `toolStripButtonImportScores.ToolTipText` | |
| B.29 | wrong | Edit form: title is "Edit player/team data", has Galaxy device, Scoreboard and new Notes field; text lists only name/group/keypad/score | `EditTeamForm.resx` (label5-label7) | |
| B.30 | check | AI roast "requires 5 AI credits" - no cost found in source; verify current price | `DirectorForm.cs:3080-3120` (no credit constant) | |
| B.31 | text | Right-click intro sits inside a `>` blockquote with the multi-edit form; right-click list should be its own section (## Context menu) | page lines 37-41 | |
| B.32 | text | Note ends in stray `*` ("connection.*"), lower-case start; bullets fully bold (leftover) | page last line | |

#### the-manual-scoring-view.md

| # | Status | Finding | Evidence | Decision |
|---|---|---|---|---|
| B.33 | wrong | Tab name in the product is "Manual Scoring" (OK) but RN calls it "Manual points tab"; page fine - only check RN wording | RN 7 | |
| B.34 | missing | "Large notification" option next to "Show on quiz screen" | `ScoreEditorLargeNotification`, `DirectorScoreEditorControl.xaml:623` | |
| B.35 | missing | Search field above the player list; selection summary "2 players selected: …"; status of last action | image448, `ScoreEditorMultiplePlayersSelected`, `ScoreEditorNoActionYet` | |
| B.36 | missing | Right-click a score button: "Change value..."; Settings window: values of all buttons, Notifications, Import/Export (ScoreButtons.json) to copy to another PC, stored per computer | `ScoreEditorChangeValue`, `ScoreEditorSettingsSubHeader`, `ScoreEditorSettingsWindow.xaml:216-232` | |

#### the-analyzer-view.md

| # | Status | Finding | Evidence | Decision |
|---|---|---|---|---|
| B.37 | missing | Toolbar not described: Refresh, Export... (saves Analyzer XML), Teamname filter + clear, Expand all / Collapse all, Limit N teams | `AnalyzerView.resx`, `AnalyzerView.cs:640` | |
| B.38 | missing | Hidden for paper-based skins | `DirectorForm.cs:1743` | |
| B.39 | check | Link to the Analyzer app docs (opening the exported XML) would help | - | |

#### the-responses-view.md

| # | Status | Finding | Evidence | Decision |
|---|---|---|---|---|
| B.40 | partial | Not shown with paper-based skins | `DirectorForm.cs:1743` | |
| B.41 | check | Grid shows answer letter, keypad, name, time per tile in answer colour, grey for no response - describe the colours | image450 | |

#### the-round-scores-view.md

| # | Status | Finding | Evidence | Decision |
|---|---|---|---|---|
| B.42 | missing | Toolbar "Individual scores" / "Group scores" (only when groups are used) | `DirectorForm.resx` `toolStripShowIndividual/Group`, `DirectorForm.cs:980-988` | |

#### the-extensions-view-mini-games-and-plugins.md

| # | Status | Finding | Evidence | Decision |
|---|---|---|---|---|
| B.43 | missing | "Reset Settings" button (shown in image452) not described | `toolStripButtonResetPluginSettings` | |
| B.44 | missing | Configurations menu also has "Set Configuration Folder" / "Clear Configuration Folder" + "Configuration Folder:" label | `configurationsToolStripMenuItem`, `clearConfigurationFolderToolStripMenuItem`, `toolStripLabelConfigurationFolder` | |
| B.45 | missing | Double-click a plugin row (handler exists) | `DirectorForm.cs:4664` | |
| B.46 | wrong | "Please refer to Majority Rules for more information about inserting mini games" - should link minigame.md | studio/slide-and-game-formats/minigame.md exists | |
| B.47 | partial | Tab not shown in Home edition | `DirectorForm.cs:1729` | |

#### the-media-player-tab.md

| # | Status | Finding | Evidence | Decision |
|---|---|---|---|---|
| B.48 | check | Sound board/search sections match 8.6 (`SoundBoard*`, `MediaPlayerView*` keys) | Resources.resx | |
| B.49 | missing | Clicking an empty pad lets you choose a file; missing file shows "{0} is no longer in the media folder" | `SoundBoardEmptyPad`, `SoundBoardMissingFile` | |
| B.50 | partial | "Show on Mobile" (promo image) has a size limit | `MediaFileTooBigForMobile` | |
| B.51 | wrong | image454 toolbar has no List / Sound board buttons and no search field | image454 vs `MediaPlayerViewList` | |

#### the-mobile-tab.md

| # | Status | Finding | Evidence | Decision |
|---|---|---|---|---|
| B.52 | wrong | "Select Jingle: force jingle selection for all players" - it lets the player on the selected device pick a jingle; enabled only with exactly one row selected | `toolStripButtonSelectJingle.ToolTipText`; `MobileKeypadsControl.cs:707` | |
| B.53 | missing | Buttons Refresh, Update Tickets (only when tickets sold), Close Session (disconnects all, cannot be undone), connection status indicator | `MobileKeypadsControl.resx`; `.cs:57,63,345`; `ConfirmCloseSession` | |
| B.54 | partial | Chat is a drop-down: "Open chat for all" / "Close chat for all" | `toolStripDropDownButtonChat`, image457 | |
| B.55 | missing | Settings: "Show server address (URL)" with the PIN indicator, "Custom URL (optional)", "Mute sound", "Image quality" (with Show pictures), Server delay is a collapsible section (open when delay > 0) | `MobileSettingsForm.resx`; `MobileSettingsForm.cs:37-40,156,175` | |
| B.56 | partial | Change device range: also refuses overlap with the hardware keypad range and ranges above the license; snapshot continue keeps PIN after range change (RN 74) | `ChangeMobileDeviceRangeForm.cs:79-126` | |
| B.57 | text | "**Change mobile device range on the fly**" bold line should be `##` heading; "Previously…/you can now" release-note tone; ‘Chat’ tab + “1-20” curly quotes mixed | page | |
| B.58 | text | Bullets with whole text bold; note ends with stray `*`, lower-case start | page | |
| B.59 | check | Chat note "only available on the buzzerpad web buzzer, not Smart Buzzer app" - verify for 8.6 | - | |

#### the-galaxy-tab.md

| # | Status | Finding | Evidence | Decision |
|---|---|---|---|---|
| B.60 | missing | General section has 5 answer colours (A-E; with FF-capable 303 buzzers/305V torches: FF, A-D) and timer colours "Timer running / Timer paused / Timer ends" | `DirectorGalaxyControl.Designer.cs:496-515`, `.cs:78-107` | |
| B.61 | wrong | "ABCD color boxes" -> A-E | same | |
| B.62 | text | "On the next page, you will find a picture of the ... Galaxy tab" - Word leftover, and there is no screenshot of the tab at all | page | |
| B.63 | text | Section titles (General section, Fixed color section, Select Lucky Winner(s), Reverse..., Lightshow) are bold lines -> `##` headings | page | |
| B.64 | check | Fixed colour section has a "Set Color" button not mentioned | `buttonFixedSetColor` | |

#### quizxpress-director-dark-mode.md

| # | Status | Finding | Evidence | Decision |
|---|---|---|---|---|
| B.65 | wrong | Menu item is "Theme" with Light / Dark / Automatic (follow Windows), not a "Dark mode" check; also a Theme button on the Questions toolbar | `DirectorForm.Theme.cs:24-45`, `DirectorTheme*` keys | |
| B.66 | partial | After a change an information bar says "The new theme is used the next time the Director opens." | `DirectorThemeRestart` | |
| B.67 | missing | Same context menu holds "Slide animations" and "Script errors" - page could become "Director options" | `DirectorForm.cs:273-292` | |
| B.68 | text | Note starts lower-case "you will need" | page | |

#### Images

| Image | Page | Shows | Verdict | Action |
|---|---|---|---|---|
| image441.webp | index | Director, Questions tab, tabs Questions/Teams/Responses/Round scores/Extensions/Media Player/Mobile, no Edit timing | outdated (old "Teams" label, no Manual Scoring/Analyzer, old light toolbar) | retake 8.6 overview |
| image442.webp | the-questions-view | Tab strip + Questions toolbar (Edit timing, Layout) | outdated (no Manual Scoring/Analyzer tabs, no Theme button) | retake |
| image443.webp | the-teams-view | Players / Teams grid + toolbar | outdated (no filter bar, no avatar column, no Manual Scoring tab) | retake |
| image444.webp | the-teams-view | "Edit player data" dialog | outdated (now "Edit player/team data" with Notes) | retake |
| image445.webp | the-teams-view | Bingo card dialog of a player | current (probably) | keep |
| image446.webp | the-teams-view | Edit scores table | current | keep |
| image447.webp | the-teams-view | Edit multiple player/team data (Score Addition, Group) | current | keep |
| image448.webp | the-manual-scoring-view | Manual Scoring tab, 8.6.0.208 | current | keep |
| image449.webp | the-analyzer-view | Analyzer tab expanded question | outdated (no Export… button, no Manual Scoring tab) | retake |
| image450.webp | the-responses-view | Responses grid, old tab strip (Teams, no Analyzer/Mobile) | outdated (tab strip); grid itself OK | retake or crop to grid |
| image451.webp | the-round-scores-view | Round scores grid, old tab strip, "Toggle Fullscreen" button | outdated | retake |
| image452.webp | the-extensions-view | Extensions tab incl. Reset Settings, Configurations | outdated (no Manual Scoring/Analyzer tabs, fewer plugins) | retake |
| image453.webp | the-extensions-view | Plugin rows with configuration column | current | keep |
| image454.webp | the-media-player-tab | Media list + toolbar | outdated (no search, no List/Sound board buttons, old tabs) | retake |
| media-player-search.webp | the-media-player-tab | Filtered media list (added 2026-10) | current | keep |
| media-player-sound-board.webp | the-media-player-tab | Sound board pads (2026-10) | current | keep |
| media-player-sound-board-menu.webp | the-media-player-tab | Sound board + pad menu (2026-10) | current | keep |
| image455.webp | the-mobile-tab | Mobile tab, Director 8.0.0.138, vote stats bar | outdated (no Manual Scoring tab; toolbar otherwise current, Update Tickets hidden) | retake |
| image456.webp | the-mobile-tab | Latency chart column, old tab strip | outdated (no Send message/Chat/Close Session buttons) | crop to grid or retake |
| image457.webp | the-mobile-tab | Chat drop-down Open/Close chat for all | current | keep |
| image458.webp | the-mobile-tab | Web keypad with chat button | not a Director screenshot (web keypad) | check vs current keypad |
| image459.webp | the-mobile-tab | Web keypad chat box | not a Director screenshot (web keypad) | check |
| image460.webp | the-mobile-tab | Chat tab conversation | current (probably) | keep |
| image461.webp | the-mobile-tab | Mobile Settings dialog | outdated (no Image quality; Server delay now collapsible) | retake |
| image462.webp | the-mobile-tab | Game PIN indicator on quiz screen | not a Director screenshot (show screen) | keep |
| image463.webp | the-mobile-tab | Dark Director, Mobile settings + Change device range dialog | mostly current (Image quality missing) | keep, retake with settings |
| image464.webp | the-galaxy-tab | Galaxy wristbands/spheres photo | not a screenshot | keep |
| image465.webp | the-galaxy-tab | Galaxy buzzer photo | not a screenshot | keep |
| image466.webp | the-galaxy-tab | Torches photo | not a screenshot | keep; add a Galaxy tab screenshot |
| image467.webp | quizxpress-director-dark-mode | Dark Director 8.1, context menu "Dark mode" | outdated (menu now Theme submenu + Slide animations + Script errors) | retake |

#### Suspected code bugs

- Wrong/copy-pasted tooltips in `iQ3D/Dialogs/DirectorForm.resx`: `toolStripButtonEditQuestion` and `toolStripButtonEditTiming` = "Go to the end of the quiz."; `toolStripButtonAddTeam` and `toolStripButtonDeleteTeam` = "Edit details for the selected team"; `toolStripButtonUndoLastQuestion`, `toolStripButtonEditScores` = "Reset the scores of the selected players/teams." (Reset Scores resets all); `toolStripButtonAgreeDisagree` (Thumbs Up/Down) = "Judge the given answer as incorrect."; `toolStripShowIndividual`/`toolStripShowGroup` = "Refresh the data".
- `DirectorForm.resx`: inconsistent caps/labels "Roundscore Individual", "Round Winners individual", "Show Individual Scores" vs "Scores (S)".
- Tab captions not localized: "Trivia Feud" (`TriviaFeudItem.cs:1189`), "Reveal Word Game" (`RevealWordGame.cs:571`), commented Trivia Board.
- Hard-coded English: `MessageBox.Show("The plugin is not installed!", ...)` (`DirectorForm.cs:4928`).
- Typos in plugin descriptions shown on the Extensions tab: "The Chrone challenge" (`Plugins/Stopwatch/Properties/Resources.resx:121`), "allowes drawing of prices" (`Plugins/WheelOfFortune/Properties/Resources.resx:125`, also `Web/QX.Server.Shared/Demo/DemoSettings.cs:132`).
- `MediaFileTooBigForMobile`: "...({0}) to send to the mobile devices. the limit is ({1})." lower-case "the".
- `ChatControl.resx` / `ResponseControl.resx` have no localized variants (check for untranslated strings in code).
- `MobileKeypadsControl.resx` tooltip "so he/she can't connect" - fine, but `toolStripButtonMesage` name typo (internal only).

## 3. Mobile keypads

Docs: `C:\Users\bart_\source\repos\quizxpress-docs\docs\live\using-mobile-keypads\`. Source: `C:\Work\Release86`.
Short forms: RN = `Installer/ReleaseNotes.txt`, KP = `Web/qxbroker/Scripts/v2/keypad.js`, IDX = `Web/qxbroker/Views/Home/v2/Index.cshtml`, LOC = `Web/qxbroker/Scripts/locales/default.js`.
Quiz Setup settings that are already covered in `setup/setting-up-mobile-keypad-support.md` (profile pictures, custom fields, groups, proxy, connectivity test, host remote) are flagged here only where the player or host side is missing from these pages. These pages should then link to that page, not repeat it.

#### index.md

| # | Status | Finding | Evidence | Decision |
|---|---|---|---|---|
| C.1 | text | A one-sentence stub with no links to its six subpages and no hint of which option to pick (web / app / local Wi-Fi). | index.md:3 | |

#### overview.md

| # | Status | Finding | Evidence | Decision |
|---|---|---|---|---|
| C.2 | wrong | "Branding designer to customize the mobile app with logos and colors": the App Branding dialog has no colours. It has a footer logo (max 480x48), a welcome image and a background image (max 1080x1920), plus Import/Export/Reset. It is not available with a Home licence. The welcome image is also shown by the web keypad, so this is not app-only. | `iQSetup/BrandDesignForm.resx` (Footer logo, Welcome Image, Background Image, Import, Export, Reset); `BrandDesignForm.cs:81-82,169-172`; `Resource1.resx` NoBrandingSupport "The QuizXpress Home license does not support branding..."; KP:799-801 `Branding.wiu` | |
| C.3 | partial | The list of question types on the phone is from 7.x. Missing: pairing question and hotspot question (8.6 NEW, own web keypad screens), Bingo cards with Bingo claim, wager/audience response/minigame voting (MC), Trivia Feud multi-input, multiple text answers, banners/full-screen pictures. | RN 8.6 "New question type: Pairing Question" / "Hotspot Question"; IDX slides `qx-pairing-slide`, `qx-hotspot-slide`, `qx-bingo-slide`; `iQ3D/Helpers/Converters.cs` ToInputType (Wager/AudienceResponse/Minigame -> MultipleChoice, PairingQuestion -> Pairing, HotSpot); RN 8.0.2 Trivia Feud "buzzerpad now presents multiple input fields" | |
| C.4 | missing | Player features on the phone that are not mentioned anywhere on these pages: profile picture (8.6), jokers menu, instant chat, response chart and group scores on the phone, final scores in steps. | RN 8.6 "Profile pictures for players on mobile/web buzzers..."; KP `showJokerFab`, `openChat`, `showResponseChart`; RN 8.0.1 "Instant Chat"; RN 8.5 "group scores are now also shown on player devices" | |
| C.5 | check | "For large groups of players (up to 2000)": the server caps a session at 5000 keypads. The real limit is the licence and the Mobile device range. Confirm which number to publish. | `Web/QX.Server.Shared/Globals.cs:14` `MaxKeypads => 5000` | |
| C.6 | partial | Bonus points "for the top 3 teams": 8.6 adds a maximum for how often one player can get bonus points. | RN 8.6 "you can now set the maximum number of times a player can get bonuspoints" | |
| C.7 | text | The first table has an unnamed second column (empty header). The pros/cons table is raw HTML left over from conversion. | overview.md:9, 18-58 | |
| C.8 | text | `<!-- -->` at line 86 breaks the jingle list. The three situations (bonus points, fastest finger, intermediate scores) should be sub-bullets of "User selectable team jingles". | overview.md:84-92 | |
| C.9 | text | Uses "quiz player" for Quiz Show. Scenario 3 names the app button "*JOIN Wi-Fi Game*", while other pages use different labels (see C.25). | overview.md:5,90 | |

#### setting-up-the-system.md

| # | Status | Finding | Evidence | Decision |
|---|---|---|---|---|
| C.10 | text | "**Server mode**" and "**Stand-alone Wi-Fi mode**" are bold paragraphs that should be `##` headings. | setting-up-the-system.md:5,9 | |
| C.11 | missing | The server choice is not explained here: buzzerpad.com (Central US), buzzerpad.eu (Western Europe) and **buzzerpad.au (Central Australia)**, set under Quiz Setup > Configure proxy / server, with a proxy option. | `iQSetup/AdvancedMobileSetupForm.resx` comboBoxServerUrl.Items/1/2 (.com/.eu/.au), "Connect via proxy server"; `Mobile/VirtualRemote.Android.Mui/Resources/values/array.xml` "Central Australia" | |
| C.12 | missing | 8.6: when the connection drops, Quiz Show shows a small notice bottom-right with a spinner while it reconnects (it used to be a red box). Readers of a "reliable internet" section need to know this. | RN 8.6 ENH "When the connection to the mobile keypad server drops, Quiz Show now shows a small notice..." | |
| C.13 | missing | 8.6: Quiz Setup's connectivity test shows a ping chart of the last minute with downtime in red. Link to setup page. | RN 8.6 ENH "connection test ... scrolling chart"; `iQSetup/ConnectivityTestForm*` | |
| C.14 | missing | 8.6: Mobile Settings (Director) "Image quality" (Default/Medium/Low) gets pictures to phones faster on a busy Wi-Fi. This fits the "~50 players per router" advice. | RN 8.6 ENH "Mobile Settings has an 'Image quality'..."; `iQ3D/Dialogs/MobileSettingsForm.resx` "Image quality", Default/Medium/Low | |
| C.15 | missing | 8.6: continuing a quiz on another PC from a snapshot keeps the same PIN and the connected phones and scores (server mode only, not local Wi-Fi). Useful as a recovery procedure. | RN 8.6 ENH "continuing a quiz on another PC from a snapshot ... same PIN"; RN 8.6 FIX "continuing ... started a new session with a new PIN when the mobile keypad range had been changed" | |
| C.16 | missing | 8.6: the mobile device range can be changed on the fly in the Director (Mobile tab, Settings, "Change device range"). | RN 8.6 NEW "change the keypad range on the fly from Director"; `MobileSettingsForm.resx` "Change device range" | |
| C.17 | check | Headless mode cannot be combined with physical keypads (Setup refuses). It is not stated where headless is promoted (overview, this page). | `iQSetup/Resource1.resx` HeadlessNotPossibleWithPhysicalHardware; `MobileSettingsControl.cs:322-329` | |

#### using-the-web-based-mobile-keypad.md

| # | Status | Finding | Evidence | Decision |
|---|---|---|---|---|
| C.18 | wrong | "Currently, two servers are available": there are three. buzzerpad.au (Central Australia) is missing. | `AdvancedMobileSetupForm.resx:406` `https://www.buzzerpad.au`; `Web/QX.Server.Shared/Helpers/ErrorMailThrottle.cs:10` (buzzerpad.au live 2026-12-08) | |
| C.19 | text | "QuizXpress Live!" should be Quiz Show. "Quiz Setup on the mobile tab, you indicated which server" is now under "Configure proxy / server". "a their" typo. | using-the-web-based-mobile-keypad.md:5,7,9; `MobileSettingsControl.resx` "Configure proxy / server" | |
| C.20 | missing | Profile picture: on buzzerpad.com/.eu the login screen has an avatar button (Select / Take Picture / Clear). The picture is uploaded only when the host ticked "Allow profile pictures". It can be rejected ("Your profile picture was rejected."). It appears on scoreboards, the fastest finger panel and the bonus screen. Custom-domain tenants do not show it. | IDX:410-433 `qx-avatar-btn`; KP:739-741 `Settings.pp` -> `tryUploadProfileImage`; LOC ProfilePicture*/Avatar*/Camera*; `Controllers/HomeController.cs:407` ShowAvatar only in default tenant; RN 8.6 NEW profile pictures | |
| C.21 | missing | Data collection form: after joining, players get a form for the host's custom fields (text, number, date, e-mail, phone, yes/no). Mandatory fields are marked *, there is a consent checkbox, and SKIP appears only when no field is mandatory. The form is shown once per PIN. | KP:770-776 `Settings.cf`, `hasCompletedCustomFields`; KP ~2440-2590 (types 1/2/4/5, consent, skip); LOC Cf* keys; `iQSetup/CustomFieldsEditorForm.resx` | |
| C.22 | missing | Groups: when the host defined groups, the phone asks "Please select your team" (with a ticket: "Ticket and team"). The group is shown after the player name. | KP:401-406 `getTicketAndGroup`/`getGroup`, KP:3685-3711, KP:3904-3905; LOC SelectTeamHeader, SelectTeamTicketHeader | |
| C.23 | missing | Rejoin/reconnect: PIN, name and a user id are stored in the browser, so a player who closes the page and comes back gets the same keypad and score. The back arrow asks "Leave quiz? ... You can come back at any time". Private/incognito mode breaks this, and the login page warns about it. The page shows "Reconnecting..." and "Slow connection detected" toasts. | KP:123-124,614-617,751-752,4641-4643 (localStorage); KP:575-588 (reconnecting/reregister/connectionSlow); LOC CloseSessionMessage, IncognitoMode, IncognitoDetails, Reconnecting, ConnectionSlow | |
| C.24 | missing | Other web keypad features: the keypad language follows the browser (en, de, es, fr, it, nl, pt, ko, lv, ru, pl, tr). Also missing: the "Install our app" link on phones, the jokers button, chat with the host, response chart, Bingo card with claim/confirm, pairing and hotspot screens, Thumbs up/down ("Yup"/"Nope"), and promotions (also on web, not app-only). | IDX:231 supported languages; IDX:518-520 `qx-app-link` -> `/app` (`Controllers/AppController.cs`); KP:351 agreeOrDisagree, KP:450-456 loadPromotion/showPromotion, KP:525 openChat, KP:562 loadBingoCard | |
| C.25 | missing | Passing `pin` in the URL (also the Q QR code) hides the PIN field. The QR code can also be shown from the Director (Mobile tab button), not only with Q. The QR settings in Mobile Settings ("Custom URL", "URL extension", "Show link to mobile app stores", "Show server URL") are not mentioned. | KP:4954-4957; `iQ3D/Controls/QRPanel.xaml.cs:234-246` (`?pin=` + URLExtension); `iQ3D/Controls/MobileKeypadsControl.cs:560` toolStripButtonShowQR; `MobileSettingsForm.resx` "QR code display settings" | |
| C.26 | text | Note at the end: starts lowercase "we offer", ends with a stray `*`. | using-the-web-based-mobile-keypad.md:31 | |
| C.27 | check | The screenshot table predates the 8.6 login screen (no avatar button). There are no screenshots of pairing, hotspot, Bingo or the custom-fields form. | see Images | |

#### using-the-mobile-apps.md

| # | Status | Finding | Evidence | Decision |
|---|---|---|---|---|
| C.28 | text | "**QuizXpress Smart Buzzer**" and "**QuizXpress Director app**" (lines 5, 11) are bold pseudo-headings that duplicate the real `##` sections below. | using-the-mobile-apps.md:5,11,17,107 | |
| C.29 | check | Button labels are inconsistent: this page says 'Join local Wi-Fi game' and 'Join game with PIN', overview says "JOIN Wi-Fi Game", setting-up says "JOIN WI-FI GAME", and the Android strings are "Join wi-fi game" / "Join game via PIN". The app screenshot (image367) also shows "Join by QR scan", which is not documented. | `Mobile/VirtualBuzzer.Android/Resources/values/strings.xml:19-20`; image367 | |
| C.30 | wrong | "Since QuizXpress 8, the web buzzer on buzzerpad offers the same functionality as the Smart Buzzer app, excluding the local Wi-Fi option and jingle selection." In 8.6 the web keypad also has things the app source in this tree lacks: pairing and hotspot questions, and profile picture upload. The Android app's `GameActivity` switch has no Pairing/HotSpot case (they fall to a banner), and there is no avatar UI. | KP InputType.Pairing/Hotspot; `Mobile/VirtualBuzzer.Android/GameActivity.cs:1529-1551`; `Mobile/Shared/KeypadProtocol.cs` (only AvatarRefused event) | |
| C.31 | text | "On the left, you see an example of a 'first letter' type question." No image is on the left. image367 is the login screen. The element description (number, name, trophy, clock) has no matching picture. | using-the-mobile-apps.md:39-55 | |
| C.32 | missing | Smart Buzzer: Bingo (regular and Trivia Bingo with app 1.6+, custom patterns with app 1.8+) is not mentioned. There is no Bingo page in the live docs at all. | RN 7.x "Regular and Trivia Bingo support (with V1.6 of the Smart Buzzer app)", "custom Bingo patterns (requires Smart Buzzer app version 1.8)"; `Mobile/VirtualBuzzer.Android/Bingo/` | |
| C.33 | missing | 8.6 fastest finger with attempts: the phone turns grey after the last wrong answer, and phones get the question end when nobody can buzz any more. Minor, but this is the feedback section. | RN 8.6 FIX "Smart Buzzer: ... turns grey"; RN 8.6 FIX "Fastest finger with phones..." | |
| C.34 | partial | Remote pairing: besides Quiz Setup's QR code, the Director has "Pair with Host Remote". The computer name shown in the app is the Setup "Location name" (QR = token_location). "New code" resets all registered remotes. The app and Setup call it "host remote". | `iQ3D/Controls/MobileKeypadsControl.resx` "Pair with Host Remote"; `iQSetup/MobileSettingsControl.cs:243-251`, `MobileSettingsControl.resx` "Location name:", "New code", "Mobile host remote"; `Resource1.resx` ConfirmResetQR | |
| C.35 | wrong | The server table lists only Central US and Western Europe. The Director app also offers **Central Australia** (buzzerpad.au). | `Mobile/VirtualRemote.Android.Mui/Resources/values/array.xml`; `Mobile/VirtualRemote.iOS/ViewControllers/Sidebar/ServerModel.cs:30,56` | |
| C.36 | text | "After installing and starting the app, you'll see the following screen:" has no screenshot after it. "will be show" typo. | using-the-mobile-apps.md:109,113 | |
| C.37 | text | Tab descriptions mix a numbered list (1-4) with bullet lists in between, so the numbering restarts. The note at line 161 ends with a stray `*`. "*Individual score, rank and top* 3" has a misplaced `*`. Lines 37 and 181 are blockquotes that should be `!!! note`. | using-the-mobile-apps.md:37,75,161,163-197,181 | |
| C.38 | missing | Remote app additions since 8.5: Trivia Feud data and panels can be turned from the remote, text questions with multiple answers are shown correctly, and Quiz Center quiz filter. Volume is mentioned. Check what the app shows today. | RN 8.5.1 "allow selecting/turning Trivia Feud survey panels with the remote control", "Trivia Feud data is now visible in the remote director app" | |
| C.39 | check | "ERT buttons and volume control are currently only available on Android; the iOS version will follow": still true per source (iOS RemoteViewController has no master volume). Rephrase without "will follow" or confirm. | RN 8.5 "control the master volume ... from the Director app (Android)"; `Mobile/VirtualRemote.iOS/ViewControllers/RemoteViewController.cs` | |
| C.40 | partial | Promotions are described as a Smart Buzzer feature only. The web keypad shows them too (`qx-promo-slide`). The button name "Show on Mobile" is correct. | KP:450-461; IDX `qx-promo-slide`; `iQ3D/Controls/MediaPlayerControl.resx:242` | |

#### branding-the-buzzerpad-website.md

| # | Status | Finding | Evidence | Decision |
|---|---|---|---|---|
| C.41 | wrong | `autoconnect=1` does nothing. The page reads the query parameter **`connect`** (`connect=1`). The documented example `pin=12345&fname=Player1&autoconnect=1` does not sign in automatically. | IDX:51 `Request.QueryString["connect"]`; KP:4982 `if (autoConnect === "1")` | |
| C.42 | missing | Parameters missing from the table: `logincolor` and `loginbordercolor` (hex without #, login box background and border), and `tickets=1` (shows a TICKET field on the login screen instead of the popup). | IDX:56-71, IDX:92, IDX:494-498 | |
| C.43 | partial | `logo` must be an absolute http(s) URL. Any other value removes the logo entirely. Passing `themecolor` turns off the pulsing login animation. Passing `pin` hides the PIN field. | IDX:466-471 `passedLogo.StartsWith("http")`; IDX:86-89; KP:4954-4957 | |
| C.44 | text | "Customizing with URL parameters" (line 15) is plain text and should be a `##` heading. Item 3 is glued to a broken blockquote (lines 11-13 split mid-sentence). The numbered list uses `1)` style. | branding-the-buzzerpad-website.md:9-15 | |
| C.45 | text | The example link's href ends in `%20` while its text does not. Option 2 says "QuizXpress Director ... Mobile tab, press Settings ... URL Extension field". The actual label is "URL extension (parameters)" under "QR code display settings", next to "Custom URL (optional)", which is not documented. | branding-the-buzzerpad-website.md:36,7; `iQ3D/Dialogs/MobileSettingsForm.resx` | |
| C.46 | missing | The page covers only URL parameters. The App Branding of Quiz Setup (welcome image) also shows on the web keypad, and custom tenant domains exist. Link to Quiz Setup branding and state the Home licence restriction. | KP:799-801; `Controllers/HomeController.cs` Tenants; `Resource1.resx` NoBrandingSupport | |

#### making-money-by-selling-tickets.md

| # | Status | Finding | Evidence | Decision |
|---|---|---|---|---|
| C.47 | wrong | "Each ticket can only be used once at a time": a line can carry a use count (`ticket, 5`) and a group (`ticket, 5, Group`). Lines starting with `//` are comments. Separators are comma, semicolon or space. | `iQ3D/RemoteDirector.cs:452-523` (formats "ticket / ticket, #count / ticket, #count, group"); `Web/QX.Server.Shared/Models/Ticket.cs` Count; RN 7.x "assign players to a group based on the ticket and ... how many times a ticket can be used" | |
| C.48 | missing | A ticket with a group puts the player in that group automatically (`TeamTracker` uses `TicketGroupMapping`). Without a group, the phone asks "Ticket and team". The Director's team grid has a Ticket column. | `iQ3D/Helpers/TeamTracker.cs:2302-2304`; KP:401-403; `iQ3D/Properties/Resources.resx` TeamGridHeaderTicket | |
| C.49 | text | The button is "Update Tickets" (tooltip "Update the tickets on the server."), not 'Refresh Tickets'. Quiz Show then reports "Uploaded {0} tickets to the server." | `iQ3D/Controls/MobileKeypadsControl.resx:231-234`; `iQ3D/Properties/Resources.resx` TicketsUploaded | |
| C.50 | missing | Player side: the ticket popup ("Ticket required"), the messages for an invalid ticket and for a ticket already in use (it names the player and keypad), and `ticket=` in the join link (see branding page). `tickets.txt.txt` is accepted too (hidden extension). | LOC TicketPromptTitle/Desc, InvalidTicket, TicketInUse; `iQ3D/RemoteDirector.cs:471-473` | |
| C.51 | text | The page is one long paragraph that ends mid-sentence with a comma ("...upload the latest updates,"). It needs steps and an example file. | making-money-by-selling-tickets.md:3 | |

#### Images

| Image | Page | Shows | Verdict | Action |
|---|---|---|---|---|
| image355.webp | setting-up-the-system | Diagram: laptop, router, phones, projector (stand-alone Wi-Fi) | not a screenshot (diagram, low-res, labels unreadable) | |
| image356.webp | using-the-web-based-mobile-keypad | Quiz Show QR/PIN screen "Scan to join", PIN 19507, buzzerpad.com | current (check against 8.6 skin, Techno is the default) | |
| image357.webp | using-the-web-based-mobile-keypad | Web login "Smart Buzzer REGISTER" (iPhone, buzzerpad.eu) | outdated (no profile-picture button, no "Install our app" link) | |
| image358.webp | using-the-web-based-mobile-keypad | Simple web keypad A-F with raise-hand | current | |
| image359.webp | using-the-web-based-mobile-keypad | Web numeric question | current | |
| image360.webp | using-the-web-based-mobile-keypad | Web promo image (coffee) | current | |
| image361.webp | using-the-web-based-mobile-keypad | Web ordered picture question | current | |
| image362.webp | using-the-web-based-mobile-keypad | Web MC with picture | current | |
| image363.webp | using-the-web-based-mobile-keypad | Web picture effect question | current | |
| image364.webp | using-the-web-based-mobile-keypad | Web text question with picture, "TAP TO ANSWER" | current | |
| image365.webp | using-the-web-based-mobile-keypad | Web MC with picture answers (flags) | current | |
| image366.webp | using-the-mobile-apps | App Store / Google Play badges | not a screenshot | |
| image367.webp | using-the-mobile-apps | Smart Buzzer login (purple: name, PIN, Join game with PIN, Join local Wifi game, Join by QR scan) | current (verify against the store app) | |
| image368.webp | using-the-mobile-apps | App fastest finger | outdated (old app look) | |
| image369.webp | using-the-mobile-apps | App MC | outdated (old app look) | |
| image370.webp | using-the-mobile-apps | App first letter grid | outdated (old app look) | |
| image371.webp | using-the-mobile-apps | App full text | outdated (old app look) | |
| image372.webp | using-the-mobile-apps | App numeric | outdated (old app look) | |
| image373.webp | using-the-mobile-apps | App MC with picture | outdated (old app look) | |
| image374.webp | using-the-mobile-apps | App MC with picture effect | outdated (old app look) | |
| image375.webp | using-the-mobile-apps | App fastest finger with picture | outdated (old app look) | |
| image376.webp | using-the-mobile-apps | App ordered picture answers | outdated (old app look) | |
| image377.webp | using-the-mobile-apps | App numeric with picture, tap to answer | outdated (old app look) | |
| image378.webp | using-the-mobile-apps | App correct-answer feedback | outdated (old app look) | |
| image379.webp | using-the-mobile-apps | Incorrect answer, **redtooth interactive** footer | outdated (Redtooth SmartQuiz app, not Smart Buzzer) | |
| image380.webp | using-the-mobile-apps | Incorrect letter, redtooth footer | outdated (Redtooth app) | |
| image381.webp | using-the-mobile-apps | Bonus points animation (trophy) | outdated (old app look) | |
| image382.webp | using-the-mobile-apps | "1st - 3 bonus points!" | outdated (old app look) | |
| image383.webp | using-the-mobile-apps | Intermediate score "Your Score / 1st Place" | outdated (old app look) | |
| image384.webp | using-the-mobile-apps | "THE FINAL SCORES" | outdated (old app look) | |
| image385.webp | using-the-mobile-apps | "3rd Place!" | outdated (old app look) | |
| image386.webp | using-the-mobile-apps | Score, rank, top 3 | outdated (old app look) | |
| image387.webp | using-the-mobile-apps | Old Director Media Player tab, "Show on Mobile" | outdated (old Director look) | |
| image388.webp | using-the-mobile-apps | Director app fastest-finger judge popup (Wrong/Poll/Right) | outdated (old remote app) | |
| image389.webp | using-the-mobile-apps | Thumbs up/down poll, **redtooth** footer | outdated (Redtooth app) | |
| image390.webp | using-the-mobile-apps | Hamburger menu icon | not a screenshot (icon) | |
| image391.webp | using-the-mobile-apps | Director app Remote tab (**Dutch UI**: SCOREBORD, VOLGENDE, FOUT, GOED; ERT box drawn in red) | outdated (wrong language) | |
| image392.webp | using-the-mobile-apps | Director app minigames list | current (check list matches 8.6 minigames) | |
| image393.webp | using-the-mobile-apps | Director app questions list | current | |
| image394.webp | using-the-mobile-apps | Director app players list | current | |
| image395.webp | using-the-mobile-apps | Director app Sound Pad | current | |
| image396.webp | using-the-mobile-apps | Director app questions with correct/wrong/no answer counts | current | |
| image397.webp | branding-the-buzzerpad-website | Browser showing buzzerpad.eu with Quiz Time logo, orange theme | outdated (old Chrome, old login layout without avatar; personal bookmarks bar visible) | |

#### Suspected code bugs

1. **`autoconnect` parameter name mismatch.** The docs say `autoconnect=1`, but `Index.cshtml:51` reads `Request.QueryString["connect"]`. Either the docs are wrong or the code should also accept `autoconnect` (existing customer links may use the documented name).
2. **Ticket groups with a space in the name are dropped.** `iQ3D/RemoteDirector.cs:485` splits ticket lines on `",; "` and only accepts 1 to 3 tokens. `ABC123, 1, Marketing Team` gives 4 tokens, so the whole ticket is skipped (logged only as "Skipping invalid ticket line"). Mobile group names may contain spaces (RN 8.5 example `group("Marketing Team")`).
3. **Untranslated web keypad strings for Russian and Polish.** `default.ru.js` lacks the 10 profile picture/avatar/camera keys, and `default.pl.js` lacks `BingoConfirmTitle`. Only some call sites have an `||` English fallback, so the rest show `undefined`. `default.se.js` is outdated (23 keys, missing comma after `TimeOut`), but it is not in the `supported` list (`Index.cshtml:231`), so it is never loaded.
4. **Pairing and hotspot on the Smart Buzzer app (unverified, the tree may lag the store app).** `Mobile/VirtualBuzzer.Android/GameActivity.cs:1529-1551` has no case for `InputTypeEnum.Pairing`/`HotSpot` and falls back to a banner, so app players cannot answer the 8.6 pairing/hotspot questions. Profile pictures also have no app UI (only `AvatarRefused` in `Mobile/Shared/KeypadProtocol.cs`).
5. **Dual Language "secondary only" on phones (unverified).** `iQ3D/Helpers/Converters.cs:199-203` sends `question.Question.Text` without regard to `CommandLineOptions.Language`. `TextItem.Text` returns the secondary text only while `Slide.Language == Secondary` (`IQLib/TextItem.cs:230`). With Quiz Setup's new Dual Language = Secondary (RN 8.6), phones may show the primary language while the screen shows the secondary. Needs a run to confirm.

## 4. Totals

- 212 numbered rows: 85 missing, 28 partial, 30 wrong, 39 text, 21 check (the B.1-B.9 rows are Director tabs/panels without a page).
- Screenshots: 124 images on the Live pages, none shared with other sections. About 47 outdated (old Director, old app, Redtooth SmartQuiz app, a Dutch Director, the old Studio UI, image407 shows a PowerPoint/Word desktop), the rest current, to check, or not screenshots. See the Images table of each part.
- Suspected code bugs: see the list at the end of each part. Confirmed so far: `connect`/`autoconnect` (C.41), a ticket group with a space drops the ticket (`iQ3D/RemoteDirector.cs:492`, no branch for more than 3 tokens), `-autorun` is matched case-sensitively (`CommandLineOptions.cs:255`), typos "Some issues where detected" (`LaunchCheckerForm.resx`), "The Chrone challenge" (Stopwatch), "allowes drawing of prices" (Wheel of Fortune), copy-pasted tooltips in `DirectorForm.resx`.
