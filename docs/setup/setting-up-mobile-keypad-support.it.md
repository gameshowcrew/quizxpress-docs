# Configurare il supporto per le pulsantiere mobili

QuizXpress supporta l'uso di telefoni cellulari e tablet come dispositivi di input. I giocatori possono connettersi con un normale browser web oppure usare la nostra app Smart Buzzer per Android e iOS. Per attivare questa funzione ti serve una licenza che supporti le pulsantiere mobili.

Per abilitare il supporto per le pulsantiere mobili, spunta prima la casella ‘Abilita Supporto Dispositivi Mobili’. Compaiono allora tre sezioni da configurare:

## Modalità server

Esistono due modi per eseguire il sistema con le pulsantiere mobili:

1)  ‘Server Remoto’: usi uno dei nostri server cloud (serve una connessione a Internet sia a te sia ai giocatori, che possono partecipare da tutto il mondo)

2)  ‘Wi-Fi Locale (senza server)’: usi un router Wi-Fi locale collegato al tuo portatile (non serve alcuna connessione a Internet, ma tutti i giocatori devono trovarsi nello stesso luogo per connettersi al router)

![](../assets/images/image324.webp){ width="455" loading=lazy }

Sono disponibili diverse opzioni:

- **Modalità Headless (riproduce tutto sui dispositivi mobili)** – da usare quando non hai uno schermo esterno o un proiettore e vuoi che i giocatori giochino solo sul proprio dispositivo mobile. In questo caso i Moduli Gioco e le domande video non sono supportati. In modalità Headless, sul computer viene mostrata solo la schermata di Director con un riproduttore del quiz integrato (per maggiori informazioni su Director, vedi [QuizXpress Director](../live/quizxpress-director/index.md)).

- **Mostra Immagini sui Dispositivi Mobili** – Indica se le immagini vengono inviate anche all'app Smart Buzzer / all'app browser buzzerpad (durante il quiz puoi attivare o disattivare questa opzione nelle impostazioni dei dispositivi mobili di Director).

- **Abilita la Sala d’Attesa (disabilita la registrazione automatica dei giocatori)** – quando è attiva, tutti i giocatori mobili vengono disabilitati subito dopo la registrazione e non possono partecipare al quiz, anche se il loro dispositivo mostra le domande. Devi prima abilitare ogni giocatore in Director. Usala, ad esempio, quando i giocatori devono pagare una quota d'ingresso prima di poter partecipare.

- **Abilita Moderazione Nomi Squadre** – quando è abilitata, il server buzzerpad analizza i nomi dei giocatori alla ricerca di parolacce da un elenco predefinito (attualmente solo in olandese, inglese e francese) e le sostituisce con ‘#####’.

- **Consenti Immagini Profilo** – i giocatori possono aggiungere un'immagine del profilo quando entrano nel quiz. Quiz Show la mostra nelle classifiche, nel pannello del Dito più Veloce e nella schermata dei punti bonus.

## Raccolta dati con i campi personalizzati

Il sistema può raccogliere dati dai singoli giocatori in una schermata che compare dopo la connessione al quiz. Configuri qui in Quiz Setup i campi da raccogliere, e i dati raccolti sono disponibili dopo il quiz nel file di output di Analyzer.

![](../assets/images/image325.webp){ width="449" loading=lazy }

Fai clic su ‘Modifica i campi di raccolta dati’ per aprire l'elenco dei campi. Per aggiungere un campo, fai clic su ‘Aggiungi’ e inserisci i dettagli nel popup del campo personalizzato. Con ‘Modifica’, ‘Rimuovi’, ‘Su’ e ‘Giù’ modifichi l'elenco.

![](../assets/images/image326.webp){ width="296" loading=lazy }

Quando il giocatore si connette, gli viene presentata una schermata di inserimento dati, come nel seguente esempio:

![](../assets/images/image327.webp){ width="211" loading=lazy }

## Server e test della connettività

