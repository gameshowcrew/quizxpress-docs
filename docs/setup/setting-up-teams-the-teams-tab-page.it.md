# Configurare le squadre – la scheda Giocatori/Squadre

Esistono due diverse ‘versioni’ della scheda Giocatori/Squadre: una quando nella scheda ‘Buzzer’ sono selezionati i buzzer Sony e una quando sono selezionati i buzzer Fleetwood Reply o QuizXpress (dispositivi numerati).

## Scheda Giocatori/Squadre – Buzzer Sony { #scheda-teams-buzzer-sony }

Di seguito trovi la scheda Giocatori/Squadre come appare quando sono selezionati i buzzer Sony. Funzionalità:

- Aggiunta e rimozione di squadre

- Indicazione se una squadra partecipa o meno al quiz.

- Assegnazione di avatar alle squadre. In fondo alla pagina delle impostazioni delle squadre, fai clic su ‘Seleziona Directory Avatar...’ per scegliere la cartella con le immagini degli avatar.

- Foto della squadra: ‘Webcam’ apre la finestra della webcam; fai clic su ‘Scatta’ e poi su ‘OK’ per salvare la foto nella cartella degli avatar, così puoi sceglierla come avatar della squadra.

- ‘Reset Giocatori’ toglie a tutte le squadre la spunta di partecipazione al gioco.

In alto nella pagina, ‘Numero di Set buzzer necessari:’ indica quanti set di buzzer ti servono in base al numero di squadre partecipanti dell'elenco.

Un'altra funzione è ‘Giocatori/Squadre Anonime’. In questo caso l'elenco delle squadre/avatar viene ignorato e il processo di accesso è simile a quello dei buzzer Fleetwood Reply. Si usa di solito quando impieghi molti buzzer Sony, poiché la normale procedura di accesso per i buzzer Sony — che associa un buzzer alla volta a una squadra — richiederebbe troppo tempo.

![](../assets/images/image330.webp){ width="605" loading=lazy }

## Scheda Giocatori/Squadre – Pulsantiere QuizXpress { #scheda-teams-keypad-quizxpress }

Nella scheda Giocatori/Squadre definisci i nomi delle squadre/giocatori e i gruppi. Questa scheda non è disponibile quando usi solo Mobile; quando usi Mobile in combinazione con pulsantiere o buzzer, la pagina viene comunque mostrata.

Per tutti i tipi di buzzer tranne i buzzer Sony, il numero di squadre deriva da quanto inserito in ‘Pulsantiere:’ nella scheda ‘Buzzer’. Ad esempio, con 1-50 la scheda ‘Giocatori/Squadre’ mostra un elenco di pulsantiere da 1 a 50 e i nomi predefiniti delle squadre *Squadra 1 … Squadra 50*. Puoi modificare i nomi delle squadre nella seconda colonna dell'elenco.

Come spiegato sopra, per cambiare il numero di squadre devi modificare ‘Pulsantiere:’ nella scheda ‘Buzzer’.

!!! note

    Puoi usare gli avatar anche con i buzzer Reply/QuizXpress. Per farlo, crea immagini (.jpg o .gif) con i nomi delle squadre nella cartella predefinita degli avatar (c:\program files\game show crew\QuizXpress\Data\IQ\Avatars). Ad esempio, per la Squadra A, crea un'immagine chiamata ‘Squadra A.jpg’. I giocatori con pulsantiere mobili possono invece aggiungere una propria immagine del profilo (vedi [Configurare il supporto per le pulsantiere mobili](setting-up-mobile-keypad-support.md#modalita-server)).

Come vedi nell'immagine seguente, sono disponibili vari altri comandi:

- ‘Genera Nomi’: genera rapidamente nomi di squadre con uno schema seguito da un numero. Ad esempio, puoi generare nomi come squadra 1…squadra 50, giocatore 1…giocatore 50, partecipante 1…partecipante 50

- ‘Importa’: importa l'elenco dei nomi delle squadre da Excel o da un file di testo. Per Excel, metti i nomi nella prima colonna del primo foglio; per un file di testo, metti ogni nome su una nuova riga.

- ‘Salva in PDF’: per avere una panoramica delle squadre assegnate a ciascuna pulsantiera, esporta l'elenco in PDF con questo pulsante.

- ‘Gruppi’: per dividere le squadre in gruppi. Maggiori informazioni nella sezione seguente.

