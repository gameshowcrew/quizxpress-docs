# Configurare il supporto per le pulsantiere mobili

QuizXpress supporta l'uso di telefoni cellulari e tablet come dispositivi di input. I giocatori possono connettersi con un normale browser web oppure utilizzare la nostra app Smart Buzzer per Android e iOS. Per poter attivare questa funzione è necessario possedere una licenza che supporti le pulsantiere mobili.

Per abilitare il supporto per le pulsantiere mobili, selezionare prima la casella ‘Abilita Supporto Dispositivi Mobili’. Verranno quindi visualizzate tre sezioni da configurare:

## Modalità server

Esistono due modi per eseguire il sistema con le pulsantiere mobili:

1)  Utilizzando uno dei nostri server cloud (è richiesta una connessione a Internet sia per l'utente sia per i giocatori, che possono partecipare da tutto il mondo)

2)  Utilizzando un router Wi-Fi locale collegato al proprio laptop (non è richiesta alcuna connessione a Internet, ma tutti i giocatori devono trovarsi nello stesso luogo fisico per connettersi al router)

![](../assets/images/image324.webp){ width="455" loading=lazy }

Sono disponibili diverse opzioni:

- **Modalità Headless (riproduce tutto sui dispositivi mobili)** – Da utilizzare quando non è disponibile uno schermo esterno\proiettore e si desidera che i giocatori giochino solo sul proprio dispositivo mobile. Si noti che in questo caso i Moduli Gioco e le domande video non sono supportati. In modalità headless, sul computer viene mostrata solo la schermata di Director con un lettore del quiz integrato (per ulteriori informazioni su Director, fare riferimento a [QuizXpress Director](../live/quizxpress-director/index.md)).

- **Mostra Immagini sui Dispositivi Mobili** – Indica se le immagini vengono inviate anche all'app Smart Buzzer / all'app browser buzzerpad (nota: durante il quiz è possibile attivare o disattivare questa opzione nelle Impostazioni Dispositivi Mobili di Director).

- **Enable waiting room** – quando è attiva, tutti i giocatori mobili vengono impostati immediatamente su ‘disabled’ dopo la registrazione e non possono partecipare al quiz, anche se il loro dispositivo mostra le domande. Il Quizmaster deve prima abilitare ogni giocatore in Director. Utilizzarla, ad esempio, quando i giocatori devono pagare una quota d'ingresso prima di poter partecipare.

- **Abilita Moderazione Nomi Squadre** – quando è abilitata, il server buzzerpad analizza i nomi dei giocatori alla ricerca di parolacce da un elenco predefinito (attualmente solo in olandese, inglese e francese) e le sostituisce con ‘#####’.

- **Consenti Immagini Profilo** – i giocatori possono aggiungere un'immagine del profilo quando entrano nel quiz. Quiz Show la mostra nelle classifiche, nel pannello del Dito più Veloce e nella schermata dei punti bonus.

## Raccolta dati con i campi personalizzati

Il sistema supporta la raccolta di dati dai singoli utenti in una schermata che compare dopo la connessione al quiz. I campi da raccogliere possono essere configurati qui in Quiz Setup e i dati acquisiti saranno disponibili dopo il quiz nel file di output di Analyzer.

![](../assets/images/image325.webp){ width="449" loading=lazy }

Fai clic su ‘Modifica i campi di raccolta dati’ per aprire l'elenco dei campi. Per aggiungere un campo, fai clic su ‘Aggiungi’ e inserisci i dettagli nel popup del campo personalizzato. Con ‘Modifica’, ‘Rimuovi’, ‘Su’ e ‘Giù’ modifichi l'elenco.

![](../assets/images/image326.webp){ width="296" loading=lazy }

Quando l'utente si connette, gli viene presentata una schermata di inserimento dati, come nel seguente esempio:

![](../assets/images/image327.webp){ width="211" loading=lazy }

## Server e test della connettività

