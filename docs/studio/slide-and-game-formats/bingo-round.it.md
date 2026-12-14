# Round Bingo

Questo tipo di diapositiva avvia una normale partita di Bingo Numerico, Emoji Bingo, Music Bingo o Trivia Bingo. I giocatori giocano con l'app Smart Buzzer per dispositivi mobili oppure con cartelle stampate (vedi [Cartelle di Bingo cartacee](#cartelle-di-bingo-cartacee)).

![](../../assets/images/image99.webp){ width="518" loading=lazy }

Selezionando l'elemento delle palline del Bingo nella diapositiva, nella barra multifunzione compare la scheda contestuale Bingo, dove è possibile configurare i vari aspetti del nuovo gioco del bingo come descritto nella sezione [Proprietà del Bingo](../user-interface-overview/advanced-properties-grid.md#proprieta-del-bingo).

QuizXpress supporta i seguenti giochi di Bingo:

| ![](../../assets/images/image100.webp){ width="257" loading=lazy } | ![](../../assets/images/image101.webp){ width="259" loading=lazy } |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ![](../../assets/images/image102.webp){ width="257" loading=lazy }                                                                                       | ![](../../assets/images/image103.webp){ width="259" loading=lazy }                                                                                       |

## Creare un gioco di Bingo

È possibile creare un nuovo round bingo usando il Quiz Wizard oppure inserendo manualmente una diapositiva bingo dal selettore ‘Diapositive Quiz’ nella scheda INSERISCI della barra multifunzione.

![](../../assets/images/image104.webp){ width="604" loading=lazy }

Per un round di Bingo Numerico o Emoji Bingo è sufficiente creare quella singola diapositiva. Basta fare clic sulle palline del Bingo e poi selezionare ‘Bingo Numerico’ o ‘Emoji Bingo’.

![](../../assets/images/image105.webp){ width="190" loading=lazy }

Per un round di Trivia Bingo, invece, occorre creare anche le domande la cui risposta (che può essere un testo o un'immagine) comparirà nelle celle della cartella del bingo. Le domande devono essere inserite dopo la diapositiva Bingo e il round deve essere concluso con una diapositiva di *fine round*. Poiché ogni cartella ha 24 celle da riempire, servono almeno 24 domande. Creare più domande renderà le cartelle più casuali. Ad esempio, se si hanno solo 24 domande, ogni cartella avrà "Coverall" all'ultima domanda e tutti faranno Bingo. Se si creano più domande, come nel bingo normale, non tutte le risposte saranno presenti sulle cartelle.

I tipi di domande supportati in un round di Trivia Bingo sono le domande con input Numerico, Testuale o Lettera Iniziale e le domande aperte con una sola immagine (che produrrà una cella di bingo con immagine).

Per creare celle di testo sulla cartella del bingo, usare il modello di diapositiva ‘Domanda Aperta’:

![](../../assets/images/image106.webp){ loading=lazy }

E impostare la ‘Modalità Input’ su ‘Numerica’, ‘Lettera Iniziale’ o ‘Testuale’:

![](../../assets/images/image107.webp){ loading=lazy }

Si otterrà una cella di bingo con la risposta corretta impostata per la domanda. Usare ‘Numerica’ o ‘Testuale’ non fa molta differenza, ma con ‘Lettera Iniziale’ sulla cartella del bingo comparirà solo la prima lettera.

Per creare una cella della cartella del bingo con un'*immagine*, scegliere il layout seguente:

![](../../assets/images/image108.webp){ loading=lazy }

Selezionare l'elemento immagine e spuntare l’opzione ‘Nascosta’ nella sezione ‘Regola’ della barra multifunzione.

![](../../assets/images/image109.webp){ width="298" loading=lazy }

In questo modo l'immagine resterà nascosta durante la presentazione del quiz al pubblico e comparirà sulla cartella del Bingo come cella immagine (è possibile scegliere di mostrare l'immagine anche sul grande schermo durante un quiz, ma in tal caso la risposta sarà molto facile da trovare sulla cartella del Bingo!).