> ![](../assets/images/image331.webp){ width="605" loading=lazy }

### Raggruppare le pulsantiere { #raggruppare-i-keypad }

Puoi dividere le squadre in gruppi in Quiz Setup (oppure anche durante l'esecuzione di un quiz, con le diapositive demografiche: vedi [Demografica](../live/starting-a-quiz/the-quiz-screen-voting-everybody-answers.md#demographic)).

Il pulsante ‘Gruppi’ mostra un elenco in cui inserisci i nomi dei gruppi e le relative pulsantiere. Vedi l'immagine seguente:

![](../assets/images/image332.webp){ width="605" loading=lazy }

Con ‘Aggiungi Gruppo’ compare una finestra in cui inserisci il ‘Nome Gruppo’ e le ‘Pulsantiere’ corrispondenti. Con ‘Rimuovi Gruppo’ togli un gruppo.

![Aggiunta di un gruppo](../assets/images/setup-add-group-dialog.webp){ width="400" loading=lazy }

Quando inserisci l'intervallo di pulsantiere per un gruppo (ad esempio ‘1, 2, 3, 10-20’), viene eseguito un controllo per verificare che l'intervallo rientri nell'intervallo di pulsantiere definito nella scheda ‘Buzzer’. In caso contrario, viene mostrato un messaggio di errore.

Le altre impostazioni di questa finestra riguardano il comportamento dei gruppi per le domande di tipo Dito più Veloce e per quelle di votazione.

Le opzioni di ‘Domande Dito più Veloce’ sono:

| **Escludi il gruppo dopo una risposta errata**    | Con questa opzione abilitata, solo il primo giocatore di un gruppo che risponde può rispondere alla domanda. Se la risposta fornita è errata, l'intero gruppo viene bloccato. |
|----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Non escludere il gruppo. Altri membri possono rispondere** | Se la prima persona del gruppo risponde in modo errato, un'altra persona del gruppo può comunque provare.                                                                    |

Le opzioni di ‘Domande Votazione’ sono:

| **Accetta solo la risposta più veloce del gruppo** | Conta solo la prima risposta ricevuta dal gruppo e aggiunge punti al punteggio del gruppo |
|------------------------------------|--------------------------------------------------------------------------------------------|
| **Accetta tutte le risposte del gruppo (Somma punteggio)** | Tutte le risposte vengono accettate e i punti vengono sommati                                      |
| **Accetta tutte le risposte del gruppo (Media punteggio)** | Tutte le risposte vengono accettate e viene calcolata la media dei punti                                    |

#### Mostrare le risposte dei gruppi in tempo reale durante il quiz

Quando abiliti ‘Mostra la risposta del Gruppo in tempo reale’, le risposte di ciascun gruppo vengono mostrate sullo schermo in tempo reale durante il game show.

![](../assets/images/image333.webp){ width="442" loading=lazy }

Mentre il conto alla rovescia procede, per ogni gruppo vedi il numero di giocatori del gruppo e il numero di quelli che hanno risposto finora. Ad esempio, nell'immagine sopra il gruppo HR ha 15 giocatori, dei quali 3 hanno risposto finora.

Al termine del conto alla rovescia, per ogni gruppo vengono mostrati il numero di risposte corrette, il numero di risposte errate e la percentuale di risposte corrette.

![](../assets/images/image334.webp){ width="463" loading=lazy }

### Assegnare dispositivi Galaxy e tabelloni segnapunti ai partecipanti { #assegnare-dispositivi-galaxy-e-tabelle-punteggi-ai-partecipanti }

Quando la licenza QuizXpress include il supporto per i dispositivi Galaxy o per i tabelloni segnapunti, nella scheda Buzzer di QuizXpress Setup compaiono le seguenti opzioni:

![](../assets/images/image335.webp){ width="234" loading=lazy }

Quando abiliti il supporto per Galaxy o per i tabelloni segnapunti, nell'elenco della scheda Giocatori/Squadre compaiono colonne aggiuntive.

![](../assets/images/image336.webp){ width="504" loading=lazy }

Ogni dispositivo Galaxy o tabellone segnapunti ha un ID. In questo elenco, nelle colonne ‘Dispositivo Galaxy’ e ‘Tabellone Segnapunti’, indichi quale ID viene usato per ciascun giocatore.
