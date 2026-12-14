# Configurare l'hardware – la scheda Buzzers

QuizXpress è progettato per funzionare con diversi tipi di dispositivi di input. Di seguito è riportata una descrizione dei dispositivi che possono essere configurati nella scheda «Buzzers» di Quiz Setup.

È inoltre possibile utilizzare dispositivi mobili con QuizXpress. I dispositivi mobili possono essere usati come estensione del sistema di buzzer o pulsantiere esistente. Per maggiori informazioni sul supporto delle pulsantiere mobili, consultare [Configurare il supporto delle pulsantiere mobili](setting-up-mobile-keypad-support.md).

Al primo avvio di Quiz Setup dopo l'installazione di QuizXpress, come sistema di buzzer è selezionato «Nessuno». Prima di eseguire un quiz in QuizXpress Live, è necessario scegliere un sistema di buzzer in Quiz Setup. Quiz Setup te lo ricorda al primo avvio, come illustrato di seguito.

![](../assets/images/image308.webp){ width="460" loading=lazy }

Mentre impari a usare QuizXpress, durante un quiz può essere mostrato il menu del Quizmaster (l'elenco dei comandi disponibili). Si imposta con ‘Mostra i suggerimenti per il Quizmaster dopo 5 secondi’ nella [scheda Avanzate](other-settings-the-advanced-tab-page.md#mostra-i-suggerimenti-per-il-quizmaster-dopo-5-secondi).

!!! note

    Dopo aver selezionato la configurazione hardware, è possibile fare clic sul pulsante «Test» per verificare la connettività dei dispositivi collegati. Se la connessione riesce, viene mostrato un segno di spunta verde per ogni dispositivo connesso correttamente.

## Sistemi di buzzer a scelta multipla

QuizXpress supporta alcuni sistemi di buzzer a scelta multipla, elencati in questa sezione. Si noti che la disponibilità di pulsanti a scelta multipla abilita due funzioni in QuizXpress:

- La possibilità di far rispondere le persone a una domanda a scelta multipla (votazione o risposta del pubblico)

- La possibilità di lasciare che QuizXpress giudichi automaticamente le risposte a scelta multipla per una domanda «Dito più Veloce» (risponde il primo a premere il buzzer). Si noti che è facoltativo: è anche possibile lasciare che sia il Quizmaster a giudicare le risposte date. Questo si può impostare in QuizXpress Studio tramite il flag «auto judge» di una diapositiva del quiz.

### Pulsantiere QuizXpress Basic { #keypad-base-quizxpress }

Le pulsantiere di questo sistema hanno sei pulsanti a scelta multipla e un pulsante Dito più Veloce. La base è collegata al PC tramite un cavo USB, ha una portata di 100 metri/350 piedi e può leggere fino a 100 pulsantiere al secondo. È possibile giocare a QuizXpress con un massimo di 400 pulsantiere contemporaneamente.

Il sistema di pulsantiere QuizXpress include una pulsantiera Master che il Quizmaster può usare per gestire il quiz.

Ogni pulsantiera QuizXpress ha un id univoco preprogrammato. Quando si usano le pulsantiere QuizXpress, inserire gli id dei dispositivi utilizzati per il quiz nel campo «Keypads:» in Quiz Setup. Ad esempio, se si usano le pulsantiere da 1 a 10, inserire l'intervallo «1-10». Se si usano le pulsantiere 1, 2, 3, 4 e 6, inserire il testo «1,2,3,4,6».

Per maggiori informazioni sull'installazione del sistema di pulsantiere QuizXpress, fare riferimento a [Pulsantiere e buzzer QuizXpress](../hardware-installation/quizxpress-keypads-and-buzzers.md).

!!! note

    Durante il quiz non è necessario utilizzare tutte le pulsantiere indicate in Quiz Setup. Prima di avviare il quiz viene mostrata una schermata di registrazione delle pulsantiere. I giocatori partecipanti si fanno riconoscere premendo un tasto sulla propria pulsantiera durante questa schermata di registrazione.

### Pulsantiere QuizXpress Plus { #keypad-quizxpress-plus }

![](../assets/images/image309.webp){ width="173" loading=lazy }

Il sistema di pulsantiere QuizXpress Plus è simile alle pulsantiere QuizXpress Basic, ma ha una portata maggiore, è quattro volte più veloce e può gestire fino a 2000 pulsantiere su un solo ricevitore. Con il sistema Plus si ottiene una portata di circa 350 metri grazie alle 4 antenne del ricevitore e una velocità di interrogazione di 400 pulsantiere al secondo (il sistema Basic ne gestisce 100 al secondo).

### Buzzer QuizXpress Dome { #buzzer-quizxpress }

![](../assets/images/image310.webp){ width="154" loading=lazy }

Con i Buzzer QuizXpress Dome si ottiene la combinazione di un grande pulsante da battere e 4 pulsanti a scelta multipla. Il pulsante ha una luce che lampeggia quando il buzzer è il primo a essere premuto. I buzzer sono wireless e hanno una portata di 60 metri. Sono alimentati da 2 batterie Duracell D.

Anche i buzzer emettono un suono proprio. Se vuoi sentire solo i suoni del computer, spunta ‘Disattiva il suono sui buzzer (hardware)’ nella [scheda Audio](configuring-sounds-the-sounds-tab-page.md).

### Buzzer QuizXpress Galaxy { #buzzer-quizxpress-galaxy-rgb }

I Buzzer QuizXpress Galaxy sono buzzer interattivi, ricaricabili e wireless, con un pulsante Dito più Veloce e 4 pulsanti a scelta multipla in 64 colori.

Forniscono un riscontro visivo per diversi eventi che avvengono nel quiz, ad esempio:

- Indicare chi ha risposto correttamente (verde) o in modo errato (rosso) al termine di una domanda

- Mostrare le scelte dei giocatori illuminando il colore della risposta selezionata

- Il più veloce a premere lampeggia e blocca gli altri (colori personalizzabili)

- Selezionare in modo casuale uno o più buzzer (la luce si sposta tra il pubblico – ad esempio per scegliere un vincitore o un partecipante)

- Assegnare un colore a ciascun buzzer durante le pause o farli lampeggiare

È possibile configurare varie opzioni per i buzzer Galaxy nella scheda Galaxy di QuizXpress Director (vedere [La scheda Galaxy](../live/quizxpress-director/the-galaxy-tab.md)).

### Torce QuizXpress

Illuminare il pubblico con il buzzer QuizXpress Torch! Il buzzer a torcia ricaricabile ha un pulsante Dito più Veloce, 4 pulsanti a scelta multipla e LED interni che supportano 128 colori possibili. È possibile utilizzare fino a 3000 torce.

I buzzer Torch possono:

- fornire un riscontro – chi ha risposto correttamente, chi in modo errato, chi non ha risposto

- mostrare le scelte fatte dal pubblico.

- mostrare chi ha premuto per primo in una domanda Dito più Veloce

- cambiare colore una volta effettuata una scelta

- essere usati per mostrare luci casuali (fisse o a ritmo di musica) – ottimo durante le pause!

- essere usati per estrarre qualcuno dal pubblico o scegliere un fortunato vincitore (o più vincitori)

In pratica, le torce sono un dispositivo Galaxy (vedere [Dispositivi wireless QuizXpress Galaxy RGB](#dispositivi-wireless-quizxpress-galaxy-rgb)) e un buzzer in uno. È possibile configurare varie opzioni per le Torce nella scheda Galaxy di QuizXpress Director (vedere [La scheda Galaxy](../live/quizxpress-director/the-galaxy-tab.md)).

### Buzzer Fleetwood Reply Systems

![](../assets/images/image311.webp){ width="169" loading=lazy }

Fleetwood Reply Systems offre una varietà di strumenti portatili e interattivi per la risposta del pubblico e il voto elettronico, comunemente usati in riunioni, formazione, processi decisionali e ricerca.

QuizXpress funziona con le pulsantiere wireless Reply® Mini Model CRS5000 e Reply Worldwide, insieme a una base CRS940/CRS941. La base è collegata al PC tramite un cavo USB. È possibile giocare a QuizXpress con un massimo di 250 pulsantiere contemporaneamente.

Ogni buzzer Reply Systems ha un id univoco preprogrammato (a differenza dei buzzer Sony). Quando si usano i buzzer Reply System, aggiungere gli id dei buzzer utilizzati per il quiz nel campo «Keypads:». Ad esempio, se si usano le pulsantiere da 1 a 10, inserire l'intervallo «1-10». Se si usano le pulsantiere 1, 2, 4 e 6, inserire il testo «1,2,4,6». Impostare inoltre il canale della base selezionando il canale corretto dall'elenco a discesa «Canale:».

Se nella sala è attiva una rete Wi-Fi, usa ‘Evita Wifi:’ per tenere il sistema Reply lontano dai canali Wi-Fi in uso: scegli il canale o i canali Wi-Fi (1, 6, 11 o una combinazione) usati dalla rete, oppure ‘Nessuno’.

![Le impostazioni CRS940 per i buzzer Fleetwood Reply](../assets/images/setup-buzzers-reply-settings.webp){ width="450" loading=lazy }

Per maggiori informazioni sull'installazione del sistema Reply, fare riferimento a [Buzzer Fleetwood Reply](../hardware-installation/fleetwood-reply-buzzers.md).

!!! note

    Durante il quiz non è necessario utilizzare tutti i buzzer indicati in Quiz Setup. Prima di avviare il quiz viene mostrata una schermata di registrazione dei buzzer. I giocatori partecipanti si fanno riconoscere premendo un tasto sul proprio buzzer durante questa schermata di registrazione.

### Pulsantiere virtuali { #keypad-virtuali }

QuizXpress include una pulsantiera virtuale software che può essere eseguito sulla stessa macchina o su altre macchine della rete. Si connette a QuizXpress Live tramite una connessione TCP/IP. Ogni pulsantiera virtuale ha un id della pulsantiera che può essere modificato all'istante.

![](../assets/images/image312.webp){ width="360" loading=lazy }

!!! note

    Quando si avvia Live con pulsantiere virtuali configurate, Windows può chiedere conferma per aprire una porta sul firewall locale.

Con la pulsantiera virtuale è molto semplice testare il proprio quiz, anche senza alcun hardware reale.

### Buzzer Sony Buzz™

![](../assets/images/image313.webp){ width="150" align=left loading=lazy }QuizXpress funziona anche con i buzzer Sony Buzz™. Il sistema funziona sia con la versione cablata sia con quella wireless di questi buzzer.

Si noti che la versione wireless di questi buzzer è progettata per funzionare entro circa 10 metri (26 piedi) al massimo. L'edizione QuizXpress Home funziona con un massimo di 12 unità Sony Buzz wireless. L'edizione QuizXpress Pro non ha limiti, anche se in pratica non ne sono stati usati più di 16, a causa di limitazioni pratiche (un ricevitore ogni 4 buzzer e limiti di distanza).

Un ricevitore USB viene utilizzato per 4 buzzer Sony wireless, quindi tenere presente che saranno necessarie porte USB sufficienti. Inoltre, poiché la portata dei buzzer è limitata, se possibile distribuire i ricevitori in modo strategico all'interno dell'area del quiz. Questo tipo di dispositivo non è più in produzione ed è disponibile solo sul mercato dell'usato.

### QuizXpress Luminous e Sparkle

| ![](../assets/images/image314.webp){ width="238" loading=lazy } | ![](../assets/images/image315.webp){ width="232" loading=lazy } |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Tavoli da palco illuminati QuizXpress Luminous                                                                                                                         | Colonnine buzzer QuizXpress Sparkle                                                                                                                                        |

Luminous e Sparkle funzionano esattamente come i Buzzer QuizXpress Dome, quindi è questo il tipo di dispositivo da selezionare in Quiz Setup. Si noti che la colonnina buzzer Sparkle non ha pulsanti a scelta multipla, quindi può essere usato con *domande aperte* o con domande a scelta multipla impostate su «manual judgment» (in questo caso il giocatore comunica a voce al Quizmaster quale risposta a scelta multipla è corretta, e il Quizmaster giudica la risposta data). Il tavolo da palco sincronizza automaticamente le proprie luci con il buzzer abbinato.

## Sistemi di buzzer a pulsante singolo

Oltre ai buzzer con pulsanti a scelta multipla, QuizXpress supporta anche buzzer con un solo pulsante (a volte chiamati «slammer»). Con questi pulsanti l'attenzione si concentra davvero sull'aspetto Dito più Veloce del gioco: risponde chi batte per primo. In questo caso il Quizmaster giudica sempre la risposta (il giudizio automatico non è possibile, poiché non ci sono pulsanti a scelta multipla).

### Buzzer QuizXpress Cube

| ![](../assets/images/image316.webp){ width="146" loading=lazy } | I cubi buzzer sono dispositivi ricaricabili con un potente LED RGB e un solo pulsante. Con questo tipo di buzzer è possibile eseguire solo domande di tipo Dito più Veloce, poiché non ci sono pulsanti a scelta multipla. Molto adatti per le finali. Per usare questo tipo di buzzer, è sufficiente selezionare «Buzzer QuizXpress Dome» come tipo di dispositivo. |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

I cubi hanno tre colori diversi. La tabella seguente elenca i colori dei buzzer e il loro significato:

| Colore              | Significato                                |
|---------------------|--------------------------------------------|
| Verde               | Pronto, il buzzer può essere premuto       |
| Rosso               | Fuori dal gioco/dalla domanda              |
| Blu (lampeggiante)  | Prima persona ad aver premuto il buzzer    |
| Verde (lampeggiante) | È stata data la risposta corretta         |
| Rosso (lampeggiante) | È stata data una risposta errata          |

### Game Port

QuizXpress supporta anche i dispositivi standard con game port (joystick o altri controller). Ogni pulsante di un controller game port standard può fungere da buzzer. Questa interfaccia è particolarmente utile per realizzare installazioni interattive personalizzate, ad esempio in un museo. Contattarci per maggiori dettagli o assistenza.

### Tastiera

| ![](../assets/images/image317.webp){ width="182" loading=lazy } | Oltre ai sistemi di buzzer descritti sopra, è possibile usare anche la tastiera per prenotarsi. I tasti 1, 2, 3, 4, 5, 6, 7, 8, 9 e 0 corrispondono a 10 buzzer che possono partecipare. Quando non sono disponibili buzzer, usare la tastiera è una buona alternativa. Questa opzione può essere utilizzata anche per altri dispositivi buzzer che inviano sequenze di tasti all'applicazione. |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

## Dispositivi wireless QuizXpress Galaxy RGB

| ![](../assets/images/image318.webp){ width="133" loading=lazy }![](../assets/images/image319.webp){ width="122" loading=lazy }![](../assets/images/image320.webp){ width="115" loading=lazy }![](../assets/images/image321.webp){ width="118" loading=lazy } | I dispositivi Galaxy RGB (braccialetti ricaricabili o lampadine da tavolo chiamate Spheres) sono completamente integrati con QuizXpress e migliorano l'esperienza complessiva del game show. Quando sono abilitati, QuizXpress fornisce un riscontro ai giocatori, ad esempio se la loro risposta è stata ricevuta dal sistema, se l'ultima risposta era corretta o errata e se sono ancora in gioco durante un last-man-standing, ecc. Per abilitare il supporto Galaxy, collegare il ricevitore Galaxy aggiuntivo a una porta USB del PC e selezionare la casella «Enable Galaxy devices» in Quiz Setup. |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

I dispositivi Galaxy contengono LED RGB, il che significa che possono assumere qualsiasi colore. Di seguito è riportata una panoramica dei colori utilizzati durante un quiz show.

| Evento durante il quiz show                 | Colore                                                                   |
|---------------------------------------------|--------------------------------------------------------------------------|
| Schermata iniziale di QuizXpress            | Vengono mostrati colori casuali                                          |
| Schermata di registrazione – non ancora registrato | Blu                                                               |
| Schermata di registrazione – registrato     | Verde                                                                    |
| Domanda – l'orologio avvia il conto alla rovescia | Blu                                                                |
| Domanda – voto ricevuto                     | Viola                                                                    |
| Domanda – risposta errata                   | Rosso                                                                    |
| Domanda – risposta corretta                 | Verde                                                                    |
| Ultimo Uomo – fuori dal gioco         | Rosso; rimane rosso fino al termine del round last-man-standing          |
| Schermata dei punteggi finali               | Vincitore: oro; 2<sup>o</sup> posto: argento; 3<sup>o</sup> posto: bronzo |

## Tabelle punteggi wireless QuizXpress

| ![](../assets/images/image322.webp){ width="117" loading=lazy }![](../assets/images/image323.webp){ width="112" loading=lazy } | Con le tabelle punteggi wireless, i giocatori ricevono un riscontro immediato sul proprio punteggio attuale. La tabella può visualizzare valori compresi tra -99 e 999. Per abilitare le tabelle punteggi, collegare il ricevitore delle tabelle punteggi a una porta USB del PC e selezionare la casella «Enable wireless scoreboard» in Quiz Setup. |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
