# Panoramica

Con QuizXpress Mobile i giocatori usano il proprio telefono o tablet come pulsantiera. Possono partecipare a un quiz aprendo il nostro sito web buzzerpad (serve una connessione a Internet) e inserendo il PIN mostrato sullo schermo.

I giocatori possono giocare anche senza connessione a Internet. In questo caso usano l'app QuizXpress Smart Buzzer, disponibile per iOS e Android. Al computer è collegato un router Wi-Fi, a cui tutti i giocatori connettono il telefono. Dopo l'avvio del quiz, i giocatori toccano ‘Accedi con WiFi locale’ nell'app Smart Buzzer. L'app può anche partecipare a un quiz via Internet con un PIN.

## Configurazioni possibili { #possible-setups }

| Scenario | I giocatori usano | Serve Internet | Serve un router Wi-Fi | Serve un dispositivo mobile | Serve l'app |
|---|---|---|---|---|---|
| 1 | Pulsantiere wireless RF | No | No | No | No |
| 2 | Browser web su buzzerpad.com | Sì | No | Sì | No |
| 3 | App Smart Buzzer su Wi-Fi locale | No | Sì | Sì | Sì |
| 4 | App Smart Buzzer su buzzerpad.com con un PIN | Sì | No | Sì | Sì |

Ogni scenario ha vantaggi e svantaggi; il migliore dipende dalla tua situazione.

| Scenario | Vantaggi | Svantaggi |
|---|---|---|
| 1 Pulsantiere wireless RF | Non dipendono da Internet, dal Wi-Fi o dai telefoni dei giocatori. Semplici da usare. | Input limitato (solo da A a F e Dito più Veloce). Devi distribuire le pulsantiere e raccoglierle alla fine. |
| 2 Browser su buzzerpad.com | I giocatori non devono installare un'app. Adatto a grandi gruppi di giocatori (fino a 2000). | Serve una connessione a Internet. |
| 3 App su Wi-Fi locale | Comunicazione veloce, a bassa latenza. Tipi di input estesi. | Un router Wi-Fi standard supporta solo piccoli gruppi, di circa 50 giocatori. Se nella sede non ci sono Internet o dati mobili, i giocatori devono scaricare l'app in anticipo. |
| 4 App via Internet | Adatta a grandi gruppi. Tipi di input estesi. Nessuna configurazione Wi-Fi locale. | Serve una connessione a Internet. |

## Che cosa vedono i giocatori sul telefono { #what-players-see-on-their-phone }

La pulsantiera mobile (sia il sito web buzzerpad sia l'app Smart Buzzer) mostra sul telefono la domanda completa, con le immagini e i loro effetti. Oltre alla scelta multipla, supporta tipi di domanda che richiedono un telefono:

- Domande Numeriche, ad esempio per chiedere il risultato di una formula o un anno storico.
- Domande Testuali, con una o più risposte.
- Domande con Lettera Iniziale (A-Z).
- Domande di Abbinamento (unire gli elementi di due elenchi) e Domande Hotspot (toccare l'area giusta di un'immagine), nuove nella 8.6.
- Domande ordinate e domande con più risposte corrette: i giocatori ordinano o selezionano prima le risposte sul proprio dispositivo, poi inviano il risultato in una sola volta.
- Scommessa, Audience Response e voti dei Moduli Gioco, come scelta multipla.
- Trivia Feud, con più campi di inserimento.
- Cartelle di Bingo, con un pulsante per dichiarare il Bingo (vedi [Round Bingo](../../studio/slide-and-game-formats/bingo-round.md)).
- Testi e immagini a schermo intero tra una domanda e l'altra.

Altre funzioni della pulsantiera mobile:

- Punti bonus per i tre giocatori più veloci a rispondere correttamente. Puoi anche limitare quante volte uno stesso giocatore può vincere i punti bonus (‘Max. per giocatore’ nella finestra del pulsante ‘Bonus Velocità’, vedi [Domanda](../../studio/slide-and-game-formats/question.md)).
- Un riscontro dopo ogni domanda (giusta o sbagliata, punti vinti), il grafico delle risposte quando lo mostri sullo schermo, i punteggi intermedi (con i gruppi, anche quelli dei gruppi) e i punteggi finali, rivelati in più fasi.
- Modalità headless: presenti il quiz senza uno schermo centrale e i giocatori fanno tutto dal telefono. Non si può usare insieme a pulsantiere o buzzer fisici: configura solo i dispositivi mobili.
- Controllo del quiz da remoto con l'app QuizXpress Director per iOS e Android, vedi [QuizXpress Director App](using-the-mobile-apps.md#app-telecomando-mobile-director).

Sulla pulsantiera web i giocatori possono anche aggiungere un'immagine del profilo, usare i jolly e chattare con il Quizmaster. Vedi [Utilizzo della Pulsantiera Mobile web based](using-the-web-based-mobile-keypad.md).

L'app Smart Buzzer offre in più:

- La partecipazione a un quiz su una rete Wi-Fi locale, senza Internet.
- Il tuo marchio: in Quiz Setup, ‘Personalizza’ imposta il logo nel piè di pagina, un'immagine di benvenuto (mostrata mentre i giocatori aspettano la prima domanda) e un'immagine di sfondo dietro le domande. Anche la pulsantiera web mostra l'immagine di benvenuto. La personalizzazione non è disponibile con una licenza QuizXpress Home. Vedi [Personalizzare il marchio dell'app mobile](../../setup/setting-up-mobile-keypad-support.md#personalizzare-il-marchio-dellapp-mobile).
- I jingle di squadra scelti dai giocatori. Se imposti una cartella Jingles (vedi [Configurare i suoni – la scheda Audio](../../setup/configuring-sounds-the-sounds-tab-page.md)), i giocatori vedono l'elenco di tutti i suoni che contiene e ognuno sceglie un jingle. Quiz Show lo riproduce:
    - con i punti bonus: il jingle del giocatore che per primo ha dato la risposta corretta, quando compare la schermata dei punti bonus;
    - in una domanda Dito più Veloce: il jingle del giocatore che ha premuto per primo, mentre il suo nome compare sullo schermo;
    - con i punteggi intermedi: il jingle del primo in classifica, quando viene mostrata la classifica.

## Esempi { #examples }

- Un DJ presenta un quiz in un pub senza copertura dati. I visitatori scaricano l'app una volta e si connettono a un router Wi-Fi locale per giocare. Il pub non ha un televisore, quindi il DJ usa la modalità headless. L'app mostra il logo e le immagini del DJ, impostati con ‘Personalizza’.
- Un'agenzia di eventi presenta un quiz a un grande pubblico. Non vuole far installare un'app, quindi il pubblico partecipa su buzzerpad.com con un PIN. Il quiz viene presentato su un grande schermo, con video, suoni e immagini.
- Un'agenzia di eventi trasmette un quiz in streaming su Internet a migliaia di giocatori, con un PIN in modalità server. I giocatori hanno comprato un biglietto in anticipo; il biglietto viene controllato quando entrano nel gioco (vedi [Monetizzare vendendo biglietti](making-money-by-selling-tickets.md)).
