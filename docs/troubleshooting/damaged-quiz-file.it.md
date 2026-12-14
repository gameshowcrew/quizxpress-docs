# Un file del quiz non si apre

Molto raramente un file del quiz si danneggia, per esempio quando manca la corrente o una chiavetta USB viene estratta mentre il quiz viene salvato o copiato. Quiz Studio e Quiz Show non possono quindi aprire il quiz. QuizXpress aiuta a recuperare il lavoro in due modi.

## Aprire il backup

Ogni volta che si salva un quiz, Quiz Studio conserva prima la versione precedente accanto al file, con l'estensione `.bak`: salvando `Il mio quiz.qx` nella stessa cartella resta anche `Il mio quiz.qx.bak`. Contiene il quiz com'era al penultimo salvataggio.

Quando un quiz non può essere aperto perché il file è danneggiato o vuoto, e il backup è presente, QuizXpress lo segnala, mostra quando è stato salvato il backup e chiede se aprirlo:

- **Quiz Studio** apre il backup come copia, con ‘(backup)’ aggiunto al nome: `Il mio quiz (backup).qx`, nella stessa cartella. Il file danneggiato e il backup stesso restano invariati, quindi è sempre possibile riprovare. Controllare la copia, poi salvarla con il nome desiderato.
- **Quiz Show** riproduce il backup così com'è, in modo che lo show possa continuare.

Fare clic su ‘No’ per lasciare tutto com'è.

!!! note
    Il backup è la versione precedente all'ultimo salvataggio, quindi le modifiche di quell'ultimo salvataggio non ci sono. Se serve il backup, aprirlo presto: il salvataggio successivo dello stesso quiz lo sostituisce.

!!! tip
    Quando si copia un quiz su un altro computer o su una chiavetta USB, copiare anche il file `.bak`. E conservare copie proprie dei quiz importanti, per esempio in una cartella cloud, come descritto in [Suggerimenti e trucchi](../tips-and-tricks.md).

## Impostazioni del quiz tornate ai valori predefiniti

A volte nel file sono danneggiate solo le impostazioni del quiz: i valori predefiniti con cui iniziano le nuove slide. Le slide stesse sono intatte. Quiz Studio apre comunque il quiz, con le impostazioni predefinite, e mostra una barra sotto la barra multifunzione: ‘Non è stato possibile leggere le impostazioni del quiz, che sono tornate ai valori predefiniti.’

Tutte le slide sono come sono state salvate. Controllare le impostazioni del quiz modificate in precedenza, poi salvare il quiz: in questo modo il file viene riparato.

## Se non c'è un backup

Se non viene trovato alcun backup, QuizXpress mostra un messaggio di errore e il quiz non può essere aperto. Cercare un'altra copia del quiz (su una chiavetta USB, in una cartella cloud o in un'e-mail inviata), oppure contattarci inviando il file danneggiato: vedremo cosa si può recuperare.
