# La scheda Giocatori / Squadre

La scheda ‘Giocatori / Squadre’ offre una panoramica di tutti i giocatori o squadre attivi nel sistema. Vedi il nome, l'eventuale gruppo, la pulsantiera assegnata, il punteggio, l'ultima risposta, il tempo totale impiegato per rispondere e se il giocatore è abilitato. I giocatori sono ordinati per punteggio; a parità di punteggio conta il tempo totale impiegato in tutte le domande. Fai clic sull'intestazione di una colonna per ordinare in base a quella colonna.

![](../../assets/images/image443.webp){ width="592" loading=lazy }

Due colonne compaiono solo quando servono:

- **Avatar** – l'immagine del profilo scelta dal giocatore su un buzzer mobile o web. Passa il mouse su un'immagine per vederla più grande, con sotto il pulsante ‘Rifiuta l'avatar’.
- **Ticket** – il biglietto di ogni giocatore, se [vendi biglietti](../using-mobile-keypads/making-money-by-selling-tickets.md) per la sessione.

## Trovare un giocatore { #finding-a-player }

Se i giocatori sono molti, usa i campi di ricerca sopra l'elenco: ‘Cerca giocatori…’ filtra per nome, ‘Cerca gruppi…’ per gruppo. Scrivi una parte del testo; maiuscole e minuscole non contano. Per una ricerca più precisa, scrivi un'espressione regolare tra barre: ad esempio, `/^[^0-9]*$/` trova i nomi senza numeri. Quando un filtro è attivo, la barra mostra quanti giocatori sono visibili, ad esempio ‘3 di 20’. Premi Esc o fai clic sul pulsante di cancellazione per mostrare di nuovo tutti i giocatori.

## Barra degli strumenti { #toolbar }

- **Aggiorna** – ricarica l'elenco.
- **Disabilita** / **Abilita** – disabilita o abilita i giocatori selezionati. Un giocatore disabilitato non può rispondere, ma resta nelle panoramiche dei punteggi.
- **Disabilita Altri** – disabilita tutti gli altri giocatori, così possono rispondere solo quelli selezionati.
- **Modifica Giocatore** – modifica il giocatore selezionato nella finestra ‘Modifica Dati Giocatore/Squadra’ (vedi sotto). Un doppio clic sul giocatore fa lo stesso. Con più giocatori selezionati si apre la finestra di modifica multipla (vedi sotto).
- **Aggiungi Giocatore** – aggiunge un giocatore o una squadra durante il quiz, con la stessa finestra. È utile quando arriva un nuovo giocatore a show già iniziato. Se la pulsantiera è fuori dall'intervallo configurato per il ricevitore (ad esempio la pulsantiera 105 con la configurazione ‘1-100’), Director propone di estendere l'intervallo; il ricevitore viene poi riavviato.
- **Elimina Giocatore** – elimina il giocatore o la squadra selezionati. A differenza della disabilitazione, l'eliminazione è definitiva: il giocatore non compare più nelle panoramiche dei punteggi.
- **Annulla Ultima Domanda** – annulla le modifiche ai punteggi dell'ultima domanda, ad esempio se il quiz contiene un errore.
- **Modifica Punteggi** – modifica in una tabella i punteggi di tutti i giocatori:

    ![](../../assets/images/image446.webp){ width="229" loading=lazy }

- **Reset Punteggi** – azzera tutti i punteggi e il tempo totale impiegato.
- **Importa** – importa i giocatori, i loro punteggi e, se vuoi, le loro pulsantiere da una sessione precedente. È disponibile solo nella schermata di benvenuto. Dopo l'importazione la schermata di registrazione viene saltata.
- **Mostra Cartella Bingo** – durante un round Bingo, mostra la cartella del giocatore selezionato. Le caselle giocate sono segnate in verde; non puoi vedere quali caselle ha segnato il giocatore.

    ![](../../assets/images/image445.webp){ width="201" loading=lazy }

## Modificare un giocatore { #editing-a-player }

La finestra ‘Modifica Dati Giocatore/Squadra’ contiene ‘Nome’, ‘Gruppo’, ‘Pulsantiera’ e ‘Punteggio’ del giocatore, i numeri di ‘Dispositivo Galaxy’ e ‘Tabellone Segnapunti’ (disponibili solo se i dispositivi Galaxy o i tabelloni segnapunti wireless sono abilitati) e le ‘Note’ (quelle inserite per la squadra in Quiz Setup). La pulsantiera di un giocatore mobile non si può cambiare.

![](../../assets/images/image444.webp){ width="355" loading=lazy }

## Modificare più giocatori insieme { #editing-several-players-at-once }

Seleziona più giocatori con Maiusc+clic o Ctrl+clic, poi fai clic su ‘Modifica Giocatore’ per aprire la finestra di modifica multipla:

![](../../assets/images/image447.webp){ width="478" loading=lazy }

Scrivi il nome di un gruppo (o scegline uno esistente dall'elenco) per inserire nel gruppo i giocatori selezionati, oppure compila ‘Aggiungi Punteggio’ per aggiungere o togliere punti a tutti.

## Menu contestuale { #context-menu }

Fai clic con il pulsante destro su un giocatore per questi comandi:

- **Abilita**, **Disabilita**, **Disabilita Altri**, **Abilita Tutti** (abilita tutti i giocatori).
- **Modifica**, **Elimina**.
- **Aggiungi Punti** / **Sottrai Punti** – ognuno con un sottomenu di valori predefiniti (1, 2, 5, 10, 25, 50, 100), utile per attività al di fuori del quiz. Dopo che hai usato un valore, lo trovi anche direttamente in cima al menu (ad esempio ‘Aggiungi 5 Punti’), come scorciatoia.
- **Aggiungi Punti e Anima** / **Sottrai Punti e Anima** – come sopra, ma con un grande segno di spunta verde o una grande croce rossa al centro dello schermo del quiz.
- **Vota** – mentre è in corso il countdown di una domanda a scelta multipla: inserisce una risposta per il giocatore, ad esempio per un test.
- **Buzz-in!**, **Buzz & Corretto**, **Buzz & Sbagliato** – mentre è in corso il countdown di una domanda aperta (Dito più Veloce): prenota il giocatore e, se vuoi, giudica subito la risposta.
- **Presa in giro AI Gentile** / **Presa in giro AI Cattiva** – per divertirsi un po', l'AI prende in giro pubblicamente un giocatore dopo una risposta sbagliata, con garbo o con tutta la cattiveria di cui un'AI è capace. Tiene conto della domanda, del nome del giocatore e della risposta sbagliata, e viene letta ad alta voce con una voce generata dall'AI.
- **Rifiuta l'avatar** – rimuove l'immagine del profilo del giocatore, che può sceglierne una nuova.
- **Blocca avatar** – rimuove l'immagine del profilo e ignora quelle nuove di questo giocatore.

!!! note
    La presa in giro AI richiede 5 crediti AI (disponibili nel nostro shop) e una connessione a Internet funzionante.