![](../../assets/images/image110.webp){ loading=lazy }

Il Quiz Wizard aiuta anche a creare rapidamente un round di Trivia Bingo o Bingo Musicale. Basta avviare il Quiz Wizard (scheda HOME, pulsante Quiz Wizard) e scegliere ‘Crea un nuovo Round’ e poi ‘Un Round Bingo’. È quindi possibile scegliere tra i quattro tipi di Bingo e indicare le proprie preferenze.

Quando si è terminata la creazione delle domande, è possibile visualizzare l'anteprima di una cartella (casuale) facendo clic con il pulsante destro del mouse sulla diapositiva del bingo e selezionando ‘Anteprima’ (oppure premendo F5).

Di seguito un esempio di anteprima di una cartella di Trivia Bingo:

![](../../assets/images/image111.webp){ loading=lazy }

Durante l'esecuzione del quiz, non appena viene presentata la diapositiva Bingo, il sistema crea un insieme di cartelle casuali e le distribuisce automaticamente ai giocatori.

Per il Trivia Bingo è disponibile un'opzione (nella scheda BINGO della barra multifunzione) per rendere casuale l'ordine delle diapositive del round di Bingo, in modo che compaiano in un ordine diverso ogni volta che si gioca il quiz:

![](../../assets/images/image112.webp){ width="158" loading=lazy }

È possibile personalizzare l'immagine mostrata al centro delle cartelle del Bingo nell'app mobile e usare un'immagine propria. A tale scopo, selezionare l'elemento Bingo nella diapositiva Bingo, aprire il riquadro delle proprietà avanzate (scheda VISTA, spuntare ‘Proprietà’), fare clic sulla proprietà ‘Immagine Centrale’ e quindi sul pulsante con i tre puntini per selezionare un file immagine:

![](../../assets/images/image113.webp){ loading=lazy }

Usare la propria immagine centrale per promuovere il proprio marchio tra i giocatori!

### Schemi di Bingo supportati

![](../../assets/images/image114.webp){ width="146" loading=lazy }

È possibile definire fino a cinque schemi successivi che portano al Bingo. Si possono selezionare tre schemi facendo clic sui pulsanti ‘Schema’ nelle sezioni ‘Primo Schema’, ‘Secondo Schema’ e ‘Terzo Schema’ della scheda BINGO nella barra multifunzione. Per definire un quarto e un quinto schema, è possibile farlo nel riquadro delle  Proprietà.

La selezione può avvenire tra 13 schemi predefiniti. È inoltre possibile definire schemi personalizzati.

All'apertura degli schemi, per quelli applicabili viene mostrata un'animazione (ad esempio, lo schema della linea orizzontale è valido per ogni linea orizzontale).

Durante un round Bingo, sia nel riproduttore dei quiz sia sul telefono cellulare viene mostrata un'animazione con lo schema corrente che dà Bingo.

È possibile creare propri schemi di bingo. Per farlo, scegliere lo schema personalizzato dalla barra multifunzione (ultima voce del selettore degli schemi), dopodiché compare l’editor degli schemi:

| ![](../../assets/images/image115.webp){ width="203" loading=lazy } | ![](../../assets/images/image116.webp){ width="205" loading=lazy } |
|---------------------------------------------------------------------------------|---------------------------------------------------------------------------------|
| Variante Schema 1                                                            | Variante Schema 2                                                            |

Lo schema si crea facendo clic sulle celle. Uno schema può avere più varianti che danno tutte un bingo valido (in modo analogo, ad esempio, a un Bingo con linea orizzontale, dove ogni linea orizzontale dà un Bingo). Nel riproduttore dei quiz e nell'app mobile le varianti vengono mostrate ai giocatori in un'animazione.

### Celle vuote per riga

Per attivare le celle vuote, aprire la vista delle proprietà in Studio (VISTA → Proprietà sulla barra multifunzione), selezionare la diapositiva Bingo e individuare la proprietà denominata ‘Celle Vuote per Riga’:

