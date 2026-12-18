# QuizXpress Director

QuizXpress Director ti offre un controllo avanzato dello show in corso. Ha un'interfaccia separata, che puoi tenere sullo schermo principale mentre il quiz viene mostrato sul proiettore, sul televisore o sullo schermo LED collegato. Per farlo, imposta il desktop di Windows in modalità estesa (premi il tasto Windows + P e scegli ‘Estendi’).

![](../../assets/images/image441.webp){ loading=lazy }

L'interfaccia di QuizXpress Director è composta da un'area dei comandi (il pannello a sinistra), con tutti i pulsanti disponibili in quel momento, e da una serie di schede, ognuna con una funzione precisa.

## Aprire Director { #opening-director }

Ci sono due modi per aprire la finestra di Director:

1. Spunta ‘Apri QuizXpress Director all'Avvio’ nella scheda Avanzate di Quiz Setup per aprire Director ogni volta che parte lo show. Vedi [Apri QuizXpress Director all'Avvio](../../setup/other-settings-the-advanced-tab-page.md#apri-quizxpress-director-allavvio).
2. In qualsiasi momento dello show, premi il tasto ‘D’.

Se hai più schermi, Director si apre su quello opposto allo show. Quindi, se lo show è sul proiettore e hai esteso il desktop di Windows, Director si apre sullo schermo del portatile. In Quiz Setup, nella scheda ‘Schermate’, puoi anche scegliere lo schermo su cui mostrare lo show.

Puoi chiudere Director quando non ti serve più e riaprirlo in qualsiasi momento con il tasto ‘D’.

!!! note
    Se hai avviato un Modulo Gioco da Director, termina il gioco prima di chiudere Director, altrimenti ne perdi il controllo.

## L'area dei comandi { #the-command-area }

Il pannello a sinistra elenca i comandi disponibili in quel momento, come ‘Prossimo (Spazio)’ o il grafico delle risposte. L'elenco cambia man mano che il quiz avanza.

Quando lo script di una diapositiva scrive nella console o va in errore, tra i pulsanti di comando compare il pulsante ‘Script’ con il numero di errori. Fai clic per aprire la console degli script. Vedi [Test e debug](../../advanced/scripting/debugging.md#durante-uno-show).

Fai clic con il pulsante destro sui pulsanti di comando per queste opzioni:

| Opzione | Che cosa fa |
|---|---|
| ‘Tema’ | Imposta i colori di Director: ‘Chiaro’, ‘Scuro’ o ‘Automatico (come Windows)’. Vedi [Tema e opzioni di Director](quizxpress-director-dark-mode.md). |
| ‘Animazioni delle diapositive’ | Riproduce le [animazioni di entrata](../../studio/other-functionality/entrance-animations.md) della domanda e delle risposte impostate in Quiz Studio. È attiva per impostazione predefinita; togli la spunta per mostrare le diapositive senza animazioni. |
| ‘Errori degli Script’ | Imposta la visibilità della console degli script e contiene ‘Apri Console Script’. Vedi [Test e debug](../../advanced/scripting/debugging.md#durante-uno-show). |

## Le schede { #the-tabs }

| Scheda | Che cosa mostra | Quando è visibile |
|---|---|---|
| [‘Domande’](the-questions-view.md) | Panoramica del quiz caricato e comandi per spostarsi tra le diapositive | Sempre |
| [‘Giocatori / Squadre’](the-teams-view.md) | Panoramica di tutti i giocatori o squadre e dei loro punteggi | Sempre |
| [‘Punteggio Manuale’](the-manual-scoring-view.md) | Pulsanti per aggiungere o togliere rapidamente punti a uno o più giocatori | Sempre |
| [‘Risposte’](the-responses-view.md) | Panoramica delle risposte in tempo reale | Non con uno skin per quiz su carta |
| [‘Analyzer’](the-analyzer-view.md) | Le risposte e i punti di ogni domanda già giocata | Non con uno skin per quiz su carta |
| [‘Punteggi Round’](the-round-scores-view.md) | Punteggi e vincitori per round | Solo se il quiz ha una diapositiva Fine Round |
| [‘Moduli’](the-extensions-view-mini-games-and-plugins.md) | I Moduli Gioco e i Moduli Aggiuntivi installati, con i comandi per avviarli, terminarli e configurarli | Non nell'edizione Home e non in modalità headless |
| [‘Media Player’](the-media-player-tab.md) | File multimediali (audio, video, immagini) da riprodurre o mostrare, più una [Sound Board](the-media-player-tab.md#la-console-dei-suoni) per riprodurre i file con un clic | Sempre |
| [‘Mobile’](the-mobile-tab.md) | I dispositivi mobili connessi e i comandi per gestire le connessioni | Solo se le pulsantiere mobili sono abilitate in Quiz Setup |
| ‘Chat’ | I messaggi dei giocatori e le tue risposte. Vedi [Chat istantanea](the-mobile-tab.md#chat-istantanea) | Quando apri la chat dalla scheda Mobile o un giocatore invia un messaggio |
| [‘Hardware’](the-hardware-tab.md) | Stato della connessione dei ricevitori di buzzer e pulsantiere, tabelloni segnapunti e dispositivi Galaxy | Solo se in Quiz Setup è impostato un sistema di buzzer, tabelloni segnapunti wireless o dispositivi Galaxy; non in modalità headless |
| [‘Galaxy’](the-galaxy-tab.md) | Controllo manuale dei dispositivi LED Galaxy | Solo se i dispositivi Galaxy sono abilitati in Quiz Setup; non in modalità headless |

### Schede di una diapositiva { #tabs-of-a-slide }

Alcune diapositive aggiungono una propria scheda mentre vengono giocate:

| Scheda | Diapositiva | Altre informazioni |
|---|---|---|
| ‘Bingo Numerico’, ‘Trivia Bingo’ o ‘Emoji Bingo’ | Round Bingo. La scheda si apre da sola quando inizia il round; se Director è sullo stesso schermo dello show, la trovi aperta quando apri Director. Elenca le palline estratte, verifica le cartelle cartacee e assegna il Bingo. | [Round Bingo](../../studio/slide-and-game-formats/bingo-round.md#giocare-una-partita-di-bingo) |
| ‘Trivia Feud’ | Trivia Feud. Rivela le risposte, mostra una croce, assegna i punti alla squadra in gioco, imposta un moltiplicatore dei punti o sceglie due squadre a caso. | [Trivia Feud](../../studio/slide-and-game-formats/trivia-feud.md#modalita-manuale) |
| ‘Rivelazione Word Game’ | Word Game con controllo manuale. Rivela lettere, una vocale, una consonante, una parola o tutto, e sceglie il giocatore. | [Word Game](../../studio/adding-multimedia-content/word-game.md) |

## Statistiche dei voti { #vote-statistics }

Quando finisce una domanda di tipo Votazione, una barra in fondo alla finestra mostra quanti giocatori hanno risposto correttamente (verde), quanti non hanno votato e quanti hanno sbagliato (rosso). Chiudila con la croce a destra; scompare anche quando passi alla diapositiva successiva. La barra non compare nei round Bingo, nelle domande Nearest Wins e con gli skin per quiz su carta.

![La barra con le statistiche dei voti in fondo a Director](../../assets/images/director-vote-statistics.webp){ loading=lazy }

## Messaggi in Director { #messages-in-director }

Director mostra alcuni messaggi in una barra in cima alla propria finestra, mai sullo schermo del pubblico:

- ‘Quiz Show sta esaurendo la memoria’: riavvia Quiz Show in un momento adatto, ad esempio tra due round. Il quiz può riprendere da dove eri, con i punteggi.
- ‘Il nuovo tema verrà usato la prossima volta che apri il Director.’: compare dopo che hai cambiato il tema.

Chiudi la barra con la sua croce.

## L'app QuizXpress Director { #mobile-director-app }

Esiste anche un'app per dispositivi mobili, ‘QuizXpress Director’, con quasi le stesse funzioni. Ti permette di controllare il quiz dal telefono o dal tablet, così puoi muoverti e interagire più liberamente con il pubblico. Collegala con ‘Abbina App Director’ nella [scheda Mobile](the-mobile-tab.md). Vedi [QuizXpress Director App](../using-mobile-keypads/using-the-mobile-apps.md#app-telecomando-mobile-director).
