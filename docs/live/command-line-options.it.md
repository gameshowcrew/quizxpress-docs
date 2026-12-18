# Opzioni della riga di comando

Puoi avviare QuizXpress Live (‘Quiz Show.exe’ nella cartella del programma QuizXpress) da una finestra di comando, da un file batch o da un collegamento, indicando il file del quiz e una o più opzioni. Scrivi le opzioni esattamente come indicato, in minuscolo, ognuna preceduta da un trattino. Metti tra virgolette doppie i valori che contengono spazi.

Ad esempio, per avviare un quiz a schermo intero in una finestra senza bordi:

```
"Quiz Show.exe" -windowed -borderless "C:\I miei quiz\quiz1.qx"
```

## Avvio dello show

| Opzione | Che cosa fa |
|---|---|
| `-quickstart` | Salta la schermata di benvenuto e la schermata Countdown. |
| `-startwith=<n>` | Avvia il quiz dalla diapositiva numero n, contando da 1. Ad esempio, `-startwith=5` parte dalla quinta diapositiva. |
| `-settingsfile=<file>` | Carica le impostazioni da questo file invece di quelle attuali di Quiz Setup. È utile per passare facilmente da una configurazione all'altra, ad esempio con squadre diverse, salvate con il pulsante ‘Esporta’ di [Quiz Setup](../setup/index.md). |
| `-preferredskin=<nome>` | Indica lo skin da usare quando in Quiz Setup è scelto ‘Lascia scegliere a Quiz Show’. Studio passa lo skin preferito del quiz. Uno skin scelto in Quiz Setup ha sempre la precedenza. |
| `-language=<0, 1 o 2>` | Per un quiz in due lingue: 0 mostra entrambe le lingue, 1 solo la principale, 2 solo la secondaria. Ha la precedenza su ‘Lingua mostrata’ nella [scheda Schermate](../setup/customizing-the-look-the-screens-tab-page.md) di Quiz Setup. |
| `-nosnapshot` | Non scrive lo snapshot di ripristino e non propone di riprendere da uno precedente. Vedi [Modalità di ripristino](../advanced/quizxpress-live-recovery-mode.md). |
| `-production` | Avvia il quiz in produzione, come fa ‘Avvia Produzione’ in Studio. |
| `-keepconnections` | Quando il quiz viene riavviato, non avvisa i telefoni dei giocatori, che così restano connessi. |

## Finestra e schermo

| Opzione | Che cosa fa |
|---|---|
| `-windowed` | Si avvia in una finestra normale, così puoi continuare a usare altre applicazioni. |
| `-borderless` | Insieme a `-windowed`: una finestra senza bordo né barra del titolo che riempie lo schermo, quindi sembra a schermo intero. Puoi passare a questa modalità anche con il tasto M durante lo show. |
| `-location=<x;y;larghezza;altezza>` | Si avvia in una finestra senza bordi in questa posizione e con queste dimensioni, in pixel. Ad esempio, `-location=0;0;1920;1080`. |
| `-screen=<nome>` | Si avvia su questo monitor, ad esempio `-screen=DISPLAY2`. |
| `-forcedirectoron=<x;y;larghezza;altezza>` | Apre QuizXpress Director all'avvio, senza bordi, in questa posizione e con queste dimensioni. |
| `-nosplash` | Non mostra la schermata iniziale di caricamento mentre QuizXpress Live si avvia. |
| `-nomirror` | Non mostra il riflesso nella schermata di benvenuto. |
| `-showfps` | Mostra il numero di fotogrammi al secondo, per misurare le prestazioni. |
| `-preload` | Carica all'avvio tutte le immagini, i suoni e i video del quiz, invece di caricarli quando servono. Usala solo se noti rallentamenti durante il quiz: richiede molta memoria, quindi non è adatta ai quiz di grandi dimensioni. |

## Esecuzione senza operatore

| Opzione | Che cosa fa |
|---|---|
| `-autorun` | Simula un pubblico: giocatori virtuali rispondono a ogni domanda e il quiz avanza da solo, così puoi controllarlo tutto senza comandarlo. |
| `-autoexit` | Insieme a `-autorun`: chiude QuizXpress Live dopo la schermata Classifica Finale. |
| `-autorewind` | Dopo la schermata Classifica Finale, riavvia il quiz dalla schermata di benvenuto. |
| `-replay=<file>` | Esegue di nuovo il quiz con le risposte registrate in questo file dei risultati (il file XML usato da [Analyzer](../analyzer/index.md)). Include `-autorun`. |
| `-silent` | Non riproduce alcun suono. |
| `-suppressdialogs` | Non mostra finestre: né il controllo di avvio (i suoi messaggi vanno nel file di log), né la domanda per riprendere da uno snapshot, né altri messaggi. È pensata per l'esecuzione senza nessuno al computer. |
| `-suppresswillexpiredialog` | Non mostra il messaggio che avvisa della licenza in scadenza. |
| `-scorefile=<file>` | Alla fine del quiz scrive i risultati in questo file CSV: risposte, punteggi e tempi di ogni squadra. Nelle domande a risposta multipla viene contata ogni risposta scelta. |
| `-singleuser=<nome>` | Avvia QuizXpress Live per un solo giocatore con questo nome. È l'opzione usata da QuizXpress Solo. |