![](../../assets/images/image117.webp){ width="605" loading=lazy }

Questo valore indica il numero di celle vuote per riga sulla cartella. Può essere un valore compreso tra 0 e 4. Specificando un valore di 2, la cartella Bingo sul dispositivo mobile avrà questo aspetto:

![](../../assets/images/image118.webp){ width="128" loading=lazy }

Le celle vuote fungono da jolly nella valutazione di una dichiarazione di Bingo. Quindi, nella cartella di esempio a sinistra, segnando soltanto 30, 50 e 67 il giocatore potrebbe dichiarare un Bingo per una linea orizzontale. Quando si gioca con le celle vuote, occorre considerare quali schemi giocare. Ad esempio, giocare per una linea verticale potrebbe non essere una buona idea, poiché potrebbero esserci colonne con una sola cella da segnare. Inoltre, schemi più complessi, come una forma a rombo, potrebbero non essere mai raggiungibili con determinate cartelle.

### Opzioni avanzate

*Avanzamento Automatico* – quando questa opzione è attiva, il gioco prosegue automaticamente dopo una dichiarazione di Bingo. Quando non è attiva, il gioco attende che il Quizmaster proceda.

*Annunciatore Virtuale* – quando è attiva, i numeri estratti vengono pronunciati dal computer (dal sintetizzatore vocale predefinito di Windows).

**Usa una voce personalizzata per l'annunciatore del Bingo**

Quando si attiva l’opzione ‘Annunciatore Virtuale’, per impostazione predefinita per pronunciare i numeri viene usato il sintetizzatore vocale di Windows. È tuttavia possibile creare propri file vocali, ad esempio con l'aiuto di una celebrità locale. A tale scopo, creare nella cartella dei dati dell'applicazione QuizXpress (in Esplora risorse di Windows, digitare *%appdata%\quizxpress* nella barra di navigazione) una sottocartella denominata "bingo". In questa cartella, creare i file mp3 per ogni numero da pronunciare (ad es. 1.mp3, 2.mp3, 3.mp3, ecc.) e, facoltativamente, un file denominato "welcome.mp3" che verrà riprodotto all'avvio del gioco del Bingo. Il sistema riprodurrà questi file a ogni estrazione di una nuova pallina.

### Modalità Falso Bingo

![](../../assets/images/image119.webp){ width="604" loading=lazy }

È possibile indicare cosa deve accadere quando viene effettuata una dichiarazione di Bingo falsa. Le opzioni sono:

- ‘Continua a Giocare’ – il giocatore che ha effettuato una dichiarazione falsa può dichiarare un altro bingo per lo stesso schema.

- ‘Escludi dallo Schema’ – il giocatore che ha effettuato una dichiarazione falsa non può più dichiarare bingo per lo stesso schema. Il giocatore deve attendere che qualcun altro faccia un bingo valido e che il sistema passi allo schema successivo.

- ‘Escludi dal Round’ – il giocatore che ha effettuato una dichiarazione falsa non può più dichiarare bingo per il resto del round (che può essere l'intera partita se c'è un solo round di Bingo).

Nel riquadro delle proprietà sono disponibili due ulteriori impostazioni per le dichiarazioni di Bingo false:

‘Limite Falso Bingo sullo Schermo’ – il numero massimo di dichiarazioni di Bingo false per schema mostrate sullo schermo prima di passare alla modalità silenziosa (0 = nessun limite).

‘Gestione Falso Bingo’ – determina come vengono gestite le dichiarazioni di Bingo false: ‘Sullo schermo’ o ‘Silenzioso’. In modalità silenziosa, nel riproduttore dei quiz vengono mostrate solo le dichiarazioni di Bingo che risulteranno in un Bingo valido.

### Gestione Richieste

Esistono due opzioni per gestire una dichiarazione di Bingo:

![](../../assets/images/image120.webp){ width="605" loading=lazy }

