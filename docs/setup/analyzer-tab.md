# Analyzer results – the Analyzer tab page

During and at the end of every quiz, QuizXpress Live saves the results (players, answers and scores) in a results file, which you open with the [Analyzer](../analyzer/index.md). On the Analyzer tab you choose where that file is saved and what extra information it holds.

![The Analyzer tab in Quiz Setup](../assets/images/setup-analyzer-tab.webp){ width="605" loading=lazy }

**Alternate output file location** – the folder where the results files are saved. Click ‘Browse’ to choose a folder; you can only choose a folder you are allowed to write to. ‘Default’ returns to the standard folder, `%APPDATA%\QuizXpress\Scores`. When the chosen folder does not exist on this computer (for example after importing settings from another computer), the field turns red and QuizXpress uses the standard folder.

**Output file prefix** – text put in front of the name of every results file. The name is made of the prefix, the name of the quiz and the date and time, so a prefix such as ‘PubQuiz-’ or the name of a location makes the files easy to tell apart.

**Analyzer metadata** – three free fields, ‘Field 1’ to ‘Field 3’, stored in every results file. Use them for information the scores do not tell, for example the event, the location or the client.

**Include geolocation (where quiz was played)** – stores the location of the computer in the results file. This needs the Windows location services: when they are switched off, Quiz Setup tells you so when you tick the option.
