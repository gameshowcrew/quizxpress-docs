# Monetizzare vendendo biglietti

Con i biglietti elettronici possono partecipare al quiz solo i giocatori che hanno un codice valido. Funziona con la pulsantiera web su buzzerpad e con l'app Smart Buzzer, ad esempio per guadagnare con i quiz (anche online).

Della vendita dei biglietti ti occupi tu. Esistono diversi plugin per vendere biglietti nel tuo negozio online, oppure puoi usare una piattaforma di biglietteria come <https://www.tickettailor.com/>. A QuizXpress basta un semplice file di testo con i codici dei biglietti.

## Il file dei biglietti { #the-tickets-file }

1. Crea un file di testo chiamato *tickets.txt* nella stessa cartella del quiz. (Se Windows nasconde le estensioni e il file finisce per chiamarsi *tickets.txt.txt*, funziona lo stesso.)
2. Scrivi un biglietto per riga. Maiuscole e minuscole non contano.
3. Avvia Quiz Show: all'inizio del quiz invia i biglietti al server.

Una riga può avere fino a tre parti, separate da una virgola, un punto e virgola o uno spazio:

| Riga | Significato |
|---|---|
| `AG1234F` | Un biglietto per un solo giocatore. |
| `AG1234F, 5` | Un biglietto che 5 giocatori possono usare contemporaneamente. |
| `AG1234F, 5, Marketing` | Un biglietto per 5 giocatori, che vengono inseriti nel gruppo ‘Marketing’. |

Le righe che iniziano con `//` sono commenti e le righe vuote vengono saltate. Dato che anche lo spazio separa le parti, i nomi dei gruppi nel file non possono contenere spazi: una riga con più di tre parti viene saltata.

Esempio:

```
// biglietti venduti il 12 dicembre
AG1234F
BK5521Q, 2
TEAM01, 6, Marketing
TEAM02, 6, Vendite
```

Un biglietto può essere usato da un solo giocatore alla volta (o dal numero di giocatori indicato nella riga), quindi i giocatori non possono condividerlo. Chi esce e rientra con lo stesso telefono conserva il proprio biglietto.

## Gruppi dai biglietti { #groups-from-tickets }

Un biglietto con un gruppo inserisce automaticamente il giocatore in quel gruppo, senza che debba sceglierlo. Questo vale se non hai definito gruppi in Quiz Setup. Se invece li hai definiti (vedi [Giocare in gruppi](../../setup/setting-up-mobile-keypad-support.md#giocare-in-gruppi)), i giocatori scelgono il gruppo da soli, nella stessa finestra in cui inseriscono il biglietto.

## Che cosa vedono i giocatori { #what-players-see }

Quando un giocatore tocca ‘GO’, il telefono chiede il biglietto: ‘Ticket necessario’, *Questo quiz richiede un ticket di accesso. Per favore inserisci il tuo ticket:*. Con i gruppi, la finestra si chiama ‘Ticket e Squadra’ e contiene anche l'elenco dei gruppi.

- Se il biglietto non è nel file, compare *Questo ticket non è valido. Assicurati di aver inserito il ticket corretto.* Dopo troppi tentativi sbagliati, il giocatore deve aspettare prima di riprovare.
- Se il biglietto è già usato dal numero massimo di giocatori, compare *Questo ticket è già in uso da*, seguito dal nome del giocatore e dal numero della pulsantiera.

Puoi anche inserire il biglietto nel link alla pulsantiera web (`ticket=AG1234F`) o mostrare un campo per il biglietto nella schermata di accesso (`tickets=1`). Vedi [Personalizzazione del sito web buzzerpad](branding-the-buzzerpad-website.md#customizing-with-url-parameters).

Il biglietto usato da ogni giocatore compare nella colonna ‘Ticket’ della [scheda Giocatori / Squadre](../quizxpress-director/the-teams-view.md) di QuizXpress Director e anche nei risultati di Analyzer.

## Aggiornare i biglietti durante il quiz { #updating-the-tickets-during-the-quiz }

Puoi aggiungere biglietti mentre il quiz è in corso, ad esempio se ne vendi all'ultimo momento:

1. Salva la nuova versione di *tickets.txt*.
2. In QuizXpress Director apri la scheda Mobile e fai clic su ‘Aggiorna i Tickets’.

Quiz Show conferma con ‘Caricati *n* tickets sul server.’
