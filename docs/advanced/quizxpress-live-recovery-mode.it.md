# Modalità di ripristino di QuizXpress Live

Per evitare la perdita di dati o di dover riavviare il quiz in caso di guasto del sistema, QuizXpress Live dispone di un meccanismo di ripristino integrato. Dopo ogni domanda completata, il sistema salva su disco l'intero stato interno in un file di snapshot, inclusi punteggi, dati di assegnazione dei buzzer, domanda corrente e così via.

Il file di snapshot viene rimosso se l'applicazione termina *normalmente*. Se il sistema termina *in modo anomalo* per qualsiasi motivo, il file rimane e viene rilevato al successivo avvio di QuizXpress Live. Verrà quindi posta una domanda:

![Finestra di ripristino dello snapshot](../assets/images/snapshot-recovery-dialog.webp){ width="410" loading=lazy }

Se rispondi ‘Sì’, il sistema ricarica lo snapshot e puoi riprendere da dove ti eri interrotto. Se rispondi ‘No’, il sistema si avvia normalmente e lo snapshot viene eliminato. ‘Annulla’ chiude QuizXpress Live e conserva lo snapshot, così puoi decidere in seguito. Se il quiz usa pulsantiere mobili, la domanda mostra anche il PIN e il server della sessione che verrà ripresa. Qualunque cosa accada, quindi, non occorre disturbare il pubblico rigiocando una parte del quiz.

!!! note
    La modalità di ripristino non è attiva quando provi il quiz da QuizXpress Studio (‘Test’ o ‘Test da Domanda Attuale’): un test non scrive alcuno snapshot. Davanti a un pubblico reale, avvia il quiz con ‘Avvia Produzione’ in QuizXpress Studio, con un doppio clic sul file .qx, oppure avviando QuizXpress Live e selezionando il file.

## Senza la domanda { #without-the-question }

Due [opzioni della riga di comando](../live/command-line-options.md) cambiano questo comportamento:

- `-nosnapshot` non scrive lo snapshot e non ne cerca uno, quindi la domanda non compare mai.
- `-suppressdialogs` non pone la domanda e avvia il quiz dall'inizio.

Anche uno skin personalizzato può rispondere al posto tuo, con l'impostazione `load-snapshot` del suo elemento `behaviour`: `Prompt` pone la domanda (impostazione predefinita), `Restore` riprende sempre dallo snapshot e `Discard` parte sempre dall'inizio ed elimina lo snapshot. Ad esempio:

```xml
<behaviour load-snapshot="Restore" />
```

Per creare uno skin personalizzato, vedi [Skinning](skinning/index.md).

## Continuare su un altro computer con una chiavetta USB

Lo snapshot è salvato sul computer che esegue il quiz, e questo non aiuta se è proprio quel computer a guastarsi. QuizXpress Live può quindi conservare una copia dello snapshot anche su una chiavetta USB. In caso di guasto, sposti la chiavetta su un secondo computer e continui il quiz da lì, con i punteggi così com'erano.

### Preparare la chiavetta USB

1. Crea una cartella chiamata ‘QuizXpress’ nella cartella principale di una chiavetta USB (ad esempio ‘E:\QuizXpress’).
2. Inserisci la chiavetta nel computer che esegue il quiz e lasciala inserita per tutto lo spettacolo.

È tutto: non c'è nessuna impostazione da attivare. Ogni volta che QuizXpress Live salva uno snapshot, lo copia anche in questa cartella. Puoi inserire la chiavetta anche a quiz in corso: la copia viene creata alla domanda successiva. Per verificare che funzioni, controlla la cartella dopo la prima domanda: deve contenere un file con il nome del quiz che termina con ‘.qxsnapshot’.

!!! note
    Usa una normale chiavetta USB. Di solito Windows considera i dischi rigidi e gli SSD esterni come unità fisse, e QuizXpress Live li ignora. Inserisci una sola chiavetta con una cartella ‘QuizXpress’.

