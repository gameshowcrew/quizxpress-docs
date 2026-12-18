# La schermata Classifica Finale

Conclusa l'ultima diapositiva, è il momento di annunciare i risultati finali. Il tipo di classifica finale si sceglie nella [scheda Classifiche](../../setup/scoreboards-tab.md#classifica-finale) di Quiz Setup: ‘Classica’ oppure ‘Personalizzata’.

## Classica { #classic }

Parte un rullo di tamburi e le prime tre squadre vengono mostrate una alla volta.

![](../../assets/images/image434.webp){ loading=lazy }

Con i pulsanti in basso ti sposti nella classifica: una schermata avanti o indietro, oppure subito alla prima o all'ultima. La freccia rotante fa scorrere l'elenco automaticamente ogni pochi secondi. Il pulsante con la croce chiude QuizXpress Live (in alternativa, passa il mouse nell'angolo in alto a destra dello schermo).

Quando QuizXpress Director è aperto, questi pulsanti non compaiono. Usa invece i pulsanti di Director, la tastiera o la pulsantiera Master.

| Tasto | Che cosa fa |
|---|---|
| Spazio | Prossimo: mostra la schermata successiva dell'elenco. |
| PagGiù / PagSu | Una schermata avanti o indietro. |
| Home / Fine | La prima o l'ultima schermata. |
| G / I | I punteggi dei gruppi o quelli individuali, se i giocatori sono divisi in gruppi. |

Per creare più suspense, nella [scheda Classifiche](../../setup/scoreboards-tab.md#classifica-finale) di Quiz Setup spunta ‘Mostra le prime tre squadre nell'ordine 3-2-1 premendo Prossimo nella schermata finale’ (disponibile solo per la classifica ‘Classica’):

![](../../assets/images/image435.webp){ width="435" loading=lazy }

All'inizio non viene mostrato alcun punteggio. Ogni volta che premi ‘Prossimo’ sulla pulsantiera Master o in Director, oppure la barra spaziatrice, viene rivelato il terzo posto, poi il secondo, poi il primo e infine il resto dell'elenco.

### Gruppi { #groups }

Se i giocatori sono divisi in gruppi (vedi [Demografica](the-quiz-screen-voting-everybody-answers.md#demographic)), la schermata mostra prima i punteggi dei gruppi. Per passare dai punteggi dei gruppi a quelli individuali usa i due pulsanti più a sinistra in basso: quello con ‘due teste’ mostra i punteggi dei gruppi, quello con ‘una persona’/‘due persone’ alterna punteggi individuali e di gruppo.

![](../../assets/images/image436.webp){ loading=lazy }

## Personalizzata { #revealing-scoreboard }

La classifica ‘Personalizzata’ crea suspense rivelando una posizione alla volta, dal basso fino al vincitore. Può scorrere da sola oppure aspettare un tuo comando a ogni posizione, e può mostrare la top 3 su un podio a schermo intero. Queste scelte si impostano nella [scheda Classifiche](../../setup/scoreboards-tab.md#impostazioni-della-classifica-personalizzata) di Quiz Setup.

| Tasto | Che cosa fa |
|---|---|
| Spazio | Rivela la posizione successiva. |
| Backspace | Ricomincia la rivelazione dall'inizio. |
| Invio | Riprende lo scorrimento automatico dopo un arresto. |

| | |
|---|---|
| ![Classifica Personalizzata: posizioni dalla 6 alla 4](../../assets/images/revealing-scoreboard.webp){ loading=lazy } | ![Classifica Personalizzata: la top 3 a schermo intero](../../assets/images/revealing-scoreboard-top3.webp){ loading=lazy } |

Se i giocatori sono divisi in gruppi, la classifica ‘Personalizzata’ mostra prima i totali dei gruppi. I pulsanti ‘Classifica Gruppo’ e ‘Classifica Individuale’ di QuizXpress Director passano dall'una all'altra.

## Conclusione o riavvio automatico { #ending-or-restarting-automatically }

Con entrambe le classifiche finali, il quiz può chiudersi o ricominciare da solo:

- ‘Riavvia automaticamente il quiz’ nella [scheda Avanzate](../../setup/other-settings-the-advanced-tab-page.md#riavvia-automaticamente-il-quiz) di Quiz Setup riavvia il quiz dopo il ritardo impostato.
- Le opzioni della riga di comando `-autoexit` (insieme a `-autorun`) e `-autorewind` chiudono QuizXpress Live o riavviano il quiz. Vedi [Opzioni della riga di comando](../command-line-options.md).
