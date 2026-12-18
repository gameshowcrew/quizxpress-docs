# Le schermate del quiz

Dopo il video del countdown compare la schermata del quiz e vengono mostrate le diapositive. Questa pagina descrive che cosa succede sullo schermo con i vari tipi di diapositiva, a partire dalla Votazione, in cui rispondono tutti.

<a id="voting-everybody-answers"></a>

## Votazione (tutti possono rispondere) { #votazione }

Il ‘Pannello Informazioni’ nella parte superiore dello schermo mostra:

1. Il timer del countdown, che parte dal tempo impostato per la domanda in QuizXpress Studio. Sotto il timer vedi la posizione della domanda nel quiz, come numero della domanda/numero totale di domande.
2. I giocatori che hanno risposto. All'inizio compare una griglia di quadrati, uno per ogni pulsantiera, per avere una visione d'insieme. Quando mancano solo poche pulsantiere compaiono i loro numeri e, quando ne restano ancora meno, i nomi dei giocatori impostati in Quiz Setup: così vedi chi deve ancora rispondere.
3. Il numero di giocatori che hanno risposto.
4. I punti per una risposta corretta. I punti possono diminuire nel tempo, a seconda delle impostazioni della diapositiva in Studio.

![](../../assets/images/image407.webp){ loading=lazy }

Quando tutti hanno risposto, o il tempo è scaduto, il sistema giudica le risposte e aggiunge o toglie i punti. Un grafico nella parte superiore dello schermo mostra:

| | |
|---|---|
| ![](../../assets/images/image408.webp){ width="368" loading=lazy } | Il numero di giocatori che hanno risposto correttamente, che hanno sbagliato e che non hanno risposto. |

Con i buzzer Sony una Votazione funziona in modo leggermente diverso. Invece del contatore in alto, compare un pannello con il nome e l'avatar di ogni squadra man mano che risponde. Quando tutti hanno premuto il buzzer, o il countdown è arrivato a zero, QuizXpress Live mostra tutte le risposte scelte, le giudica e mostra i punteggi totali di tutte le squadre:

| ![](../../assets/images/image409.webp){ width="160" loading=lazy } | ![](../../assets/images/image410.webp){ width="166" loading=lazy } | | ![](../../assets/images/image411.webp){ width="155" loading=lazy } |
|---|---|---|---|
| ![](../../assets/images/image412.webp){ loading=lazy } | | ![](../../assets/images/image413.webp){ loading=lazy } | ![](../../assets/images/image414.webp){ loading=lazy } |

Per mostrare o meno ogni voto sullo schermo, usa ‘Mostra feedback individuali durante la votazione (<20 giocatori)’ nella [scheda Avanzate](../../setup/other-settings-the-advanced-tab-page.md) di Quiz Setup.

## Che cosa vedi in ogni diapositiva { #what-you-see-on-every-slide }

- **Animazioni di entrata.** Se la domanda e le risposte hanno un'[animazione di entrata](../../studio/other-functionality/entrance-animations.md), questa parte dopo la transizione della diapositiva. Il countdown inizia quando tutto è sullo schermo, a meno che nella diapositiva non sia attivo ‘Countdown durante Animazione’. La prima pressione della barra spaziatrice (o di ‘Prossimo’) mostra subito la diapositiva completa; la successiva fa avanzare come sempre. Per mostrare tutte le diapositive senza queste animazioni, togli la spunta ad ‘Animazioni delle diapositive’ nel menu che si apre facendo clic con il pulsante destro sui pulsanti di comando di [QuizXpress Director](../quizxpress-director/index.md).
- **GIF animate.** Le GIF animate di una diapositiva vengono riprodotte durante il countdown.
- **Quiz in due lingue.** Vengono mostrate entrambe le lingue affiancate oppure una sola, come impostato in ‘Lingua mostrata’ nella sezione ‘Due lingue’ della [scheda Schermate](../../setup/customizing-the-look-the-screens-tab-page.md) di Quiz Setup. L'opzione della riga di comando `-language` ha la precedenza su questa impostazione (vedi [Opzioni della riga di comando](../command-line-options.md)).
- **Immagini del profilo.** I giocatori con telefono o tablet che hanno un'immagine del profilo compaiono con quella nel pannello Dito più Veloce, nella schermata dei bonus e nelle classifiche.
- **Connessione mobile.** Se cade la connessione al server delle pulsantiere mobili, nell'angolo in basso a destra compare un piccolo avviso con un indicatore rotante mentre QuizXpress Live si riconnette.