### Preparare il secondo computer

Da fare prima dell'evento:

- Installa la stessa versione di QuizXpress e assicurati che sia [attivata](../installation/licensing.md).
- Copia il file del quiz. Deve essere una copia esatta, con **esattamente lo stesso nome di file**, perché lo snapshot viene cercato in base al nome del quiz. Se il quiz usa suoni o video collegati, copia anche quelli, oppure usa un [quiz impacchettato](../studio/other-functionality/packing-and-unpacking-a-quiz.md) su entrambi i computer.
- Trasferisci le impostazioni con i pulsanti ‘Esporta’ e ‘Importa’ di [Quiz Setup](../setup/index.md).

Sulla chiavetta USB viene copiato solo lo snapshot, non il quiz. Naturalmente puoi mettere una copia del quiz sulla stessa chiavetta.

### Quando il computer si guasta

1. Estrai la chiavetta USB dal computer guasto e inseriscila nel secondo computer. Se usi buzzer o pulsantiere con un ricevitore, sposta anche il ricevitore.
2. Avvia il quiz sul secondo computer facendo doppio clic sul file .qx o con ‘Avvia Produzione’ in QuizXpress Studio.
3. QuizXpress Live trova lo snapshot sulla chiavetta e ti chiede se vuoi riprendere la sessione precedente. Rispondi ‘Sì’.

Il quiz riprende dalla domanda in cui si era interrotto. Lascia inserita la chiavetta: ora è il secondo computer a tenervi aggiornato lo snapshot.

!!! warning
    Non rispondere ‘No’ per errore: lo snapshot verrebbe eliminato dalla chiavetta USB.

### Giocatori con pulsantiere mobili

I giocatori con telefono o tablet non devono fare nulla. Il secondo computer continua la stessa sessione sul server: il PIN resta lo stesso, i telefoni restano connessi e ognuno mantiene il proprio punteggio. Perché funzioni:

- Il secondo computer deve essere connesso a Internet, con le pulsantiere mobili abilitate e il server Wi-Fi locale disattivato in QuizXpress Setup. L'indirizzo del server e l'intervallo dei numeri di dispositivo vengono ripresi dallo snapshot.
- La licenza del secondo computer deve consentire lo stesso numero di pulsantiere mobili.
- Il quiz deve essere stato avviato da meno di quattro ore.
- Lascia chiuso il quiz sul computer guasto. Se lì riprendi la vecchia sessione, quel computer la sottrae al secondo.

!!! note
    Con il server Wi-Fi locale la sessione va persa insieme al computer su cui era in esecuzione, quindi i giocatori devono partecipare di nuovo. Lo stesso accade se una delle condizioni precedenti non è soddisfatta: il quiz riceve allora un nuovo PIN. I punteggi appartengono ai numeri delle pulsantiere, che vengono riassegnati nell'ordine in cui i giocatori partecipano, quindi un giocatore può ritrovarsi con il punteggio di qualcun altro. Prima di far partecipare i giocatori, apri la [scheda Giocatori / Squadre](../live/quizxpress-director/the-teams-view.md) in QuizXpress Director e fotografa i nomi e i punteggi. Poi correggi i punteggi dove serve con ‘Modifica Punteggi’.

Le pulsantiere e i buzzer fisici mantengono il proprio numero, quindi i loro punteggi sono sempre corretti.

### Dopo lo spettacolo

Quando il quiz termina normalmente, lo snapshot viene rimosso anche dalla chiavetta USB. Il computer guasto può avere ancora il proprio snapshot: se al successivo avvio di questo quiz ti chiede di riprendere la vecchia sessione, rispondi ‘No’. Gli snapshot sul computer scadono dopo quattro giorni. Uno snapshot su una chiavetta USB non scade, quindi elimina i vecchi file ‘.qxsnapshot’ dalla chiavetta prima dell'evento successivo.