Quando si utilizza la modalità ‘Server Remoto’, è possibile selezionare il server usato per ospitare la sessione del quiz facendo clic sul pulsante ‘Configura Proxy / Server’. Il server predefinito è [www.buzzerpad.com](http://www.buzzerpad.com). Questo server si trova negli Stati Uniti centro-meridionali. Se ci si trova in Europa, può essere preferibile passare a [www.buzzerpad.eu](http://www.buzzerpad.eu) per una latenza inferiore.

Nella stessa finestra puoi spuntare ‘Connessione via Server Proxy’ se la tua rete raggiunge Internet solo attraverso un proxy, e inserirne l'URL, il nome utente e la password.

Fai clic su ‘Test Connettività’ per verificare la connessione con il server prima dell'inizio del quiz. Il test mostra il server, lo stato della connessione, la latenza e l'ultimo errore, se c'è. Un grafico scorrevole mostra i tempi di ping dell'ultimo minuto; il periodo in cui la connessione era assente è segnato in rosso. Lascia aperto il test per un po' per vedere se la connessione è stabile.

## Sezione Mobile keypad

Qui si configura l'intervallo di pulsantiere che possono connettersi al quiz. Puoi cambiare l'intervallo anche durante il quiz, nella scheda Mobile di [QuizXpress Director](../live/quizxpress-director/the-mobile-tab.md). Per impostazione predefinita, quando si abilita il supporto per le pulsantiere mobili, il campo ‘Nr. Dispositivi Mobili’ viene compilato con gli ID da 1 fino al numero massimo di giocatori consentito dalla licenza.

Se si dispone già di un kit di buzzer o pulsantiere, è possibile estenderlo con giocatori che giocano su pulsantiere mobili. In questo caso, quando si abilita il supporto per le pulsantiere mobili, compare un campo ‘Nr. Dispositivi Mobili’ che parte dal più alto ID di pulsantiera o buzzer definito nella scheda Buzzers. Il numero massimo in questo caso è quello consentito dalla licenza.

Esempio: nella scheda Buzzers si indica che si gioca con le pulsantiere QuizXpress 1-20. Nella scheda Mobile si abilita il supporto per le pulsantiere mobili. Se si dispone di una licenza Ultimate 50 (che consente fino a 50 giocatori), il campo ‘Nr. Dispositivi Mobili’ verrà compilato con 21-50.

### Giocare in gruppi

Quando si desidera che il pubblico gareggi in gruppi utilizzando dispositivi mobili, è necessario predefinire un elenco di gruppi. Quando un giocatore si connette al quiz, sul suo dispositivo gli viene chiesto di selezionare il gruppo per cui giocare.

Facendo clic sul pulsante ‘Gruppi’ compare un modulo in cui è possibile configurare i gruppi e il loro comportamento:

![](../assets/images/image328.webp){ width="298" loading=lazy }

Aggiungi e rimuovi i gruppi con ‘Aggiungi Gruppo’ e ‘Rimuovi Gruppo’, oppure fai clic su ‘Importa Gruppi’ per leggere i nomi dei gruppi da un file Excel (prima colonna del primo foglio) o da un file di testo (un nome per riga). Nella sezione inferiore si definisce il comportamento per le domande di tipo Dito più Veloce e per quelle di votazione (le opzioni sono descritte in [Raggruppare le pulsantiere](setting-up-teams-the-teams-tab-page.md#raggruppare-i-keypad)). Con ‘Permetti ai giocatori di cambiare gruppo’ spuntato, un giocatore che rientra dopo l'inizio del quiz può scegliere un altro gruppo; togli la spunta per tenere i giocatori nel gruppo scelto prima della prima domanda. ‘Mostra la risposta del Gruppo in tempo reale’ mostra sullo schermo le risposte di ogni gruppo mentre l'orologio scorre.

### Personalizzare il marchio dell'app mobile

Quando giochi con l'app QuizXpress Smart Buzzer, fai clic su ‘Personalizza’ per impostare il tuo marchio: i colori, l'immagine di benvenuto (mostrata mentre i giocatori aspettano la prima domanda), l'immagine di sfondo dietro le domande e il logo nel footer. ‘Esporta’ salva la personalizzazione in un file e ‘Importa’ la rilegge, ad esempio su un altro computer; ‘Ripristina’ torna alla personalizzazione di QuizXpress:

![](../assets/images/image329.webp){ width="549" loading=lazy }

## Sezione Controller Mobile Quizmaster

In questa sezione viene presentato il codice QR utilizzato per collegare l'app di controllo remoto al computer.

L'app per controllare il quiz in corso è disponibile per Android e iOS. Si possono trovare qui:

| Mobile Director per Android | <https://play.google.com/store/apps/details?id=com.gameshowcrew.quizxpressdirector> |
|-----------------------------|-------------------------------------------------------------------------------------|
| Mobile Director per iOS     | <https://apps.apple.com/us/app/quizxpress-director/id1493187163>                    |

Nell'app Mobile remote è possibile registrare più computer da controllare. Questi computer vengono visualizzati con il rispettivo ‘Nome Postazione’, che può essere impostato nella sezione Mobile remote. Il nome predefinito è il nome del computer.

Per collegare il telecomando Mobile presenter al computer, aprire l'app Virtual remote e fare clic sul pulsante ‘più’. Sul dispositivo mobile si apre uno scanner di codici QR. Scansionare il codice QR mostrato nella sezione Mobile remote e il nome inserito nel campo ‘Nome Postazione’ verrà aggiunto all'elenco dei computer nell'app Mobile remote.

‘Nuovo Codice’ sostituisce il codice QR con uno nuovo. Fallo quando il codice è stato scansionato da qualcuno che non deve più controllare il tuo quiz: tutte le app di controllo remoto registrate con il vecchio codice devono scansionare quello nuovo.

!!! warning

    Si noti che l'app dispone di un'impostazione del server che deve corrispondere al server selezionato in Quiz Setup. Inoltre, se si utilizza il Wi-Fi, è necessario impostare l'app su ‘Wi-Fi’.

## Altre opzioni – Waiting room

Se si esegue un quiz con QuizXpress Mobile e si desidera un maggiore controllo su chi entra nel gioco, è possibile usare l'impostazione ‘Waiting Room’. Quando questa impostazione è attiva, i giocatori che entrano nel gioco sono inattivi per impostazione predefinita.

Per far entrare i giocatori nel gioco, abilitarli esplicitamente nella scheda Teams di QuizXpress Director. Un esempio è un pub quiz in cui i giocatori devono pagare una piccola quota per partecipare: alla ricezione del pagamento di un giocatore, il Quizmaster può abilitare quel giocatore.
