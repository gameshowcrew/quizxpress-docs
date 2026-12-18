# Il controllo di avvio

A ogni avvio di un quiz, QuizXpress Live controlla prima di tutto il quiz, le impostazioni e il computer, per evitare sorprese durante lo show. Se è tutto a posto, non vedi nulla. Se vengono trovati dei problemi, la finestra del controllo di avvio li elenca, con la diapositiva a cui si riferiscono (o ‘-’ se riguardano tutto il quiz). I messaggi effettivi possono essere diversi da quelli dell'esempio:

![](../../assets/images/image401.webp){ width="591" loading=lazy }

## Che cosa viene controllato { #what-is-checked }

Tra i controlli ci sono:

- **File**: i suoni e i video collegati; la musica, il logo, il video di benvenuto, le immagini della presentazione e le cartelle impostate in Quiz Setup; la cartella dei punteggi.
- **Il quiz**: un Tabellone Trivia, un Trivia Ladder o un round Bingo insieme a ‘Domande Casuali’ in Quiz Setup, la diapositiva dopo una Scommessa, una domanda Testuale o con Lettera Iniziale senza risposta corretta, una domanda a cui il sistema di buzzer non può rispondere, font e stili mancanti, un quiz in due lingue che non è in formato 4:3.
- **La licenza**: il sistema di buzzer, le pulsantiere mobili e il Bingo selezionati in Quiz Setup devono essere compresi nella tua licenza.
- **Il computer**: la riproduzione dei suoni, il volume di QuizXpress Live nel mixer del volume di Windows (disattivato o molto basso), lo spazio libero su disco, la connessione a Internet se usi le pulsantiere mobili via Internet, una rete locale per il server Wi-Fi locale e le voci di sintesi vocale non installate.
- **Impostazioni**: il [menu del Quizmaster](../controlling-the-quiz.md#menu-di-aiuto-del-conduttore-del-quiz). Se è attivato in Quiz Setup, il controllo di avvio ti avvisa e lo disattiva per questo show, perché il pubblico lo vedrebbe. Puoi comunque aprirlo con F1. In un test avviato da Studio il menu resta attivo.

## Ignora, Esci o Modifica Skin { #ignore-quit-or-edit-skin }

Ogni problema ha un'icona che ne indica la gravità:

- **Avviso** o **errore**: puoi continuare con ‘Ignora’, oppure fermarti con ‘Esci’ e risolvere prima il problema. Se continui in presenza di avvisi o errori, durante lo show possono verificarsi problemi o comportamenti imprevisti.
- **Errore grave**: il quiz non può essere eseguito, quindi ‘Ignora’ è disattivato e puoi solo scegliere ‘Esci’. Succede, ad esempio, quando il sistema di buzzer o le pulsantiere mobili non sono compresi nella licenza, quando ‘Domande Casuali’ è attivo in un quiz con un Tabellone Trivia, un Trivia Ladder o un round Bingo, o quando uno skin personalizzato fa riferimento a una cartella che non esiste.

Se usi uno skin personalizzato, il pulsante ‘Modifica Skin’ apre il file dello skin nel Blocco note, così puoi correggerlo subito. Vedi [Skinning](../../advanced/skinning/index.md).

!!! note
    Con l'opzione della riga di comando `-suppressdialogs` la finestra del controllo di avvio non compare: i problemi vengono scritti nel file di log e il quiz parte. Vedi [Opzioni della riga di comando](../command-line-options.md).
