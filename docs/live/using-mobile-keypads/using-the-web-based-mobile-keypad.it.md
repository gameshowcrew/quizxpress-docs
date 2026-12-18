# Utilizzo della Pulsantiera Mobile web based

La pulsantiera web è adatta ai quiz in cui hai Internet e non vuoi far installare ai giocatori l'app Smart Buzzer. I giocatori partecipano con un qualsiasi browser web del telefono o del tablet.

## Partecipare a un quiz { #joining-a-quiz }

1. In Quiz Setup hai scelto il server (‘Configura Proxy / Server’ nella scheda Mobile), ad esempio https://www.buzzerpad.com. Vedi [Scegliere il server](setting-up-the-system.md#choosing-the-server).
2. Quando il quiz inizia, Quiz Show mostra sullo schermo l'indirizzo del server e un PIN di 5 cifre.
3. I giocatori aprono quell'indirizzo, inseriscono il PIN in ‘PIN DI GIOCO’ e il proprio nome in ‘NICKNAME’, e toccano ‘GO’.

Invece di scrivere l'indirizzo, i giocatori possono scansionare un codice QR. Premi Q in Quiz Show, fai clic su ‘Mostra Codice QR’ in QuizXpress Director, oppure scegli ‘Mostra/nascondi codice QR’ nel menu che si apre facendo clic con il pulsante destro sulla schermata del quiz. Il codice QR apre il sito buzzerpad con il PIN già inserito: il campo del PIN è nascosto e i giocatori devono scrivere solo il proprio nome.

![](../../assets/images/image356.webp){ loading=lazy }

Il contenuto del codice QR si imposta in QuizXpress Director (scheda Mobile, ‘Impostazioni’), in ‘Impostazioni Visualizzazione Codice QR’: ‘Mostra l'URL del server’ mostra il codice per la pulsantiera web, ‘Mostra link agli app store per dispositivi mobili’ un codice che porta all'app Smart Buzzer. ‘URL personalizzato (facoltativo)’ sostituisce l'indirizzo del server, ad esempio con un tuo link breve, ed ‘Estensione URL (parametri)’ aggiunge i parametri per personalizzare la pulsantiera web (vedi [Personalizzazione del sito web buzzerpad](branding-the-buzzerpad-website.md)).

Sul telefono, la schermata di accesso ha anche il link ‘Installa la nostra app’, che apre l'app Smart Buzzer nell'App Store o in Google Play.

La pulsantiera web usa la lingua del browser: inglese, olandese, francese, tedesco, italiano, spagnolo, portoghese, coreano, lettone, polacco, russo o turco. Con le altre lingue compare l'inglese.

### Immagine del profilo { #profile-picture }

Su buzzerpad.com, buzzerpad.eu e buzzerpad.au la schermata di accesso ha un pulsante rotondo per l'immagine del profilo. Toccandolo si può scegliere ‘Seleziona’ (un'immagine del telefono), ‘Scatta foto’ (con la fotocamera, se il telefono ne ha una) e ‘Cancella’. L'immagine viene inviata al quiz solo se in Quiz Setup hai spuntato ‘Consenti Immagini Profilo’. Quiz Show la mostra allora nelle classifiche, nel pannello Dito più Veloce e nella schermata dei bonus. Se l'immagine viene rifiutata, il giocatore vede ‘La tua foto del profilo è stata rifiutata.’ I siti personalizzati su un proprio dominio non hanno questo pulsante.

### Modulo di raccolta dati { #data-collection-form }

