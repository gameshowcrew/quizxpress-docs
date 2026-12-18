# Usare i dispositivi fisici

Un sistema QuizXpress completo di hardware può presentarsi così:

![](../assets/images/image349.webp){ width="514" loading=lazy }

In questa configurazione sono usati tutti gli elementi hardware supportati da QuizXpress: pulsantiere e buzzer, braccialetti Galaxy e tabelloni segnapunti. Come vedi, ogni tipo di dispositivo ha il proprio ricevitore.

Il sistema di buzzer in uso e i numeri delle pulsantiere che partecipano si impostano nella [scheda Buzzer](../setup/configuring-your-hardware-the-buzzers-tab-page.md) di Quiz Setup. Per controllare che ogni pulsantiera o buzzer funzioni, e per controllare le batterie dei Buzzer QuizXpress Dome, usa [Buzzer Test](../setup/testing-your-buzzer-setup.md).

## Usare le pulsantiere, i buzzer e le colonnine buzzer QuizXpress { #usare-i-keypad-i-buzzer-e-le-colonnine-buzzer-quizxpress }

Entrambi i tipi di pulsantiere QuizXpress, Basic e Plus, hanno sei pulsanti e un pulsante Dito più Veloce. Quando viene presentata una domanda, premendo uno dei pulsanti si accende la spia rossa di trasmissione in alto a destra: la pulsantiera sta inviando la scelta al ricevitore wireless collegato al computer su cui è in esecuzione QuizXpress Live. Finché la spia rossa continua ad accendersi, la pulsantiera sta tentando di inviare la scelta. Quando lampeggia la spia verde in alto a sinistra, il segnale è stato elaborato correttamente. Se la trasmissione non è riuscita, il LED rosso lampeggia alcune volte.

### QuizXpress Device Programmer

Le pulsantiere QuizXpress sono abbinate a un solo ricevitore e ogni ricevitore ha un numero di serie univoco (quindi, se vuoi ordinare un ricevitore di riserva, indica il numero di serie). QuizXpress Device Programmer abbina una pulsantiera al ricevitore collegato e le assegna un numero. Lo trovi nel menu Start di Windows come ‘QuizXpress Device Programmer’ e, in QuizXpress Studio, sotto ‘Esterni’ nel gruppo ‘Strumenti’ della scheda HOME.

| ![](../assets/images/image350.webp){ width="287" loading=lazy } | ![](../assets/images/image351.webp){ width="288" loading=lazy } |
|---|---|

Per iniziare, collega il ricevitore al computer e scegli il tipo nell'elenco a discesa ‘Ricevitore’ (ad esempio ‘Ricevitore Pulsantiera Basic’, ‘Ricevitore Pulsantiera Plus’, ‘Ricevitore Buzzer Dome’ o ‘Ricevitore Torcia’). Inserisci l'intervallo di numeri da programmare e premi ‘Connetti’. Quando la connessione al ricevitore è riuscita compare un segno di spunta verde.

Il nome del pulsante che programma un dispositivo dipende dal tipo di ricevitore: ‘Imposta Pulsantiera’, ‘Imposta Buzzer’ o ‘Imposta Torch’.

### Pulsantiere e pulsantiera Master