<a id="fastest-finger-lock-out"></a>

## Dito più Veloce { #fastest-finger }

In una domanda Dito più Veloce può rispondere solo il primo giocatore che preme il buzzer. Una risposta errata fa perdere punti e il countdown continua:

- Con ‘Escludi se Sbagliata’ attivo (l'impostazione abituale), il giocatore che ha sbagliato non può più rispondere a questa domanda e gli altri possono prenotarsi. Quando nessuno può più prenotarsi, la domanda finisce.
- Senza l'esclusione, il giocatore può prenotarsi di nuovo, tante volte quante ne consente ‘Tentativi di Risposta’ della diapositiva. Quando tutti i giocatori hanno esaurito i tentativi, la domanda finisce e viene mostrata la risposta corretta.
- Con ‘Continua dopo una risposta corretta’, la domanda prosegue anche dopo una risposta corretta, così gli altri possono ancora prenotarsi. La risposta corretta viene mostrata solo alla fine della domanda.

Queste impostazioni sono descritte in [Proprietà avanzate della diapositiva](../../studio/advanced-slide-properties.md).

Una barra nella parte inferiore dello schermo mostra il nome e l'avatar del giocatore che ha premuto per primo, la risposta data e i punti guadagnati o persi. Un grande segno di spunta verde indica che la risposta è corretta.

Il ‘Pannello Informazioni’ in alto mostra, in riquadri separati, i giocatori che si sono prenotati e il loro tempo, da sinistra a destra a partire dal più veloce. Mostra anche i punti in palio, che possono diminuire nel tempo. Non c'è il numero dei giocatori che hanno risposto, perché in una domanda Dito più Veloce non ha senso.

| ![](../../assets/images/image415.webp){ loading=lazy } | ![](../../assets/images/image416.webp){ loading=lazy } |
|---|---|

### Valutazione automatica o manuale { #automatic-or-manual-judging }

Se in QuizXpress Studio è attiva la ‘Valutazione Automatica’ di una domanda a scelta multipla, QuizXpress Live giudica la risposta appena un giocatore preme uno dei pulsanti di risposta del buzzer. I giocatori rispondono quindi con i pulsanti A-B-C-D.

Se la ‘Valutazione Automatica’ è disattivata, i giocatori si prenotano con il pulsante grande e rispondono a voce: sei tu a giudicare la risposta con la tastiera (Y o N), con la pulsantiera Master o con QuizXpress Director (vedi [Controllare il quiz](../controlling-the-quiz.md)). I buzzer senza pulsanti di risposta, come le colonnine Sparkle, funzionano sempre così.

Mentre giudichi una risposta data a voce a una domanda a scelta multipla con valutazione manuale, puoi premere la lettera della risposta data dal giocatore (da A a F). La risposta compare allora nel pannello del buzzer e lampeggia nel suo colore, così il pubblico vede che cosa è stato detto.

### Tempo per rispondere { #time-to-answer }

Puoi limitare il tempo a disposizione di chi si è prenotato per dare la risposta: imposta ‘Tempo Risposta Buzzer’ per la diapositiva in QuizXpress Studio (vedi [Domanda](../../studio/slide-and-game-formats/question.md#time-to-answer-on-fastest-finger-questions)). Senza questa impostazione, il giocatore ha tutto il tempo che il Quizmaster concede.

Appena un giocatore si prenota, una barra lungo il bordo superiore dello schermo si accorcia da destra verso sinistra, passando dal verde all'arancione e poi al rosso. In QuizXpress Director il pulsante ‘La Risposta è Errata’ mostra la stessa barra, così vedi quanto tempo resta.

![Barra del tempo per rispondere in alto sullo schermo, tre squadre in attesa](../../assets/images/time-to-answer-bar.webp){ loading=lazy }

Se non hai ancora giudicato la risposta quando il tempo scade, la risposta conta come sbagliata:

- Il giocatore perde i ‘Punti Nessuna Risposta’ della domanda, non i punti di una risposta sbagliata.
- Come per ogni risposta sbagliata, il giocatore viene escluso (a meno che la modalità di esclusione della diapositiva consenta un altro tentativo, vedi [Proprietà avanzate della diapositiva](../../studio/advanced-slide-properties.md)).
- Se in Quiz Setup è attiva l'opzione ‘Domande Dito più Veloce: in caso di risposta errata, consenti la risposta al giocatore successivo nella prenotazione’ ([la scheda Avanzate](../../setup/other-settings-the-advanced-tab-page.md)), tocca al giocatore successivo che si è prenotato, con una nuova barra. Nell'esempio qui sopra toccherebbe a Team 2, poi a Team 3.

## Tabellone { #billboard }

Una diapositiva Tabellone è statica: i giocatori non possono interagire. Si progetta come una normale domanda, con testi, colori, immagini, suoni e video.

Una diapositiva Tabellone è utile, ad esempio, per:

- annunciare un round;
- mostrare in anteprima la domanda prima di una Votazione;
- mostrare informazioni di marketing con immagini, suoni o video.

## Fine Round { #end-of-round }

Una diapositiva ‘Fine Round’ segna la fine di un round. I giocatori non rispondono; puoi usarla, ad esempio, per mostrare il testo ‘Fine del 3° round’, con video, suoni e immagini come in qualsiasi altra diapositiva.

Una diapositiva Fine Round ha un'‘Azione Fine Round’ (vedi [Fine Round](../../studio/slide-and-game-formats/end-of-round.md)):

- ‘Nessuna Azione’: viene mostrata solo la diapositiva.
- ‘Elimina un Giocatore’: elimina il giocatore con meno punti. Se in fondo alla classifica ci sono più giocatori a pari merito, selezioni quello da eliminare con i tasti freccia o con la pulsantiera Master. Il giocatore selezionato è evidenziato da una luce rossa lampeggiante. Premi la barra spaziatrice o Invio, oppure il pulsante in basso della pulsantiera Master, per eliminarlo. Come scegliere tra i giocatori a pari merito dipende da te: ad esempio con una domanda di stima.
- ‘Elimina Giocatori Manualmente’: selezioni un numero qualsiasi di giocatori da eliminare, uno alla volta, con la tastiera o la pulsantiera Master. Quando hai finito, il pulsante ‘play’ in basso fa proseguire il quiz. Il pulsante con la freccia circolare annulla le eliminazioni, così puoi ricominciare.
- ‘Elimina Giocatori Automaticamente’: il sistema elimina la percentuale impostata di giocatori con i punteggi più bassi, poi mostra i punteggi di quelli rimasti.
- ‘Mostra la Classifica’: mostra la [classifica](the-leaderboard.md) di tutto il quiz.
- ‘Mostra Punteggi Round’: mostra la classifica di questo round.
- ‘Mostra Vincitori e Punteggi di tutti i Round’: mostra il vincitore di ogni round giocato fino a quel momento (vedi [La schermata Vincitori Round](round-winners-screen.md)).
- ‘Azzera Punteggi’: riporta a 0 tutti i punteggi.

![](../../assets/images/image417.webp){ loading=lazy }

Un round è l'insieme delle diapositive comprese tra:

- la prima diapositiva del quiz e la prima diapositiva Fine Round (round 1);
- due diapositive Fine Round;
- la diapositiva dopo l'ultima Fine Round e l'ultima diapositiva del quiz.

L'esempio qui sotto mostra un quiz con tre round.

![](../../assets/images/image418.webp){ width="595" loading=lazy }

Una diapositiva Fine Round conclude anche un round ‘Ultimo Uomo’: tutti i giocatori eliminati dalle domande Ultimo Uomo possono giocare di nuovo.

!!! note
    In QuizXpress Director puoi anche abilitare e disabilitare i giocatori, aggiungerne di nuovi durante il quiz e modificare i punteggi. Vedi [QuizXpress Director](../quizxpress-director/index.md).

## Domanda Test { #test-question }

Una ‘Domanda Test’ si comporta come una domanda normale, ma non aggiunge né toglie punti. Usala per mostrare ai giocatori come funziona il sistema, ad esempio come prima domanda del quiz.

## Demografica { #demographic }

Una diapositiva ‘Demografica’ divide i giocatori in gruppi che gareggiano tra loro, ad esempio in un quiz ‘uomini contro donne’ o ‘marketing contro amministrazione’.

In QuizXpress Studio imposta il tipo della diapositiva su ‘Demografica’ e scrivi il nome del gruppo (ad esempio ‘Uomini’) nel campo ‘Gruppo Demografico’. Usa un layout con una domanda e senza risposte, e chiedi ai giocatori di quel gruppo di premere il buzzer, ad esempio ‘Premi il buzzer se sei un uomo’. Vedi [Gruppi demografici](../../studio/slide-and-game-formats/demographic-groups.md).

!!! note
    Puoi anche dividere i giocatori in gruppi prima dell'inizio del quiz, in Quiz Setup. Vedi [Raggruppare le pulsantiere](../../setup/setting-up-teams-the-teams-tab-page.md#raggruppare-i-keypad).

## Ultimo Uomo { #last-man-standing }

Una domanda ‘Ultimo Uomo’ elimina dal round tutti i giocatori che rispondono in modo errato. Se resta un solo giocatore, vince il round e il quiz passa alla successiva diapositiva Fine Round, o alla fine del quiz. Se tutti i giocatori rimasti sbagliano, nessuno viene eliminato.

<a id="audience-response-questions"></a>

## Audience Response { #domande-di-risposta-del-pubblico }

Una domanda Audience Response raccoglie opinioni o dati statistici dal pubblico. Le risposte vengono registrate ma non influiscono sui punteggi. Al termine, premi C per mostrare un grafico con la distribuzione delle risposte.

![](../../assets/images/image419.webp){ width="604" loading=lazy }

<a id="wager-question"></a>

## Scommessa { #domanda-wager }

In una diapositiva Scommessa i giocatori puntano una parte del loro punteggio sulla domanda successiva, come in Jeopardy. In QuizXpress Studio una diapositiva Scommessa si presenta così:

![](../../assets/images/image420.webp){ loading=lazy }

Il testo predefinito della domanda è ‘Scegli quanto desideri scommettere sulla prossima domanda…’, ma puoi modificarlo. Ogni risposta corrisponde a una percentuale del punteggio del giocatore. In questo esempio, chi risponde ‘C’ scommette il 66% del proprio punteggio: se risponde correttamente alla domanda successiva lo aumenta del 66%, se sbaglia lo perde. Con cinque risposte le percentuali sono 0%, 25%, 50%, 75% e 100%. Puoi cambiare la percentuale di una risposta con la sua proprietà ‘Scommessa’.

Se ‘Tipologia Scommessa’ è impostata su ‘Punti’, ogni risposta corrisponde a un numero di punti invece che a una percentuale.

In un round Tabellone Trivia, una Scommessa viene giocata insieme alla domanda che la segue, quando i giocatori scelgono quella casella. Vedi [Scommessa](../../studio/slide-and-game-formats/wager.md) e [Round Tabellone Trivia](../../studio/slide-and-game-formats/trivia-board-round.md).

## Altri tipi di diapositiva { #other-slide-types }

Anche questi tipi di diapositiva vengono giocati nella schermata del quiz; sono descritti, con le loro impostazioni, nella parte del manuale dedicata a Studio:

- [Regole della Maggioranza](../../studio/slide-and-game-formats/majority-rules.md)
- [Speed Round](../../studio/slide-and-game-formats/speed-round.md)
- [Domanda di Abbinamento](../../studio/slide-and-game-formats/pairing-question.md)
- [Round Tabellone Trivia](../../studio/slide-and-game-formats/trivia-board-round.md)
- [Round Trivia Ladder](../../studio/slide-and-game-formats/trivia-ladder-round.md)
- [Trivia Feud](../../studio/slide-and-game-formats/trivia-feud.md)
- [Round Bingo](../../studio/slide-and-game-formats/bingo-round.md)
- [Moduli Gioco](../../studio/slide-and-game-formats/minigame.md)
