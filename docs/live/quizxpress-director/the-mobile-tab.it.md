# La scheda Mobile

La scheda ‘Mobile’ mostra tutti i dispositivi mobili connessi in quel momento. Compare solo se in Quiz Setup sono abilitate le pulsantiere mobili (vedi [Configurare il supporto per le pulsantiere mobili](../../setup/setting-up-mobile-keypad-support.md)).

![](../../assets/images/image455.webp){ loading=lazy }

## Barra degli strumenti { #toolbar }

- **Aggiorna** – ricarica l'elenco dei dispositivi connessi.
- **Seleziona Jingle** – fa scegliere un jingle di squadra al giocatore del dispositivo selezionato. Seleziona un solo dispositivo.
- **Invia Messaggio** – invia un messaggio di testo ai giocatori selezionati.
- **Lista Nera** – blocca il giocatore selezionato, che non può più connettersi alla sessione in corso. Seleziona un solo dispositivo.
- **Test Latenza** – controlla la qualità della connessione di tutti i dispositivi (vedi sotto).
- **Abbina App Director** – mostra il codice QR da scansionare con l'app QuizXpress Director, per aggiungere questo computer a quelli che l'app può controllare. Vedi [QuizXpress Director App](../using-mobile-keypads/using-the-mobile-apps.md#app-telecomando-mobile-director).
- **Aggiorna i Tickets** – invia di nuovo i biglietti al server. Compare solo se [vendi biglietti](../using-mobile-keypads/making-money-by-selling-tickets.md) per la sessione.
- **Stato della connessione** – un simbolo Wi-Fi indica se Quiz Show è connesso al server mobile. Se non lo è, il testo accanto dice ‘Connessione...’, ‘Riconnessione...’ o ‘Non Connesso’.
- **PIN Sessione** – il PIN che i giocatori inseriscono per partecipare (in modalità server).
- **Impostazioni** – apre la finestra ‘Impostazioni Dispositivi Mobili’ (vedi sotto).
- **Chat** – ‘Apri Chat per Tutti’ o ‘Chiudi Chat per Tutti’ (vedi sotto).
- **Chiudi Sessione** – disconnette tutti i giocatori mobili e chiude la sessione mobile. Questi giocatori vengono disabilitati e le pulsantiere mobili restano disattivate per il resto dello show. L'operazione non si può annullare, quindi Director ti chiede conferma. È disponibile solo se è configurato anche un sistema di buzzer hardware, con cui lo show può continuare.

## Test di latenza

Il test di latenza serve soprattutto in modalità Wi-Fi locale, per verificare che tutti i giocatori abbiano una buona connessione al router. Invia un ping a tutti i dispositivi e misura il tempo di risposta, che viene mostrato dietro ogni dispositivo in un grafico come questo:

![](../../assets/images/image456.webp){ loading=lazy }

Se un dispositivo è molto lento o disconnesso, il grafico diventa rosso e puoi invitare il giocatore ad avvicinarsi al punto di accesso. Il test si ferma da solo dopo 30 secondi; fai di nuovo clic su ‘Test Latenza’ per fermarlo prima. Non eseguirlo durante il quiz: occupa banda Wi-Fi e capacità del server.

<a id="instant-chat"></a>

## Chat istantanea

Per chattare con i giocatori, fai clic su ‘Chat’ e scegli ‘Apri Chat per Tutti’:

![](../../assets/images/image457.webp){ width="171" loading=lazy }

I giocatori vedono allora un pulsante della chat sul telefono.

![](../../assets/images/image458.webp){ width="163" loading=lazy } ![](../../assets/images/image459.webp){ width="166" loading=lazy }

Con quel pulsante i giocatori inviano messaggi al Quizmaster. I messaggi compaiono nella scheda ‘Chat’ di Director, che viene aggiunta appena apri la chat o un giocatore invia un messaggio. Vedi i messaggi divisi per giocatore e puoi rispondere a ognuno singolarmente. Fai clic con il pulsante destro su un messaggio per copiarlo, oppure per copiare tutta la conversazione.

![](../../assets/images/image460.webp){ width="416" loading=lazy }

Scegli ‘Chiudi Chat per Tutti’ per terminare la chat.

!!! note
    La chat è disponibile solo per i giocatori che usano il sito web buzzerpad (buzzer web), non nell'app Smart Buzzer.

<a id="settings"></a>

## Impostazioni

Il pulsante ‘Impostazioni’ apre la finestra ‘Impostazioni Dispositivi Mobili’:

![](../../assets/images/image461.webp){ width="332" loading=lazy }

### Messaggi { #messages }

Messaggi facoltativi inviati ai dispositivi, che aiutano i giocatori a capire che cosa succede:

- ‘Invia la conferma al dispositivo mobile quando si riceve il voto’ – conferma al dispositivo ogni risposta ricevuta, ad esempio ‘Abbiamo ricevuto la risposta D’.
- ‘Invia un messaggio quando la risposta non viene fornita o non in tempo’ – invia un avviso solo se non è arrivata alcuna risposta o se la risposta non è stata elaborata in tempo (ad esempio per la latenza del flusso video).
- ‘Invia un messaggio quando i punti vengono vinti o persi su domande aperte’
- ‘Mostra l'indicatore giusto/sbagliato dopo ogni domanda’ – il dispositivo indica se il giocatore ha risposto correttamente o no.

### Indicatore PIN di Gioco { #game-pin-indicator }

Mostra il PIN sullo schermo durante il quiz: ‘Invisibile’, ‘In alto a sinistra’, ‘In alto a destra’, ‘In basso a sinistra’ o ‘In basso a destra’. Spunta ‘Mostra l'indirizzo del server’ per mostrare anche l'indirizzo del sito dei buzzer. L'indicatore non si usa in modalità Wi-Fi, perché in quella modalità non c'è un PIN. Si presenta così:

![](../../assets/images/image462.webp){ width="310" loading=lazy }

### Dispositivo Mobile { #mobile-device-settings }

- ‘Disabilita Audio’ – le pulsantiere non emettono suoni.
- ‘Usa Layout Pulsantiera Semplificato’ – il sito web buzzerpad mostra solo una pulsantiera a 7 pulsanti (modalità legacy).
- ‘Mostra immagini’ – mostra anche sui telefoni le immagini delle diapositive. Con ‘Qualità immagine’ ne scegli le dimensioni: ‘Predefinita’, ‘Media’ o ‘Bassa’. Media e Bassa inviano immagini più piccole, che arrivano prima in una rete Wi-Fi affollata.

### Impostazioni Visualizzazione Codice QR { #qr-code-display-settings }

Scegli a che cosa rimanda il codice QR sullo schermo del quiz: ‘Mostra l'URL del server’ (il buzzer web, come impostato in Quiz Setup) o ‘Mostra link agli app store per dispositivi mobili’ (l'app Smart Buzzer negli store iOS e Android).