Se in Quiz Setup hai impostato dei campi per la raccolta dati (vedi [Raccolta dati con i campi personalizzati](../../setup/setting-up-mobile-keypad-support.md#raccolta-dati-con-i-campi-personalizzati)), i giocatori vedono un modulo appena entrati. I campi possono contenere un testo, un numero, una data, un indirizzo e-mail, un numero di telefono o un interruttore sì/no. I campi obbligatori sono segnati con *. I giocatori spuntano una casella per acconsentire alla raccolta dei dati; se inviano il modulo senza spuntarla, viene prima chiesto il consenso. ‘SALTA’ compare solo se nessun campo è obbligatorio. Il modulo viene mostrato una volta per quiz: chi rientra con lo stesso PIN non lo rivede, e il browser ricorda le risposte per il quiz successivo.

### Scegliere un gruppo { #choosing-a-group }

Se in Quiz Setup hai definito dei gruppi (vedi [Giocare in gruppi](../../setup/setting-up-mobile-keypad-support.md#giocare-in-gruppi)), dopo aver toccato ‘GO’ i giocatori vedono ‘Seleziona la tua squadra’ e scelgono il gruppo dall'elenco. In un quiz con i biglietti, inseriscono il biglietto nella stessa finestra, ‘Ticket e Squadra’. Il gruppo compare dopo il nome del giocatore, nella parte alta della pulsantiera.

### Biglietti { #tickets }

In un quiz con i biglietti, dopo aver toccato ‘GO’ i giocatori vedono ‘Ticket necessario’ e inseriscono il codice del biglietto. Vedi [Monetizzare vendendo biglietti](making-money-by-selling-tickets.md).

## Giocare { #playing }

In alto a destra nella pulsantiera, i giocatori vedono il numero della propria pulsantiera e, sotto, il PIN del quiz.

Alcune schermate della pulsantiera web:

| ![](../../assets/images/image357.webp){ width="142" loading=lazy } | ![](../../assets/images/image358.webp){ width="141" loading=lazy } | ![](../../assets/images/image359.webp){ width="141" loading=lazy } |
|---|---|---|
| Schermata di accesso | Pulsantiera web semplice | Domanda Numerica |
| ![](../../assets/images/image360.webp){ width="161" loading=lazy } | ![](../../assets/images/image361.webp){ width="159" loading=lazy } | ![](../../assets/images/image362.webp){ width="158" loading=lazy } |
| Promozione | Risposte da ordinare | Domanda con immagine |
| ![](../../assets/images/image363.webp){ width="163" loading=lazy } | ![](../../assets/images/image364.webp){ width="158" loading=lazy } | ![](../../assets/images/image365.webp){ width="154" loading=lazy } |
| Effetto immagine | Domanda Testuale con immagine | Scelta multipla con immagini |

La pulsantiera web ha inoltre schermate per:

- **Domande di Abbinamento**: i giocatori toccano un elemento in una colonna e poi quello corrispondente nell'altra; una linea unisce la coppia. ‘INVIO’ si attiva quando ogni elemento è abbinato, ‘ANNULLA’ fa ricominciare.
- **Domande Hotspot**: i giocatori toccano l'area sull'immagine, poi ‘INVIO’.
- **Bingo**: la cartella del giocatore, su cui segna i numeri chiamati, con il pulsante ‘BINGO!’ per dichiararlo. Se il Quizmaster lo richiede, prima i giocatori confermano la dichiarazione. Vedi [Round Bingo](../../studio/slide-and-game-formats/bingo-round.md).
- **Pollice Su/Pollice Giù**: quando il Quizmaster chiede agli altri giocatori di giudicare una risposta Dito più Veloce, questi votano ‘Sì’ o ‘No’ (vedi [Pollice Su/Pollice Giù](using-the-mobile-apps.md#thumbs-upthumbs-down)).
- **Promozioni**: le immagini che invii dalla scheda Media Player di QuizXpress Director con ‘Mostra su Mobile’ (vedi [Promozioni](using-the-mobile-apps.md#promozioni)) e l'immagine di benvenuto della [personalizzazione dell'app](../../setup/setting-up-mobile-keypad-support.md#personalizzare-il-marchio-dellapp-mobile), mentre i giocatori aspettano la prima domanda.
- **Grafico delle risposte**: quando lo mostri sullo schermo, compare anche sui telefoni.
- **Punteggi**: i punteggi intermedi e quelli finali, rivelati in più fasi.

### Jolly { #jokers }

Se il quiz ha dei jolly (vedi [Jolly](../../studio/other-functionality/jokers.md)), in basso a destra nella schermata della domanda compare un pulsante. I giocatori lo toccano e scelgono il jolly da usare.

### Chat { #chat }

Quando apri una chat dalla scheda Mobile di QuizXpress Director, sui telefoni dei giocatori compare un pulsante della chat, con cui possono inviarti messaggi. Vedi [Chat istantanea](../quizxpress-director/the-mobile-tab.md#chat-istantanea).

## Uscire e rientrare { #leaving-and-coming-back }

Il browser ricorda il PIN, il nome e un ID utente. Chi chiude la pagina, o perde la connessione, ritrova la stessa pulsantiera con lo stesso punteggio riaprendo il sito e toccando ‘GO’. Il pulsante Indietro del browser chiede prima ‘Vuoi abbandonare il quiz?’ e ricorda al giocatore che può tornare in qualsiasi momento.

Funziona solo se il browser può memorizzare i dati. La schermata di accesso avvisa che la navigazione privata o in incognito non è supportata: in quelle modalità i dati vengono cancellati alla chiusura del browser e il giocatore può perdere i suoi punti.

Se la connessione è lenta, la pulsantiera mostra ‘Rilevata connessione lenta. Se sei sul Wi-Fi locale, avvicinati al tuo router.’

!!! note
    Possiamo anche ospitare la pulsantiera web su un tuo dominio, con il marchio della tua azienda. Contattaci per maggiori informazioni.
