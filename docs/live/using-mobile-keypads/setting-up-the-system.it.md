# Configurazione del sistema

Le pulsantiere mobili funzionano in due modalità: tramite uno dei nostri server su Internet (modalità server) oppure su una rete Wi-Fi locale senza Internet (modalità Wi-Fi autonoma). La modalità e tutte le altre impostazioni si scelgono in Quiz Setup, vedi [Configurare il supporto per le pulsantiere mobili](../../setup/setting-up-mobile-keypad-support.md).

## Modalità server { #server-mode }

In modalità server, Quiz Show e i telefoni dei giocatori si connettono a un server buzzerpad su Internet. I giocatori possono partecipare con un browser o con l'app Smart Buzzer, vedi [Utilizzo della Pulsantiera Mobile web based](using-the-web-based-mobile-keypad.md) e [Utilizzo delle App Mobili QuizXpress](using-the-mobile-apps.md).

### Scegliere il server { #choosing-the-server }

Scegli il server più vicino a te e ai tuoi giocatori: è più veloce e la sua manutenzione non cade durante il quiz. In Quiz Setup fai clic su ‘Configura Proxy / Server’ nella scheda Mobile e scegli il server in ‘Server da Utilizzare’:

| Server | Posizione |
|---|---|
| https://www.buzzerpad.com | Stati Uniti centrali (predefinito) |
| https://www.buzzerpad.eu | Europa occidentale |
| https://www.buzzerpad.au | Australia centrale |

Nella stessa finestra spunta ‘Connessione via Server Proxy’ se la tua rete raggiunge Internet solo tramite un proxy. I giocatori aprono il sito del server che hai scelto, e anche l'app QuizXpress Director deve usare lo stesso server (vedi [QuizXpress Director App](using-the-mobile-apps.md#app-telecomando-mobile-director)).

### Una connessione a Internet affidabile { #a-reliable-internet-connection }

La modalità server richiede una **connessione a Internet affidabile** e abbastanza veloce. QuizXpress invia pochi dati rispetto, ad esempio, a un flusso video, ma una connessione instabile o forti cali di velocità hanno un grande effetto sul quiz. Se trasmetti anche il quiz in streaming, il flusso video ha i propri requisiti. Collega il computer al router con un cavo per avere una connessione più costante e affidabile.

Prima del quiz, esegui il ‘Test Connettività’ in Quiz Setup: mostra in un grafico i tempi di ping dell'ultimo minuto, con in rosso i momenti in cui la connessione è caduta (vedi [Server e test della connettività](../../setup/setting-up-mobile-keypad-support.md#server-e-test-della-connettivita)).

Se la connessione al server cade durante il quiz, Quiz Show mostra un piccolo avviso nell'angolo in basso a destra dello schermo, con una breve spiegazione e un indicatore rotante, mentre si riconnette. La pulsantiera web mostra in alto ‘Riconnessione...’ e si riconnette da sola.

### Se arrivano più giocatori { #when-more-players-turn-up }

Puoi cambiare l'intervallo dei dispositivi mobili mentre il quiz è in corso: in QuizXpress Director apri la scheda Mobile, fai clic su ‘Impostazioni’ e poi su ‘Cambia Intervallo Dispositivi’ (vedi [La scheda Mobile](../quizxpress-director/the-mobile-tab.md#impostazioni)).

### Se il computer si guasta { #when-the-computer-fails }

Se il computer che esegue il quiz si guasta, puoi continuare il quiz su un altro computer dallo snapshot salvato su una chiavetta USB. In modalità server continua anche la sessione: il PIN resta lo stesso, i telefoni restano connessi e i giocatori mantengono il punteggio. Vedi [Continuare su un altro computer con una chiavetta USB](../../advanced/quizxpress-live-recovery-mode.md#giocatori-con-pulsantiere-mobili). Non funziona in modalità Wi-Fi autonoma, perché la sessione si interrompe insieme al computer guasto.

## Modalità Wi-Fi autonoma { #stand-alone-wi-fi-mode }

In una configurazione Wi-Fi autonoma colleghi il portatile a un router con un cavo di rete. Il router è il punto di accesso Wi-Fi locale per i telefoni dei giocatori, per il dispositivo con l'app QuizXpress Director e per il portatile:

![](../../assets/images/image355.webp){ width="604" loading=lazy }

Il portatile riceve un indirizzo IP dal router e non ha bisogno di una connessione a Internet. Un router standard di buona qualità supporta fino a circa 50 giocatori; esistono anche router che gestiscono più connessioni. I telefoni e i tablet devono connettersi allo stesso router. Nell'app Smart Buzzer, il pulsante ‘Accedi con WiFi locale’ si attiva quando il telefono trova il quiz in corso. Per questa modalità serve l'app: la pulsantiera web non funziona su Wi-Fi locale.

In una rete Wi-Fi affollata le immagini impiegano più tempo ad arrivare ai telefoni. Imposta ‘Qualità immagine’ su ‘Media’ o ‘Bassa’ nelle impostazioni dei dispositivi mobili di QuizXpress Director (scheda Mobile, ‘Impostazioni’) per inviare immagini più piccole, che arrivano prima.

!!! note
    Alcuni antivirus includono firewall molto restrittivi, che vanno configurati per consentire il traffico di rete di QuizXpress. Aggiungi un'eccezione che consenta tutto il traffico per il programma *qxserver.exe*, nella cartella di installazione di QuizXpress. Con il firewall standard di Windows non è necessario.
