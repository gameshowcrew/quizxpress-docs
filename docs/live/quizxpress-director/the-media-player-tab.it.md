# La scheda Media Player

Questa scheda di Director mostra il lettore multimediale di QuizXpress. Con il lettore multimediale puoi:

- Avviare un video a schermo intero sullo schermo principale

- Mostrare un’immagine a schermo intero sullo schermo principale

- Avviare la riproduzione di un file MP3

- Presentare un'immagine o un video promozionale sui dispositivi mobili con ‘Mostra su Mobile’ (file fino a 5 MB, vedi [Promozioni](../using-mobile-keypads/using-the-mobile-apps.md#promozioni))

- Riprodurre di nuovo/riprendere il video della diapositiva corrente

- Riprodurre di nuovo/riprendere l’audio della diapositiva corrente

- Regolare il volume del lettore del quiz

- Gestire un elenco di file multimediali

- Riprodurre file con un clic dalla [Sound Board](#la-console-dei-suoni)

Quando aggiungi file all'elenco, questi vengono in realtà copiati nella cartella locale dei dati dell’applicazione QuizXpress (percorso in Esplora risorse: %AppData%\QuizXpress\Media). In questo modo si evitano problemi se i file originali vengono spostati, eliminati, ecc. Pertanto, se elimini un file dall'elenco, esso viene eliminato dall’archivio di QuizXpress, ma il file originale resta intatto.

![](../../assets/images/image454.webp){ width="605" loading=lazy }

## Cercare nell’elenco

Con molti file multimediali, usa il campo di ricerca sopra l'elenco per trovarne uno rapidamente. Scrivi parte del nome di un file e l'elenco mostra solo i file che lo contengono, ad esempio 'chris' trova sia 'Chris Rea - Driving home for christmas' sia 'Band Aid 30 - Do They Know It's Christmas'. Maiuscole e minuscole non hanno importanza. Premi Esc o svuota il campo per mostrare di nuovo tutti i file.

![Elenco multimediale filtrato con il campo di ricerca](../../assets/images/media-player-search.webp){ width="605" loading=lazy }

Mentre scrivi nel campo di ricerca, tasti come Spazio, 'C' e 'S' vengono inviati al campo e non attivano le scorciatoie di Director. La ricerca filtra soltanto l’elenco; la Sound Board conserva tutti i suoi pad.

## La Sound Board { #la-console-dei-suoni }

Accanto all’elenco, la scheda Media Player dispone di una Sound Board: una griglia di pad colorati e luminosi, come i launch pad usati dai DJ. Con un clic su un pad riproduci il suo audio, video o immagine, così jingle, applausi e musiche di ingresso sono sempre a portata di mano.

![Sound Board con un pad in riproduzione e un pad in pausa](../../assets/images/media-player-sound-board.webp){ loading=lazy }

- Il pad in riproduzione si illumina e mostra il tempo rimanente e una barra di avanzamento. Un pad in pausa mostra un simbolo di pausa.
- Fai di nuovo clic su un pad in riproduzione per fermarlo.
- I pad inattivi mostrano la durata del loro file.
- Fai clic su un pad vuoto per scegliere un file.
- Se il file di un pad non si trova più nella cartella multimediale, il pad lo segnala.

Facendo clic su un pad selezioni anche il suo file nell’elenco, quindi i pulsanti di riproduzione, pausa, stop e riavvolgimento della barra degli strumenti agiscono su quel file.

### Mostrare l’elenco, la Sound Board o entrambi { #mostrare-lelenco-la-console-dei-suoni-o-entrambi }

Usa i pulsanti ‘Elenco’ e ‘Sound Board’ a destra della barra degli strumenti per mostrare l’elenco, la Sound Board o entrambi affiancati. Almeno uno dei due è sempre visibile. Quando sono mostrati entrambi, trascina il divisore tra i due per dare più spazio all’uno o all’altro. Director ricorda la tua scelta.

### Collocare i file sui pad

La prima volta che apri la Sound Board, viene riempita automaticamente con i tuoi file multimediali. Per organizzarla tu:

- Trascina un file dall'elenco su un pad.
- Trascina i file direttamente da Esplora file di Windows su un pad. Vengono aggiunti all’elenco multimediale (copiati nella cartella multimediale, come con ‘Aggiungi File’) e collocati su quel pad. Se rilasci più file, gli altri vanno sui pad vuoti successivi.
- Trascina un pad su un altro per scambiarli.

Dopo che hai modificato la Sound Board, i nuovi file multimediali non vengono più aggiunti automaticamente. Usa ‘Riempi i pulsanti vuoti con i file multimediali’ (vedi sotto) per aggiungerli.

![Sound Board accanto all’elenco, con il menu del pad](../../assets/images/media-player-sound-board-menu.webp){ loading=lazy }

### Opzioni dei pad e della Sound Board { #opzioni-dei-pad-e-della-console }

Fai clic con il pulsante destro del mouse su un pad per:

- ‘Riproduci’ o ‘Arresta’: avviarlo o fermarlo.
- ‘File’: scegliere quale file multimediale viene riprodotto dal pad. Oltre ai file multimediali, un pad può anche controllare l’audio o il video della diapositiva corrente (‘Diapositiva Audio’ e ‘Diapositiva Video’).
- ‘Etichetta’: assegnare al pad un nome breve, ad esempio ‘Applausi’ invece di un lungo nome di file. Lascialo vuoto per mostrare di nuovo il nome del file.
- ‘Colore’: scegliere un colore, oppure ‘Automatico’ per colorare i pad per colonna.
- ‘Svuota pulsante’: rimuovere il file dal pad. Il file resta nell’elenco multimediale.

Lo stesso menu, disponibile anche facendo clic con il pulsante destro sulla Sound Board attorno ai pad, offre opzioni per l’intera Sound Board:

- ‘Dimensioni griglia’: da 3 × 4 fino a 8 × 8 pad. I pad mantengono la loro posizione quando cambi le dimensioni.
- ‘Clic su un pulsante in riproduzione’: scegliere se un clic su un pad in riproduzione lo ferma (impostazione predefinita), lo riavvia oppure lo mette in pausa e lo riprende.
- ‘Riempi i pulsanti vuoti con i file multimediali’: colloca sui pad vuoti i file multimediali che non sono ancora sulla Sound Board.
- ‘Svuota tutti i pulsanti’: svuota la Sound Board. I file multimediali vengono conservati.

!!! note
    La Sound Board è memorizzata su questo computer, accanto alla cartella multimediale (%AppData%\QuizXpress\SoundBoard.xml), quindi sarà ancora presente la prossima volta che esegui uno show. Quando elimini un file dall’elenco multimediale, esso viene rimosso anche dai suoi pad.
