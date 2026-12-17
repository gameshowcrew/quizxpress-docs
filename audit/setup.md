# Docs audit: Quiz Setup (pilot)

Audit of the 9 English pages in `docs/setup/` against the 8.6 source (`iQSetup`, `iQSettings`)
and `Installer/ReleaseNotes.txt`. Date: 2026-12-14. Decide per row: **D**ocument, **S**kip, or
**C**ode bug. Translations (fr/es/nl) follow from the English changes.

Status: **missing** = not in the docs at all, **partial** = mentioned but incomplete,
**wrong** = the docs contradict 8.6, **text** = conversion leftover / layout fault.

## 1. Whole tabs without a page

Quiz Setup has nine tabs: Buzzers, Mobile, Teams, Sound, Screens, **Scoreboards**, Advanced,
End of Question, **Analyzer**. Two have no documentation anywhere in `docs/`.

| # | Tab | What is on it (8.6) | Proposal | Decision |
|---|---|---|---|---|
| 1.1 | **Scoreboards** | General: 'Show rank differences on intermediate scoreboards'. Final Scoreboard: 'Classic' or 'Revealing Scoreboard'; for the revealing one 'Start ranking from' (Last place / Position), 'Presentation' (Automatic scrolling / Step-by-step manual reveal), 'Automatic scroll speed', 'After revealing first place press next to scroll down to' (Last place / Position), 'Announcement' text, 'Show the top 3 full screen at the end', 'Top 3 reveal sound', 'Show top three teams in the order 3-2-1 by pressing next on end score screen' | New page `setup/scoreboards-tab.md` + nav entry, with a Setup screenshot and one of the revealing scoreboard in Quiz Show | |
| 1.2 | **Analyzer** | 'Alternate output file location', 'Output file prefix', 'Analyzer metadata' Field 1-3 (stored in the results file), 'Include geolocation (where quiz was played)' (8.0.2) | New page `setup/analyzer-tab.md`, link from `analyzer/` | |

## 2. Per page

### index.md - Quiz Setup overview

| # | Status | Finding | Evidence | Decision |
|---|---|---|---|---|
| 2.1 | partial | The tab overview misses Scoreboards and Analyzer (see 1.x) | `SetupForm.resx` tabPage* | |
| 2.2 | partial | Toolbar above the configuration list (Load, Activate, Delete, Rename) and the Delete/Rename context menu items are not mentioned | `toolStripButton*`, `*ToolStripMenuItem` | |

### configuring-your-hardware-the-buzzers-tab-page.md

| # | Status | Finding | Evidence | Decision |
|---|---|---|---|---|
| 2.3 | missing | 'Wifi Avoidance' setting in 'CRS940 Settings' (Fleetwood Reply) | `label7` | |
| 2.4 | wrong | Refers to the 'Quizmaster hints' help quote; the setting is now called 'Show the quizmaster menu after 5 seconds' (Advanced tab). Check the first-run text still says this | `checkBoxShowHelp` | |
| 2.5 | text | The notes end in a stray `*` (Word italics leftover), also on other pages | | |

### setting-up-mobile-keypad-support.md

| # | Status | Finding | Evidence | Decision |
|---|---|---|---|---|
| 2.6 | missing | 'Connectivity test' button: status, server, latency, last error, and since 8.6 a scrolling ping chart of the last minute with the down time in red | `ConnectivityTestForm`, release notes 8.6 | |
| 2.7 | partial | 'Configure proxy / server': only the server choice is described; 'Connect via proxy server' with URL, user name and password is not | `AdvancedMobileSetupForm` | |
| 2.8 | missing | 'New code' button under the host remote QR code (makes a new pairing code) | `MobileSettingsControl.buttonReset` | |
| 2.9 | missing | Mobile Groups dialog: 'Import Groups' and 'Allow players to switch groups' (screenshot already shows them) | `MobileGroupsForm` | |
| 2.10 | partial | App Branding: the dialog has Welcome Image, Background Image, Footer logo, Import/Export/Reset; the docs say "colors, logo and welcome image" | `BrandDesignForm` | |
| 2.11 | partial | Profile pictures (8.6): only the checkbox; not where the pictures appear (scoreboards, fastest finger panel, bonus screen) | release notes 8.6 | |
| 2.12 | text | 'Data collection with custom fields' is glued onto the last bullet instead of being a heading; stray line "Playing with predefined groups"; 'Mobile host remote section' is bold text instead of a `##` heading | | |
| 2.13 | check | 8.6: the mobile keypad range can be changed on the fly in Director (Mobile tab). Belongs in the Live audit, link from here | release notes 8.6 | |

### setting-up-teams-the-teams-tab-page.md

| # | Status | Finding | Evidence | Decision |
|---|---|---|---|---|
| 2.14 | missing | Sony teams: 'Webcam' button (snap a team photo as avatar) and 'Reset Plays Along' | `buttonWebCam`, `WebCamCaptureForm`, `buttonDeactivateAll` | |
| 2.15 | missing | Note on avatars for numbered keypads: 8.6 also has mobile profile pictures, worth a cross-link | | |

### configuring-sounds-the-sounds-tab-page.md