- ‘URL personalizzato (facoltativo)’ – un altro indirizzo da mostrare nel codice QR e nell'indicatore del PIN, al posto di quello del server.
- ‘Estensione URL (parametri)’ – parametri aggiuntivi per l'URL del buzzer web, utili per personalizzare la pulsantiera web. Vedi [Personalizzazione del sito web buzzerpad](../using-mobile-keypads/branding-the-buzzerpad-website.md).

### Ritardo Server { #server-delay }

Questa sezione è chiusa, a meno che non sia impostato un ritardo; fai clic sul titolo per aprirla.

Il cursore (da 0 a 20 secondi) ritarda tutti i comandi inviati ai dispositivi mobili, per sincronizzarli con la tua trasmissione. Lascialo a 0 se non trasmetti in streaming. Ad esempio, se la latenza del tuo flusso YouTube è di circa 3 secondi, imposta il ritardo a 3 secondi: quando il countdown parte nel flusso YouTube dei giocatori, parte anche sul loro dispositivo. Senza il ritardo, sul dispositivo partirebbe 3 secondi prima che su YouTube, creando confusione.

Se è spuntato ‘Estendi il tempo di risposta di … secondi’, il sistema continua ad accettare le risposte dopo la fine del countdown, per il tempo impostato con il cursore. In questo modo compensi la latenza dello streaming: con un ritardo di 5 secondi, i giocatori dall'altra parte del flusso vedono scorrere il tempo ancora per 5 secondi dopo che in studio si è fermato, e le risposte date in quegli ultimi 5 secondi sono ancora valide.

## Cambiare l'intervallo dei dispositivi mobili durante il quiz { #changing-the-mobile-device-range-during-the-quiz }

Immagina di aver avviato un quiz online per un massimo di 20 giocatori (intervallo ‘1-20’) e che, a 10 minuti dall'inizio dell'introduzione, altri 15 giocatori vogliano partecipare. Non devi riavviare il quiz e far registrare di nuovo tutti con un nuovo PIN: puoi cambiare l'intervallo dei dispositivi mobili mentre il quiz è in corso.

Nella scheda Mobile fai clic su ‘Impostazioni’, poi su ‘Cambia Intervallo Dispositivi’, e inserisci il ‘Nuovo intervallo’ (ad esempio ‘1-200’ o ‘80,90-100’). Fai clic su ‘Modifica Ora’.

![](../../assets/images/image463.webp){ loading=lazy }

Director controlla il nuovo intervallo, chiede conferma e aggiorna il server. Rifiuta un intervallo con più dispositivi di quelli consentiti dalla licenza e un intervallo che si sovrappone a quello dei buzzer hardware. Se riduci l'intervallo, ad esempio da ‘1-50’ a ‘1-20’, Director elenca gli ID dei dispositivi che verranno esclusi: quei giocatori vengono disconnessi e disabilitati.

Il nuovo intervallo viene mantenuto, con lo stesso PIN, anche se riprendi il quiz da uno snapshot.
