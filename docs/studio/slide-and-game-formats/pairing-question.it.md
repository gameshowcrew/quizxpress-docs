# Domanda di Abbinamento

In una Domanda di Abbinamento, i giocatori associano etichette di testo a immagini (ad esempio paesi a bandiere o marchi a loghi). Sul buzzer mobile appare così:

| ![](../../assets/images/image46.webp){ width="159" loading=lazy } | ![](../../assets/images/image47.webp){ width="161" loading=lazy } | ![](../../assets/images/image48.webp){ width="160" loading=lazy } |
|--------------------------------------------------------------------------------|--------------------------------------------------------------------------------|--------------------------------------------------------------------------------|

Per creare questo tipo di domanda, selezionare un modello con almeno *tre* segnaposto per immagini e impostare la ‘Tipologia Domanda’ su ‘Domanda di Abbinamento’. Quindi assegnare l'etichetta appropriata a ciascuna immagine:

![](../../assets/images/image49.webp){ loading=lazy }

In alternativa, è possibile usare il Quiz Wizard.

![](../../assets/images/image50.webp){ width="390" loading=lazy }

Quindi compilare le etichette e selezionare le immagini corrispondenti:

![](../../assets/images/image51.webp){ width="390" loading=lazy }

Fare clic su **Avanti >** e completare la procedura guidata per creare la Domanda di Abbinamento.

## Domande Hotspot { #hotspot-questions }

Con questo tipo di domanda, il giocatore deve contrassegnare un punto (o più punti) su un'immagine, e la risposta è corretta quando quel punto (o quei punti) ricade nell'area contrassegnata come corretta dall'autore del quiz.

Ad esempio, se si vuole che i giocatori trovino la Francia su una mappa, si sceglie un modello con una sola immagine:

![](../../assets/images/image52.webp){ width="602" loading=lazy }

Impostare la ‘Modalità Input’ su ‘Hotspot’:

![](../../assets/images/image53.webp){ width="251" loading=lazy }

Quindi inserire l'immagine di una mappa nel segnaposto e modificare le aree hotspot con l'**Editor Hotspot** (fare clic con il pulsante destro del mouse sull'immagine e selezionare **Modifica Hotspot**):

![](../../assets/images/image54.webp){ loading=lazy }Ora contrassegnare l'area che costituisce la risposta corretta (qui in rosso). Le forme di area supportate comprendono aree rettangolari, ellittiche e a mano libera.

È possibile definire più aree corrette:![](../../assets/images/image55.webp){ width="602" loading=lazy }

Con più aree, nell'app Smart Buzzer appare così:

![](../../assets/images/image56.webp){ width="185" loading=lazy }

Sullo schermo del quiz l'immagine rivelerà la risposta corretta in questo modo:

![](../../assets/images/image57.webp){ loading=lazy }

### Punteggio con più aree

Quando un'immagine ha più di un'area, la proprietà ‘Valutazione aree interattive’ della diapositiva stabilisce come vengono valutati gli indicatori di un giocatore:

- **‘Corrispondenza parziale’** (predefinita): i giocatori ricevono punti per la parte delle aree che hanno trovato. Con quattro aree e 100 punti, trovarne due vale 50 punti. Un'area conta una sola volta, indipendentemente dal numero di indicatori che contiene.
- **‘Corrispondenza esatta’**: i giocatori ricevono i punti solo se trovano tutte le aree, senza alcun indicatore altrove. Qualsiasi altro risultato non dà punti.
- **‘Giuste meno sbagliate’**: i giocatori ricevono punti per le aree che hanno trovato, e ogni indicatore sbagliato annulla un'area trovata. Con quattro aree e 100 punti, tre aree trovate e un indicatore sbagliato valgono 50 punti. Tralasciare una risposta dubbia non costa nulla, tirare a indovinare sì. Un secondo indicatore nella stessa area conta come sbagliato.

La procedura guidata del quiz offre la stessa scelta nella pagina hotspot, non appena vengono disegnate due o più aree.

!!! note

    Con ‘Corrispondenza parziale’, un giocatore che inserisce più indicatori di quante siano le aree ottiene un punteggio più basso (per evitare risposte tirate a caso con molti indicatori).

!!! tip

    Per una domanda come “tocca tutti i 4 mammiferi” con dieci immagini, usare ‘Giuste meno sbagliate’. Con ‘Corrispondenza parziale’ un giocatore che contrassegna tutte e dieci le immagini ottiene comunque 40 dei 100 punti; con ‘Giuste meno sbagliate’ non ottiene nulla.

Con una sola area, i giocatori inseriscono un solo indicatore e tutte le impostazioni lo valutano allo stesso modo.