| # | Status | Finding | Evidence | Decision |
|---|---|---|---|---|
| 2.16 | missing | 'Disable buzzer sounds' and 'Disable sound on buzzers (hardware)' (8.0.3) | `checkDisableBuzzerSounds`, `checkBoxDisableSoundOnBuzzers` | |
| 2.17 | wrong | The category is called 'Correct Answer' in the UI, the docs say 'Right Answer' | `radioCorrectAnswer` | |
| 2.18 | partial | 'Play', 'Add...' and 'Reset...' buttons of the sound list are not explained | `buttonPlay`, `buttonAdd`, `buttonResetSounds` | |
| 2.19 | partial | 'End of countdown music': UI says 'End of countdown (timeout) sound'. 'Root folder of sound pad jingles' bullet is wholly in italics | `groupBox17` | |

### customizing-the-look-the-screens-tab-page.md

| # | Status | Finding | Evidence | Decision |
|---|---|---|---|---|
| 2.20 | missing | 'Show the QuizXpress welcome screen' checkbox | `checkBoxShowWelcomeScreen` | |
| 2.21 | missing | Skin 'Let Quiz Show choose' (8.6): Quiz Show then uses the quiz's preferred skin (Studio, quiz properties, Metadata tab); a skin picked in Setup always wins | `SetupForm.cs:825`, release notes 8.6 | |
| 2.22 | wrong | Logo and animation: the button is 'None', the docs say 'Clear' | `buttonNoLogo`, `buttonNoAnimation` | |
| 2.23 | check | The skin pictures name Dark Theme, TV Show and Techno; check against the skins 8.6 installs (Techno is the default since 8.5) | | |

### other-settings-the-advanced-tab-page.md

| # | Status | Finding | Evidence | Decision |
|---|---|---|---|---|
| 2.24 | wrong | 'Show top three teams using space on end score screen' is no longer on this tab; it moved to Scoreboards (1.1) | `ScoreboardSettingsControl.checkBoxShowTopUsingSpace` | |
| 2.25 | wrong | 'Use remote control' no longer exists in Quiz Setup | not in `SetupForm` | |
| 2.26 | wrong | 'Show Quizmaster Hints' is now 'Show the quizmaster menu after 5 seconds'; the description needs checking against what Quiz Show does now | `checkBoxShowHelp` | |
| 2.27 | wrong | Labels differ: 'Enable QuizXpress Director' → 'Open QuizXpress Director on startup'; 'Show correct answer' → 'Show correct answer on quiz slides'; 'Automatically register all keypads' → '...all configured keypads and skip the registration screen' | `SetupForm.resx` | |
| 2.28 | partial | 'Allow players to revise their answer' can be overridden per slide since 8.5 | release notes 8.5 | |
| 2.29 | text | "see the pictures at the end of 5.4.5" refers to a chapter of the Word manual; replace with a link | | |

### end-of-question-actions.md

| # | Status | Finding | Evidence | Decision |
|---|---|---|---|---|
| 2.30 | missing | Actions 'Reveal bonus points' and 'Show right/wrong grid' (7 actions, docs list 5) | `iQSettings/EndOfQuestionAction.cs` | |

### testing-your-buzzer-setup.md

| # | Status | Finding | Evidence | Decision |
|---|---|---|---|---|
| 2.31 | missing | The Buzzer Test options form has three modes ('Lockout, big button', 'Lockout with ABCD buttons', 'Everyone answers with ABCD buttons'); only 'Check battery level' is described | screenshot `image348` | |

## 3. Screenshots

45 images on the Setup pages. The Setup tab and dialog captures (`setup-*.webp`) were retaken on
2026-11-13 with Setup 8.6.0.323. I opened the Advanced, Screens, End of Question and Mobile Groups
captures and they match 8.6, except Screens. The others come from the same capture session and
were not opened one by one.

| Image | Page | Shows | Verdict | Action |
|---|---|---|---|---|
| `setup-screens-tab.webp` | Screens | Screens tab | **outdated**: no 'Dual Language' group (added after the capture) | Retake |
| `image330.webp` | Teams | Teams tab, Sony flavour, **Setup 6.0** (no Scoreboards tab, old tab order) | **outdated** | Retake with Sony buzzers selected, rename `setup-teams-sony-tab.webp` |
| `image333.webp`, `image334.webp` | Teams | Real-time group responses in Quiz Show, old Classic skin | old look | Retake in the default skin (show integration with simulated keypads and groups) |
| `image346.webp` | End of Question | Correct/incorrect/not answered bar, old skin | old look | Retake in the default skin |
| `image341-343.webp` | Screens | Welcome screens of three skins | check (2.23) | Retake once the skin list is confirmed |
| `image348.webp` | Testing | Buzzer Test options | current | Keep; describe the modes (2.31) |
| `image327.webp` | Mobile | Smart Buzzer data entry form (2026) | current | Keep |
| `image309-323.webp` (14) | Buzzers | Product photos of hardware | not a screenshot | Keep |
| other `setup-*.webp` (21) | all | Setup tabs and dialogs, 8.6.0.323 | current | Keep |

**New screenshots needed** (with the decisions above): Scoreboards tab, Analyzer tab, revealing
final scoreboard in Quiz Show, Connectivity test dialog, Configure proxy / server dialog, Buzzers
tab with Fleetwood Reply selected (Wifi Avoidance).

## 4. Totals

- 2 tabs without a page, 31 findings on the existing pages: 11 missing, 8 partial, 7 wrong,
  3 text, 2 to check.
- Screenshots: 2 outdated, 3 to 6 old-look Quiz Show shots, about 6 new ones.
- No suspected code bugs found in Setup.