‘Più Veloce’: viene gestito solo il primo giocatore che dichiara un Bingo; le altre persone che premono Bingo a loro volta vengono bloccate. Quando il Bingo è valido, viene giocato lo schema successivo. Ora tutti i giocatori possono giocare il nuovo schema.

‘Multipli’: vengono gestite tutte le dichiarazioni effettuate nei pochi secondi successivi alla dichiarazione del primo giocatore. Se c'è stata una dichiarazione di Bingo valida, lo schema passa a quello successivo dopo la gestione di tutte le dichiarazioni.

### Vincoli al salvataggio di un quiz

Esistono alcuni vincoli nella creazione di un round di Bingo. Ad esempio, è importante che non ci siano celle duplicate sulla cartella. Il sistema dispone di un controllo delle regole integrato che verifica il quiz prima del salvataggio:

![](../../assets/images/image121.webp){ width="475" loading=lazy }

Lo fa automaticamente per le domande di testo. Per le celle con immagine bisogna controllare personalmente; assicurarsi di non includere due domande con la stessa immagine.

## Giocare una partita di Bingo

Il riproduttore dei quiz si occupa di registrare le cartelle Bingo di tutti i giocatori e di ascoltare le dichiarazioni di Bingo provenienti dai giocatori. Di seguito sono riportati esempi dei diversi giochi di Bingo.

### Tipi di giochi di Bingo

![](../../assets/images/image122.webp){ width="424" loading=lazy }**Bingo Numerico**

Lo schermo mostra le ultime 9 palline estratte con il loro colore (che indica la sezione della cartella del Bingo) e l'ultima pallina estratta. Mostra quante palline restano da estrarre e lo schema corrente che porta al Bingo.

![](../../assets/images/image123.webp){ width="423" loading=lazy }**Emoji Bingo**

L'Emoji Bingo è sostanzialmente uguale al Bingo Numerico, solo che al posto di 75 numeri vengono usate le 75 emoji più comunemente utilizzate.

![](../../assets/images/image124.webp){ width="422" loading=lazy }**Trivia Bingo**

Quando si gioca a Trivia Bingo, le domande vengono mostrate sul grande schermo insieme allo schema corrente e al conto alla rovescia. La risposta, che sia un testo o un'immagine, deve essere trovata sulla cartella (se le domande sono più dei numeri sulla cartella, può darsi che la risposta \*non\* sia su una cartella).

**Music Bingo**

Il Music Bingo (o anche Video Bingo) è sostanzialmente uguale al Trivia Bingo. Sullo schermo vengono mostrate domande con frammenti musicali e le risposte (testi o immagini) sono sulla cartella del Bingo.

Il Quiz Wizard include un supporto specifico per il Music Bingo. Consente di selezionare una cartella con file mp3, a partire dalla quale il round di Bingo viene costruito automaticamente.

![](../../assets/images/image125.webp){ width="585" loading=lazy }

### Ingrandire la cartella

Su un telefono piccolo, il testo e le immagini di una cartella di Bingo possono essere difficili da leggere. I giocatori toccano due volte la casella centrale della cartella per passare alla modalità zoom, in cui possono spostarsi sulla cartella e ingrandirla. Toccando di nuovo la casella centrale si torna alla vista normale.

