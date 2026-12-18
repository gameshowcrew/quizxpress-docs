# Utilizzo delle App Mobili QuizXpress

QuizXpress Mobile ha due app, entrambe disponibili per Android e iOS:

- **QuizXpress Smart Buzzer**, l'app per i giocatori. Prima del quiz, invita i giocatori a installare l'app gratuita dallo store del proprio telefono: basta cercare *QuizXpress Smart Buzzer*, installarla e si è pronti a giocare.
- **QuizXpress Director**, l'app per il Quizmaster. Con questa app controlli il quiz (mostri la domanda successiva, sveli la risposta, mostri i punteggi intermedi o i grafici), gestisci le squadre (cambi i punteggi o i nomi), avvii i Moduli Gioco, riproduci suoni con un Sound Pad e molto altro.

![](../../assets/images/image366.webp){ width="226" loading=lazy }

## QuizXpress Smart Buzzer App { #app-quizxpress-smart-buzzer }

All'avvio dell'app, i giocatori inseriscono il proprio nome e scelgono come partecipare al quiz:

![](../../assets/images/image367.webp){ width="226" loading=lazy }

- ‘Accedi con PIN’: per un quiz via Internet. I giocatori inseriscono il PIN che Quiz Show mostra sullo schermo.
- ‘Accedi con WiFi locale’: per un quiz su una rete Wi-Fi locale (vedi [Modalità Wi-Fi autonoma](setting-up-the-system.md#stand-alone-wi-fi-mode)). Il pulsante si attiva quando il telefono trova il quiz in corso sulla rete Wi-Fi a cui è connesso.
- ‘Accedi con QR’: i giocatori inquadrano il codice QR mostrato sullo schermo. Per mostrarlo, premi il tasto Q in Quiz Show oppure ‘Mostra Codice QR’ in QuizXpress Director.

Una volta entrati, i giocatori vedono l'immagine di benvenuto della tua personalizzazione (vedi [Personalizzare il marchio dell'app mobile](../../setup/setting-up-mobile-keypad-support.md#personalizzare-il-marchio-dellapp-mobile)).

Se in Quiz Setup hai impostato una cartella Jingles, i giocatori vedono l'elenco di tutti i suoni che contiene e ognuno sceglie un jingle. Quiz Show lo riproduce:

- con i punti bonus: il jingle del giocatore che per primo ha dato la risposta corretta, quando compare la schermata dei punti bonus;
- in una domanda Dito più Veloce: il jingle del giocatore che ha premuto per primo, mentre il suo nome compare sullo schermo;
- con i punteggi intermedi: il jingle del primo in classifica, quando viene mostrata la classifica.

!!! note
    Come Quizmaster, puoi far scegliere un jingle a un giocatore in qualsiasi momento con ‘Seleziona Jingle’ nella scheda Mobile di QuizXpress Director.

### Tipi di domanda { #question-types }

L'app Smart Buzzer supporta vari tipi di domanda:

| ![](../../assets/images/image368.webp){ width="100" style="min-width:100px" loading=lazy }                                                                                               | ![](../../assets/images/image369.webp){ width="100" style="min-width:100px" loading=lazy }            | ![](../../assets/images/image370.webp){ width="100" style="min-width:100px" loading=lazy }           | ![](../../assets/images/image371.webp){ width="100" style="min-width:100px" loading=lazy }              | ![](../../assets/images/image372.webp){ width="100" style="min-width:100px" loading=lazy }        |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| *Dito più Veloce* | *Scelta multipla / Ordinata / Risposta multipla / Eliminatoria* | *Lettera Iniziale* | *Testuale* | *Numerica* |
| ![](../../assets/images/image373.webp){ width="100" style="min-width:100px" loading=lazy } | ![](../../assets/images/image374.webp){ width="100" style="min-width:100px" loading=lazy } | ![](../../assets/images/image375.webp){ width="100" style="min-width:100px" loading=lazy } | ![](../../assets/images/image376.webp){ width="100" style="min-width:100px" loading=lazy } | ![](../../assets/images/image377.webp){ width="100" style="min-width:100px" loading=lazy } |
| *Scelta multipla con immagine* | *Scelta multipla con effetto immagine* | *Dito più Veloce con immagine* | *Scelta multipla con immagini / Ordinata / Risposta multipla* | *Numerica / Lettera Iniziale con immagine* |

La schermata ‘Lettera Iniziale’ mostra gli elementi di una domanda:

- In alto a sinistra, il numero della pulsantiera del giocatore con sotto il PIN del quiz e, accanto, l'immagine del profilo.
- In alto a destra, il nome del giocatore.
- La barra superiore, con il numero della domanda (ad esempio la 2 di 20), un podio con i punti in palio (il valore è approssimativo; se i punti diminuiscono nel tempo, il numero scende) e un timer con i secondi rimasti, che lampeggia negli ultimi 5 secondi.
- Sotto, la griglia di lettere per rispondere.

L'app permette di giocare anche a Bingo: Bingo normale e Trivia Bingo con la versione 1.6 dell'app o successive, schemi di Bingo personalizzati con la versione 1.8 o successive. Vedi [Round Bingo](../../studio/slide-and-game-formats/bingo-round.md).

### Riscontro e punteggi { #feedback-and-scores }

Dopo ogni domanda, l'app Smart Buzzer indica se il giocatore ha risposto correttamente o no e se ha vinto punti bonus:

| ![](../../assets/images/image378.webp){ width="100" style="min-width:100px" loading=lazy } | ![](../../assets/images/image379.webp){ width="100" style="min-width:100px" loading=lazy } | ![](../../assets/images/image380.webp){ width="100" style="min-width:100px" loading=lazy } | ![](../../assets/images/image381.webp){ width="100" style="min-width:100px" loading=lazy } | ![](../../assets/images/image382.webp){ width="100" style="min-width:100px" loading=lazy } |
|--------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| *Risposta Corretta* | *Risposta Errata* | *Iniziale Errata* | *Animazione Punti bonus* | *Punti bonus vinti* |

In una domanda Dito più Veloce con un numero limitato di tentativi, il telefono di chi li ha esauriti diventa grigio dopo l'ultima risposta sbagliata. Quando nessuno può più prenotarsi, la domanda finisce anche sui telefoni.

I punteggi compaiono anche sul telefono. Quelli finali vengono mostrati in due o tre fasi: prima un annuncio, poi la posizione nella top 3 (per chi ne fa parte) e infine il proprio punteggio e la propria posizione.

| ![](../../assets/images/image383.webp){ width="100" style="min-width:100px" loading=lazy } | ![](../../assets/images/image384.webp){ width="100" style="min-width:100px" loading=lazy } | ![](../../assets/images/image385.webp){ width="100" style="min-width:100px" loading=lazy } | ![](../../assets/images/image386.webp){ width="100" style="min-width:100px" loading=lazy } |
|--------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| *Punteggi intermedi* | *Annuncio dei Punteggi finali* | *Punteggio finale individuale top 3* | *Punteggio individuale, posizione e top 3* |

### App o pulsantiera web { #app-or-web-keypad }

I giocatori hanno bisogno dell'app per giocare su Wi-Fi locale, e solo con l'app possono scegliere un jingle. Per un quiz via Internet, la pulsantiera web su buzzerpad funziona altrettanto bene, senza installare nulla (vedi [Utilizzo della Pulsantiera Mobile web based](using-the-web-based-mobile-keypad.md)). Chiedi a chi usa l'app di installare l'ultima versione dallo store.

## Promozioni

Sia l'app Smart Buzzer sia la pulsantiera web possono mostrare immagini ‘promozionali’ durante il quiz o in una pausa. Le invii dalla scheda Media Player di QuizXpress Director (vedi [La scheda Media Player](../quizxpress-director/the-media-player-tab.md)). Aggiungi prima l'immagine all'elenco dei file multimediali, poi selezionala e fai clic su ‘Mostra su Mobile’ nella barra degli strumenti.

![](../../assets/images/image387.webp){ width="526" loading=lazy }

## Pollice Su/Pollice Giù { #thumbs-upthumbs-down }

In questa modalità i giocatori guadagnano punti extra giudicando la risposta data a voce da un altro giocatore a una domanda aperta. È pensata per le situazioni in cui puoi parlare direttamente con i giocatori (quindi non per un quiz in streaming). Funziona così:

1. Viene presentata una domanda Dito più Veloce. Su tutti i telefoni compare un buzzer.
2. Un giocatore pensa di sapere la risposta e si prenota; tutti gli altri vengono bloccati.
3. Nella schermata di Director o nell'app QuizXpress Director compare una finestra di giudizio con i pulsanti *Pollice Giù/Sondaggio/Pollice Su*.

    ![](../../assets/images/image388.webp){ width="226" loading=lazy }

4. Ascolti la risposta del giocatore. Puoi giudicarla subito, oppure toccare *Sondaggio* per far votare agli altri giocatori se *secondo loro* la risposta è giusta.
5. Sui telefoni degli altri giocatori compare per 10 secondi un sondaggio Pollice Su/Giù (sulla pulsantiera web con i pulsanti ‘Sì’ e ‘No’). I giocatori votano oppure si astengono, e in questo caso non possono perdere punti.

    ![](../../assets/images/image389.webp){ width="226" loading=lazy }

6. Giudichi la risposta corretta o errata. Il giocatore che si è prenotato vince o perde punti (a seconda delle impostazioni della domanda). Gli altri vincono o perdono il 50% dei punti della domanda, a seconda che abbiano giudicato bene o male la risposta.

Così tutti restano coinvolti in un round Dito più Veloce: non solo il più veloce, ma tutti possono vincere punti.

<a id="remote-control-app-mobile-director"></a>

## QuizXpress Director App { #app-telecomando-mobile-director }

Per controllare il quiz dal tablet o dal telefono, usa l'app QuizXpress Director per iOS e Android. Quando la avvii, vedi questa schermata:

![](../../assets/images/director-app-start.webp){ width="226" loading=lazy }

### Registrare il computer { #registering-your-computer }

Ogni computer da controllare si registra una sola volta:

1. Nell'app, tocca il pulsante ‘+’ in basso a destra. Si apre uno scanner di codici QR.
2. Scansiona il codice QR del computer. Lo trovi in Quiz Setup, nella scheda Mobile, in ‘Controller Mobile Quizmaster’ (vedi [Sezione Controller Mobile Quizmaster](../../setup/setting-up-mobile-keypad-support.md#sezione-controller-mobile-quizmaster)) e, mentre il quiz è in corso, in QuizXpress Director con ‘Abbina App Director’ nella scheda Mobile.
3. Il computer compare nell'elenco dell'app con il suo ‘Nome Postazione’ di Quiz Setup (per impostazione predefinita, il nome del computer).

‘Nuovo Codice’ in Quiz Setup sostituisce il codice QR. Tutte le app registrate con il vecchio codice devono allora scansionare quello nuovo.

Dopo aver avviato un quiz, tocca il computer nell'elenco: l'app si connette alla sessione del quiz.

!!! note
    Il server selezionato nell'app deve essere lo stesso selezionato in Quiz Setup. Tocca il pulsante del menu ![](../../assets/images/image390.webp){ .inline-icon width="23" } in alto a sinistra nell'app, tocca ‘Settings’ e controlla ‘Mobile server to connect to’. Per scegliere il server (o il Wi-Fi locale) in Quiz Setup, vedi [Scegliere il server](setting-up-the-system.md#choosing-the-server).

| Mobile server to connect to | Server in Quiz Setup |
|---|---|
| Central US | https://www.buzzerpad.com |
| Western Europe | https://www.buzzerpad.eu |
| Central Australia | https://www.buzzerpad.au |
| Local Wi-Fi | Wi-Fi Locale (senza server) |

### Le schede dell'app { #the-tabs-of-the-app }

Una volta connessa al quiz in corso, l'app QuizXpress Director ha 5 schede:

| ![](../../assets/images/image391.webp){ width="100" style="min-width:100px" loading=lazy } | ![](../../assets/images/image392.webp){ width="100" style="min-width:100px" loading=lazy } | ![](../../assets/images/image393.webp){ width="100" style="min-width:100px" loading=lazy } | ![](../../assets/images/image394.webp){ width="100" style="min-width:100px" loading=lazy } | ![](../../assets/images/image395.webp){ width="100" style="min-width:100px" loading=lazy } |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------|---------------------------------------------------------------------------------|---------------------------------------------------------------------------------|---------------------------------------------------------------------------------|
| Controlli | Avvia/arresta e controlla i Moduli Gioco | Naviga tra le domande del quiz | Panoramica di giocatori e punteggi | Sound Pad per riprodurre effetti sonori casuali |

### Controlli { #remote-control }

La scheda Controlli permette di gestire il quiz. Contiene questi pulsanti:

- **Classifica**: mostra la classifica attuale. All'inizio compaiono i primi 22; Su e Giù scorrono i punteggi. I pulsanti E, R e T mostrano le schermate dei punteggi estese (vedi [Schermate di controllo dei punteggi](../starting-a-quiz/the-leaderboard.md#schermate-di-controllo-dei-punteggi)).
- **Griglia Risposte**: mostra una griglia che indica, per ogni giocatore, se ha risposto correttamente, se ha sbagliato o se non ha risposto alla domanda a scelta multipla attuale.
- **Grafico**: mostra un grafico con il numero di voti per ogni risposta.
- **Punteggi Round**: mostra i punteggi del round in corso.
- **Vincitori Round**: mostra il vincitore di ogni round.
- **Pausa**: mette in pausa o riprende il countdown.
- **Arresta**: conclude la domanda attuale quando il countdown è in pausa.
- **Su/Giù**: scorre la classifica quando ci sono più di 22 giocatori.
- **Prossimo**: passa alla diapositiva successiva, al passaggio successivo di un Modulo Gioco o alla successiva azione di fine domanda (vedi [Azioni di fine domanda](../../setup/end-of-question-actions.md)).
- **Corretta/Errata**: giudica la risposta data a voce a una domanda Dito più Veloce.
- **Volume**: cambia il volume di riproduzione di Quiz Show.

!!! note
    I pulsanti E, R e T e il controllo del volume sono disponibili nell'app per Android.

Quando connetti l'app a Quiz Center, puoi filtrare l'elenco dei quiz.

### Moduli { #minigames }

La scheda Moduli avvia al volo i Moduli Gioco. Seleziona un Modulo Gioco e premi il pulsante. Avanza nel gioco con il tasto freccia.

### Domande { #questions }

La scheda Domande mostra tutte le domande con le risposte corrette, le note e una miniatura della diapositiva. La domanda attuale è evidenziata in giallo, con l'etichetta ‘Attuale’; le diapositive già svolte hanno il numero in grigio. Per una diapositiva Trivia Feud, l'app mostra anche le risposte del sondaggio.

La barra in basso contiene questi pulsanti:

- **Pausa**: mette in pausa e riprende il countdown.
- **Arresta**: conclude una domanda quando il countdown è in pausa.
- **Grafico**: mostra un grafico delle risposte della domanda attuale.
- **Classifica**: mostra i punteggi intermedi attuali.
- **Espandi**: passa dai dettagli della domanda attuale all'elenco di tutte le domande e viceversa.
- **Freccia**: passa alla diapositiva successiva.

Dopo ogni domanda a cui rispondono tutti, l'app mostra il numero di giocatori che hanno risposto correttamente (verde), che non hanno risposto (viola chiaro) e che hanno sbagliato (rosso).

![](../../assets/images/image396.webp){ width="226" loading=lazy }

### Giocatori { #players }

La scheda Giocatori mostra tutti i giocatori e i loro punteggi. Con i pulsanti in alto puoi:

- Aggiornare la pagina.
- Modificare un giocatore: nome, punteggio, numero della pulsantiera (se è una pulsantiera fisica).
- Aggiungere un giocatore: nome, punteggio, numero della pulsantiera (se è una pulsantiera fisica).
- Disabilitare un giocatore.
- Eliminare un giocatore.

### Sound Pad { #sound-pad }

La scheda Sound Pad riproduce fino a 12 effetti sonori diversi in Quiz Show. Gli effetti sonori si trovano in una cartella che imposti in Quiz Setup (vedi [Configurare i suoni – la scheda Audio](../../setup/configuring-sounds-the-sounds-tab-page.md)).