Puoi programmare il numero (id) di una sola pulsantiera oppure, in modo semiautomatico, di un intero set (devi comunque premere i pulsanti «mano» e «B» su ogni pulsantiera). Per programmare una sola pulsantiera, inserisci il numero nel campo ‘Pulsantiera da associare’, fai clic su ‘Imposta Pulsantiera’ ed entro 4 secondi premi insieme i pulsanti «mano» e «B» della pulsantiera (vedi l'immagine a destra).

Quando imposti il numero di una pulsantiera, questa viene anche abbinata al ricevitore collegato.

Per abbinare la pulsantiera Master, fai clic su ‘Imposta Pulsantiera Quizmaster’ e premi contemporaneamente i pulsanti Power e Su della pulsantiera Master.

### Buzzer

Per programmare i Buzzer QuizXpress Dome, fai clic su ‘Imposta Buzzer’. La spia gialla del ricevitore si accende. Premi insieme il pulsante B e il pulsante grande, e tieni premuto il pulsante grande finché non lampeggia. Aspetta poi che la spia gialla si spenga e premi il buzzer. Il suo numero compare nel Device Programmer.

Per programmare i Buzzer QuizXpress Galaxy segui gli stessi passaggi, ma premi C e il pulsante grande, invece di B e il pulsante grande, finché il buzzer non lampeggia.

I buzzer emettono un suono proprio. Per sentire solo i suoni del computer, vedi ‘Disattiva il suono sui buzzer (hardware)’ nella [scheda Audio](../setup/configuring-sounds-the-sounds-tab-page.md) di Quiz Setup. Le luci dei Buzzer QuizXpress Galaxy e delle Torce si controllano dalla [scheda Galaxy](quizxpress-director/the-galaxy-tab.md) di QuizXpress Director.

### Torce

Per programmare le Torce QuizXpress, scegli ‘Ricevitore Torcia’, inserisci il numero nel campo ‘Torch da Impostare’ e fai clic su ‘Imposta Torch’.

### Colonnine buzzer Sparkle e tavolo da quiz Luminous

Le colonnine buzzer Sparkle e il tavolo da quiz Luminous usano lo stesso ricevitore dei Buzzer QuizXpress Dome.

Per programmare una colonnina buzzer Sparkle:

1. Spegni il buzzer.
2. Fai clic su ‘Imposta Buzzer’ nel Device Programmer.
3. Premi il pulsante del buzzer sullo Sparkle e riaccendi lo Sparkle.
4. Lo Sparkle lampeggia: è programmato con il numero indicato nel Device Programmer.

![](../assets/images/image352.webp){ width="106" loading=lazy }

Per programmare un tavolo da quiz Luminous:

1. Spegni il Luminous.
2. Fai clic su ‘Imposta Buzzer’ nel Device Programmer.
3. Premi il piccolo pulsante nero accanto al pulsante On/Off del Luminous e riaccendi il Luminous.
4. Il Luminous lampeggia: è programmato con il numero indicato nel Device Programmer.

## Usare le pulsantiere Fleetwood Reply Systems { #usare-i-keypad-fleetwood-reply-systems }

| ![](../assets/images/image353.webp){ width="193" loading=lazy } | Le pulsantiere Fleetwood Reply Mini hanno cinque pulsanti. Quando viene mostrata una domanda, premendo uno dei pulsanti si accende la spia di trasmissione nella parte superiore della pulsantiera: sta inviando la scelta al ricevitore wireless collegato al computer su cui è in esecuzione QuizXpress Live. Se la spia diventa rossa, la risposta non è stata ricevuta e il partecipante deve riprovare. Se diventa verde, il segnale è stato elaborato correttamente. |
|---|---|

## Usare i buzzer Sony

I buzzer Sony Buzz!™ esistono in due versioni: cablata e wireless. Hanno quattro pulsanti colorati, per le risposte a scelta multipla A (blu), B (arancione), C (verde) e D (giallo), e un grande pulsante rosso che può illuminarsi.

In QuizXpress Live le risposte a scelta multipla hanno gli stessi colori dei quattro pulsanti del buzzer.

| ![](../assets/images/image354.webp){ width="65" loading=lazy } | Quando QuizXpress Live mostra una domanda, si accendono i pulsanti rossi di tutti i buzzer (tranne quelli dei giocatori già eliminati): i buzzer sono in attesa di una risposta. |
|---|---|

In una domanda a scelta multipla, di tipo [Votazione](starting-a-quiz/the-quiz-screen-voting-everybody-answers.md) o [Dito più Veloce](starting-a-quiz/the-quiz-screen-voting-everybody-answers.md#fastest-finger), il giocatore risponde premendo uno dei pulsanti colorati. In una domanda aperta (che è sempre Dito più Veloce) deve premere il pulsante rosso.

In una domanda Dito più Veloce, la luce rossa del giocatore che ha premuto per primo inizia a lampeggiare. Se la domanda è aperta, il giocatore dice la risposta al Quizmaster, che la giudica. Se è a scelta multipla, il giocatore ha già risposto con uno dei pulsanti colorati: QuizXpress Live giudica la risposta e aggiunge o toglie i punti.

Se la risposta è sbagliata, il countdown continua. Il giocatore che ha sbagliato non può più rispondere a questa domanda, quindi il suo buzzer non si accende fino alla domanda successiva.