![Cartella di Bingo ingrandita nell'app Smart Buzzer](../../assets/images/bingo-mobile-zoom.webp){ width="300" loading=lazy }

!!! note
    In modalità zoom i giocatori non possono segnare le caselle: l'app non distingue un tocco per spostarsi da un tocco per segnare una casella. Per segnare le caselle tornano alla vista normale.

### Palline estratte sulla cartella

Nel Bingo Numerico, l'app mostra sopra la cartella le ultime palline estratte, così i giocatori possono controllare cosa è stato chiamato senza guardare il grande schermo.

![Palline estratte sopra la cartella di Bingo nell'app Smart Buzzer](../../assets/images/bingo-mobile-played-balls.webp){ width="300" loading=lazy }

### Dichiarare il Bingo

Quando un giocatore ha segnato abbastanza celle da completare uno schema, effettua la dichiarazione premendo il pulsante Bingo nell'app mobile. Il nome del giocatore compare così sullo schermo, con un conto alla rovescia di 3 secondi mentre il sistema convalida la dichiarazione. Non è necessario alcun controllo manuale.

![](../../assets/images/image126.webp){ loading=lazy }

Dopo la convalida, sul grande schermo e sul dispositivo mobile viene mostrato un pollice in su o un pollice in giù.

![](../../assets/images/image127.webp){ loading=lazy } ![](../../assets/images/image128.webp){ width="103" loading=lazy }

In caso di Bingo valido, il giocatore vince punti (se configurati) e il sistema passa allo schema successivo.

Quando non ci sono altri schemi da giocare, il round termina e il quiz prosegue dalla diapositiva di fine round (quando c'è un solo round e nessuna diapositiva di fine round, il quiz mostra la schermata finale dei punteggi).

La gestione di più dichiarazioni si presenta così:

![](../../assets/images/image129.webp){ loading=lazy }

Quando un giocatore si disconnette dal quiz o perde la connessione alla sessione, la cartella del Bingo e le celle segnate non vanno perse. Quando rientra nella partita, la cartella verrà presentata com'era al momento della disconnessione. Inoltre, se il riproduttore dei quiz dovesse bloccarsi, è possibile riavviare il quiz, ripristinare l'istantanea salvata e proseguire il round di Bingo.

### Vista in tempo reale delle cartelle

In QuizXpress Director, nella scheda ‘Giocatori / Squadre’, è presente un'opzione per visualizzare la cartella del Bingo attuale del giocatore selezionato. La cartella mostra anche quali celle sono già state giocate, contrassegnate in verde.

Per mostrare la cartella di un giocatore, selezionare il giocatore e premere il pulsante ‘Mostra Cartella Bingo’. In caso di contestazione, è quindi sempre possibile ricontrollare.

![](../../assets/images/image130.webp){ loading=lazy }

### Modificare gli schemi di Bingo durante una sessione di Bingo

In QuizXpress Director è ora possibile modificare gli schemi di un round di Bingo, insieme ad alcune altre impostazioni del Bingo, durante un quiz (prima dell'avvio del round). A tale scopo, fare doppio clic sulla diapositiva Bingo nella scheda ‘Domande’ per aprire le impostazioni di un round Bingo.

![](../../assets/images/image131.webp){ width="605" loading=lazy }

## Cartelle di Bingo cartacee

Non tutto il pubblico ha un telefono in mano. Puoi stampare le cartelle di Bingo direttamente dal tuo quiz e giocare un round di Bingo interamente su carta, senza telefoni né pulsantiere per quel round. Le cartelle cartacee funzionano per il Bingo Numerico, l'Emoji Bingo e il Trivia Bingo (compreso il Music Bingo).

!!! warning "Le cartelle sono salvate nel tuo quiz"
    Quando crei le cartelle cartacee, QuizXpress salva ogni cartella, con tutte le sue caselle e il suo numero, nel file del quiz, sulla diapositiva Bingo. Il PDF è solo una stampa di quelle cartelle. Quando un giocatore dichiara Bingo, il Director cerca il numero della cartella nel quiz in esecuzione. Le cartelle stampate funzionano quindi solo con il quiz in cui sono state create: **tieni insieme il file del quiz, il PDF e le cartelle stampate.** Vedi [Tenere insieme cartelle e quiz](#tenere-insieme-cartelle-e-quiz).

### Creare le cartelle cartacee

1. In Quiz Studio, fai clic destro sulle palline del Bingo nella diapositiva Bingo del round e scegli ‘Crea Cartelle Cartacee’.
2. Inserisci il ‘Nome del round’. Viene stampato su ogni cartella, così una pila si distingue sempre dalle cartelle di un altro round. QuizXpress ti avvisa se un altro round di Bingo del quiz ha già lo stesso nome.
3. Imposta il ‘Numero di carte’ e le ‘Schede per pagina’: 1, 2 o 4. Con 2 o 4 cartelle per pagina, sul foglio vengono stampate le linee di taglio.
4. In ‘Opzioni’, scegli il ‘Colore Griglia’ e il ‘Colore della cella’ adatti al tuo show, le ‘Celle Vuote per Riga’ e la ‘Dimensione Font’ delle risposte sulle cartelle del Trivia Bingo. L'anteprima nella finestra mostra una cartella di esempio mentre li modifichi.
5. Controlla il ‘File PDF di Destinazione’. QuizXpress propone un nome composto dal nome del quiz, dal nome del round e dal seriale delle cartelle, per esempio *Quiz al pub - Round Bingo 1 - 03.pdf*. Salvalo nella stessa cartella del quiz.
6. Fai clic su ‘OK’. QuizXpress crea le cartelle, scrive il PDF e lo apre, pronto da stampare.
7. **Salva il quiz.** Ora le cartelle fanno parte del quiz, ma finché non lo salvi esistono solo nel PDF.

Ogni cartella ha una propria disposizione casuale. Le celle vuote funzionano come sul telefono: contano come già segnate.

Quando un round ha cartelle cartacee, la sua diapositiva Bingo mostra un ventaglio di cartelle dietro le palline, così distingui a colpo d'occhio un round su carta da uno sul telefono. Il pannello delle proprietà della diapositiva Bingo mostra allora ‘Cartelle Cartacee’ (quante), ‘Seriale Cartelle’, ‘Intervallo Cartelle Stampate’ (per esempio 03-0001 ... 03-0050) e ‘Stato Cartelle Stampate’.

!!! note
    Senza una licenza Bingo puoi creare al massimo 4 cartelle cartacee, per provare.

### Numeri delle cartelle

Ogni cartella viene stampata con il nome del round e un proprio numero, per esempio 03-0042. La prima parte è il seriale delle cartelle del round, la seconda il numero della cartella. Ogni round di Bingo del quiz riceve un proprio seriale quando ne crei le cartelle, così le pile di cartelle di round diversi non possono mai mescolarsi. Un seriale non viene mai assegnato due volte nello stesso quiz, nemmeno dopo aver sostituito o reimpostato le cartelle di un round.

### Tenere insieme cartelle e quiz

Una cartella stampata è solo un numero e una griglia. Se ha un Bingo lo decide la copia di quella cartella salvata nel quiz. Il file del quiz, il PDF e la pila di cartelle stampate vanno quindi insieme, come una serratura e le sue chiavi:

- **Salva il quiz subito dopo aver creato le cartelle.** Se chiudi Studio senza salvare, le cartelle del PDF non sono salvate in nessun quiz e non potranno mai essere verificate.
- **Gioca lo show con il file del quiz in cui hai creato le cartelle**, o con una copia salvata dopo averle create. ‘Salva con nome’, la copia del file su un altro PC e [l'impacchettamento del quiz](../other-functionality/packing-and-unpacking-a-quiz.md) portano tutti con sé le cartelle. Una copia più vecchia, precedente alla creazione delle cartelle, non le conosce: il Director segnala ‘Scheda sconosciuta’.
- **Crea le cartelle in una sola copia del quiz.** Se crei le cartelle per lo stesso round in due copie di un quiz (per esempio sul tuo portatile e sul PC dello show), entrambe ricevono lo stesso seriale. I numeri sembrano uguali, ma le cartelle sono diverse, e una cartella di una copia viene verificata con la cartella sbagliata nell'altra. Crea le cartelle una volta sola, salva e porta quel file del quiz allo show.
- **Conserva il PDF insieme al quiz.** QuizXpress non può stampare le stesse cartelle una seconda volta: ‘Crea Cartelle Cartacee’ distribuisce sempre cartelle nuove. Il PDF è l'unico modo per ristampare una cartella persa o rovinata.
- **Non modificare un round di Trivia Bingo dopo averne stampato le cartelle.** Modificare, aggiungere o eliminare una domanda cambia le risposte che possono comparire su una cartella, e le cartelle stampate non corrispondono più al round. ‘Stato Cartelle Stampate’ indica allora ‘Round modificato dopo la stampa delle cartelle’, il controllo delle regole ti avvisa quando salvi e il Director mostra un avviso durante lo show. In quel caso crea nuove cartelle. Le scelte di impaginazione, come i colori e le celle vuote, non contano: non cambiano ciò che un giocatore segna.
- **Butta via le cartelle sostituite.** Dopo aver sostituito o reimpostato le cartelle di un round, la vecchia pila stampata non vale più nulla. Il Director rifiuta quelle cartelle come ‘Scheda sconosciuta’, quindi nessuno può vincere con esse, ma ai tavoli creano confusione.

### Stampare altre cartelle

Le cartelle stanno finendo durante la serata? Fai di nuovo clic destro sulle palline del Bingo e scegli ‘Crea Cartelle Cartacee’. Dato che il round ha già delle cartelle, QuizXpress ti chiede cosa fare:

- ‘Sì’ aggiunge cartelle allo stesso seriale. La numerazione prosegue dall'ultima cartella (03-0051, 03-0052, ...), così ogni cartella già distribuita resta valida. Il nuovo PDF contiene solo le nuove cartelle: dagli un nome tutto suo, altrimenti sovrascrive il PDF del primo lotto.
- ‘No’ sostituisce tutte le cartelle con un nuovo set in un nuovo seriale. Tutte le cartelle stampate prima non sono più valide.
- ‘Annulla’ non cambia nulla.

Poi salva di nuovo il quiz.

‘Reimposta Cartelle Cartacee’, nello stesso menu del clic destro, rimuove tutte le cartelle dal round. Il round si gioca allora di nuovo su telefoni e pulsantiere.

### Giocare un round cartaceo

Quando Quiz Show arriva a una diapositiva Bingo con cartelle cartacee, il round si gioca su carta: nessuna cartella viene inviata a telefoni o pulsantiere, e QuizXpress Director si apre con il pannello Bingo. Le palline vengono estratte e mostrate sul grande schermo come sempre, e il Director mostra le palline giocate. Se il riproduttore dei quiz si blocca, riavvia il quiz e ripristina dallo snapshot: le palline già giocate vengono ripristinate.

### Verificare una dichiarazione

Quando un giocatore dichiara Bingo, digita il numero stampato sulla sua cartella in ‘Scheda cartacea n.’ e fai clic su ‘Convalida scheda’. Puoi digitarlo come 03-0042, 03 0042, 030042 o 3-42; il solo numero della cartella (42) indica una cartella del round in corso.

Il Director mostra esattamente quella cartella, nei colori con cui è stata stampata e con tutte le palline estratte finora già segnate, più un chiaro ‘BINGO’ o ‘Nessun Bingo’. Finché è mostrata una cartella con un Bingo, l'estrazione è in pausa. Fai clic su ‘BINGO!’ per assegnarlo: il numero della cartella compare sul grande schermo, come il nome di un giocatore in una dichiarazione dal telefono, e il round passa allo schema successivo.

Se la cartella appartiene a un altro round di Bingo, il Director ti dice a quale invece di verificarla con le cartelle sbagliate. Un numero che non appartiene a nessun round del quiz (‘Scheda sconosciuta’) di solito è una cartella di un vecchio set che è stato sostituito, o una cartella creata in un'altra copia del quiz.

‘Vicine al Bingo’ mostra quante cartelle hanno un Bingo, o sono a una o due caselle da un Bingo. Fai clic per vedere quelle cartelle e fai clic su una cartella per verificarla: utile per sapere quali tavoli tenere d'occhio, o per trovare un vincitore che non se n'è ancora accorto.

Con più di uno schema, ‘Schema successivo’ fa avanzare il round a mano, e ‘Sospendi avanzamento automatico’ ferma l'estrazione automatica finché non la riprendi.