Quando usi la modalità ‘Server Remoto’, puoi scegliere il server che ospita la sessione del quiz con il pulsante ‘Configura Proxy / Server’. Il server predefinito è [www.buzzerpad.com](http://www.buzzerpad.com). Questo server si trova negli Stati Uniti. Per una latenza inferiore scegli [www.buzzerpad.eu](https://www.buzzerpad.eu) in Europa o [www.buzzerpad.au](https://www.buzzerpad.au) in Australia e nell'area Asia-Pacifico.

Nella stessa finestra puoi spuntare ‘Connessione via Server Proxy’ se la tua rete raggiunge Internet solo attraverso un proxy, e inserirne l'URL, il nome utente e la password.

Fai clic su ‘Test Connettività’ per verificare la connessione con il server prima dell'inizio del quiz. Il test mostra il server, lo stato della connessione, la latenza e l'ultimo errore, se c'è. Un grafico scorrevole mostra i tempi di ping dell'ultimo minuto; il periodo in cui la connessione era assente è segnato in rosso. Lascia aperto il test per un po' per vedere se la connessione è stabile.

## Sezione Pulsantiere mobili { #sezione-mobile-keypad }

Qui configuri l'intervallo di pulsantiere che possono connettersi al quiz. Puoi cambiare l'intervallo anche durante il quiz, nella scheda Mobile di [QuizXpress Director](../live/quizxpress-director/the-mobile-tab.md). Per impostazione predefinita, quando abiliti il supporto per le pulsantiere mobili, il campo ‘Nr. Dispositivi Mobili:’ viene compilato con gli ID da 1 fino al numero massimo di giocatori consentito dalla licenza.

Se hai già un kit di buzzer o pulsantiere, puoi estenderlo con giocatori che giocano su pulsantiere mobili. In questo caso, quando abiliti il supporto per le pulsantiere mobili, compare un campo ‘Nr. Dispositivi Mobili:’ che parte dal più alto ID di pulsantiera o buzzer definito nella scheda Buzzer. Il numero massimo in questo caso è quello consentito dalla licenza.

Esempio: nella scheda Buzzer indichi che giochi con le pulsantiere QuizXpress 1-20. Nella scheda Mobile abiliti il supporto per le pulsantiere mobili. Se hai una licenza Ultimate 50 (fino a 50 giocatori), il campo ‘Nr. Dispositivi Mobili:’ viene compilato con 21-50.

### Giocare in gruppi

Se vuoi che il pubblico gareggi in gruppi con i dispositivi mobili, devi predefinire un elenco di gruppi. Quando un giocatore si connette al quiz, sul suo dispositivo gli viene chiesto di selezionare il gruppo per cui giocare.

Il pulsante ‘Gruppi’ apre una finestra in cui configuri i gruppi e il loro comportamento:

![](../assets/images/image328.webp){ width="298" loading=lazy }

Aggiungi e rimuovi i gruppi con ‘Aggiungi Gruppo’ e ‘Rimuovi Gruppo’, oppure fai clic su ‘Importa Gruppi’ per leggere i nomi dei gruppi da un file Excel (prima colonna del primo foglio) o da un file di testo (un nome per riga). Nella sezione inferiore definisci il comportamento per le domande di tipo Dito più Veloce e per quelle di votazione (le opzioni sono descritte in [Raggruppare le pulsantiere](setting-up-teams-the-teams-tab-page.md#raggruppare-i-keypad)). Con ‘Permetti ai giocatori di cambiare gruppo’ spuntato, un giocatore che rientra dopo l'inizio del quiz può scegliere un altro gruppo; togli la spunta per tenere i giocatori nel gruppo scelto prima della prima domanda. ‘Mostra la risposta del Gruppo in tempo reale’ mostra sullo schermo le risposte di ogni gruppo mentre l'orologio scorre.

### Personalizzare il marchio dell'app mobile

Quando giochi con l'app QuizXpress Smart Buzzer, fai clic su ‘Personalizza’ per impostare il tuo marchio: l'immagine di benvenuto (mostrata mentre i giocatori aspettano la prima domanda), l'immagine di sfondo dietro le domande e il logo nel footer. ‘Esporta’ salva la personalizzazione in un file e ‘Importa’ la rilegge, ad esempio su un altro computer; ‘Ripristina’ torna alla personalizzazione di QuizXpress:

![](../assets/images/image329.webp){ width="549" loading=lazy }

## Sezione Controller Mobile Quizmaster

In questa sezione trovi il codice QR che serve a collegare l'app di controllo remoto al computer.

L'app per controllare il quiz in corso è disponibile per Android e iOS. La trovi qui:

| Mobile Director per Android | <https://play.google.com/store/apps/details?id=com.gameshowcrew.quizxpressdirector> |
|-----------------------------|-------------------------------------------------------------------------------------|
| Mobile Director per iOS     | <https://apps.apple.com/us/app/quizxpress-director/id1493187163>                    |

Nell'app di controllo remoto puoi registrare più computer da controllare. Ogni computer compare con il suo ‘Nome Postazione:’, che imposti in questa sezione. Il nome predefinito è il nome del computer.

Per collegare l'app al computer, aprila e tocca il pulsante ‘più’: sul dispositivo mobile si apre uno scanner di codici QR. Scansiona il codice QR mostrato in questa sezione: il nome inserito in ‘Nome Postazione:’ viene aggiunto all'elenco dei computer dell'app.

‘Nuovo Codice’ sostituisce il codice QR con uno nuovo. Fallo quando il codice è stato scansionato da qualcuno che non deve più controllare il tuo quiz: tutte le app di controllo remoto registrate con il vecchio codice devono scansionare quello nuovo.

!!! warning

    L'app ha un'impostazione del server che deve corrispondere al server scelto in Quiz Setup. Inoltre, se usi il Wi-Fi locale, devi impostare l'app su ‘Wi-Fi’.

## Altre opzioni – Sala d'attesa { #altre-opzioni-waiting-room }

Se esegui un quiz con QuizXpress Mobile e vuoi più controllo su chi entra nel gioco, usa la sala d'attesa. Quando questa impostazione è attiva, i giocatori che entrano nel gioco sono inattivi per impostazione predefinita.

Per far entrare i giocatori nel gioco, abilitali uno per uno nella scheda ‘Giocatori / Squadre’ di QuizXpress Director. Un esempio è un pub quiz in cui i giocatori devono pagare una piccola quota per partecipare: quando un giocatore ha pagato, lo abiliti.
