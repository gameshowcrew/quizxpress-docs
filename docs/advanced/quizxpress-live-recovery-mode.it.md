# Modalità di ripristino di QuizXpress Live

Per evitare la perdita di dati o di dover riavviare il quiz in caso di guasto del sistema, QuizXpress Live dispone di un meccanismo di ripristino integrato. Dopo ogni domanda completata, il sistema salva su disco l'intero stato interno in un file di snapshot, inclusi punteggi, dati di assegnazione dei buzzer, domanda corrente e così via.

Il file di snapshot viene rimosso se l'applicazione termina *normalmente*. Se il sistema termina *in modo anomalo* per qualsiasi motivo, il file rimane e viene rilevato al successivo avvio di QuizXpress Live. Verrà quindi posta una domanda:

![Finestra di ripristino dello snapshot](../assets/images/snapshot-recovery-dialog.webp){ width="410" loading=lazy }

Rispondendo ‘Yes’, il sistema ricarica lo snapshot ed è possibile riprendere da dove ci si era interrotti. Rispondendo ‘No’, il sistema si avvia normalmente e lo snapshot viene eliminato. ‘Cancel’ chiude QuizXpress Live e conserva lo snapshot, così è possibile decidere in seguito. Se il quiz utilizza pulsantiere mobili, la domanda mostra anche il PIN e il server della sessione che verrà ripresa. Qualunque cosa accada, quindi, non occorre disturbare il pubblico rigiocando una parte del quiz.

!!! note

    questa modalità di ripristino non è attiva quando si avvia il quiz da QuizXpress Studio in modalità test. Quando si presenta il quiz a un pubblico reale, si consiglia quindi di avviarlo facendo doppio clic sul file .qx, avviando Quiz Show.exe e selezionando manualmente un file, oppure avviando il quiz con ‘Run Production’ da QuizXpress Studio.

## Continuare su un altro computer con una chiavetta USB

Lo snapshot è salvato sul computer che esegue il quiz, il che non aiuta se è proprio quel computer a guastarsi. QuizXpress Live può quindi conservare una copia dello snapshot anche su una chiavetta USB. In caso di guasto, si sposta la chiavetta su un secondo computer e si continua il quiz da lì, con i punteggi così com'erano.

### Preparare la chiavetta USB

1. Creare una cartella denominata ‘QuizXpress’ nella directory principale di una chiavetta USB (ad esempio ‘E:\QuizXpress’).
2. Inserire la chiavetta nel computer che esegue il quiz e lasciarla inserita durante lo spettacolo.

È tutto: non c'è alcuna impostazione da attivare. Ogni volta che QuizXpress Live salva uno snapshot, lo copia anche in questa cartella. È possibile inserire la chiavetta anche a quiz in corso; la copia viene allora creata alla domanda successiva. Per verificare che funzioni, controllare la cartella dopo la prima domanda: deve contenere un file con il nome del quiz che termina con ‘.qxsnapshot’.

!!! note
    Utilizzare una normale chiavetta USB. Windows considera di solito i dischi rigidi e gli SSD esterni come unità fisse, e QuizXpress Live le ignora. Inserire una sola chiavetta con una cartella ‘QuizXpress’.

### Preparare il secondo computer

Da fare prima dell'evento:

- Installare la stessa versione di QuizXpress e assicurarsi che sia [attivata](../installation/licensing.md).
- Copiarvi il file del quiz. Deve essere una copia esatta con **esattamente lo stesso nome di file**, perché lo snapshot viene cercato in base al nome del quiz. Se il quiz utilizza suoni o video collegati, copiare anche quelli, oppure utilizzare un [quiz compresso](../studio/other-functionality/packing-and-unpacking-a-quiz.md) su entrambi i computer.
- Trasferire le impostazioni con i pulsanti Export e Import in [QuizXpress Setup](../setup/index.md).

Sulla chiavetta USB viene copiato solo lo snapshot, non il quiz stesso. Naturalmente è possibile mettere una copia del quiz sulla stessa chiavetta.

### Quando il computer si guasta

1. Estrarre la chiavetta USB dal computer guasto e inserirla nel secondo computer. Se si utilizzano buzzer o pulsantiere con un ricevitore, spostare anche il ricevitore.
2. Avviare il quiz sul secondo computer facendo doppio clic sul file .qx o con ‘Run Production’ in QuizXpress Studio.
3. QuizXpress Live trova lo snapshot sulla chiavetta e chiede se si desidera riprendere la sessione precedente. Rispondere ‘Yes’.

Il quiz riprende dalla domanda in cui si era interrotto. Lasciare inserita la chiavetta: ora è il secondo computer a tenervi aggiornato lo snapshot.

!!! warning
    Non rispondere ‘No’ per errore: lo snapshot verrebbe eliminato dalla chiavetta USB.

### Giocatori con pulsantiere mobili

I giocatori con telefono o tablet non devono fare nulla. Il secondo computer continua la stessa sessione sul server: il PIN resta lo stesso, i telefoni restano connessi e ognuno mantiene il proprio punteggio. Perché funzioni:

- Il secondo computer deve essere connesso a Internet, con le pulsantiere mobili abilitate e il server Wi-Fi locale disattivato in QuizXpress Setup. L'indirizzo del server e l'intervallo dei numeri di dispositivo vengono ripresi dallo snapshot.
- La licenza sul secondo computer deve consentire lo stesso numero di pulsantiere mobili.
- Il quiz deve essere stato avviato da meno di quattro ore.
- Lasciare chiuso il quiz sul computer guasto. Se vi si riprende la vecchia sessione, quel computer la sottrae al secondo.

!!! note
    Con il server Wi-Fi locale la sessione va persa insieme al computer su cui era in esecuzione, quindi i giocatori devono partecipare di nuovo. Lo stesso accade se una delle condizioni precedenti non è soddisfatta: il quiz riceve allora un nuovo PIN. I punteggi appartengono ai numeri delle pulsantiere, che vengono riassegnati nell'ordine in cui i giocatori partecipano, quindi un giocatore può ritrovarsi con il punteggio di qualcun altro. Prima di far partecipare i giocatori, aprire la [scheda Giocatori / Squadre](../live/quizxpress-director/the-teams-view.md) in QuizXpress Director e fotografare i nomi e i punteggi. In seguito, correggere i punteggi dove necessario con ‘Modifica Punteggi’.

Le pulsantiere e i buzzer fisici mantengono il proprio numero, quindi i loro punteggi sono sempre corretti.

### Dopo lo spettacolo

Quando il quiz termina normalmente, lo snapshot viene rimosso anche dalla chiavetta USB. Il computer guasto può avere ancora il proprio snapshot: se al successivo avvio di questo quiz chiede di riprendere la vecchia sessione, rispondere ‘No’. Gli snapshot sul computer scadono dopo quattro giorni. Uno snapshot su una chiavetta USB non scade, quindi eliminare i vecchi file ‘.qxsnapshot’ dalla chiavetta prima dell'evento successivo.
