# La schermata di assegnazione delle pulsantiere

La schermata di registrazione serve a sapere quali pulsantiere o buzzer partecipano al quiz. Ogni giocatore preme un tasto per registrarsi, così QuizXpress Live conosce il numero dei giocatori. Questo numero gli serve per chiudere una domanda appena tutti hanno risposto.

Esistono tre versioni della schermata di registrazione:

- La griglia, fino a 150 pulsantiere.
- Il contatore, con più di 150 pulsantiere.
- Il carosello di assegnazione dei buzzer Sony.

I giocatori con telefono o tablet vengono registrati quando entrano nel quiz; se hanno un'immagine del profilo, compare nel loro riquadro.

<a id="schermata-buzzer-assignment-meno-di-100-partecipanti"></a>

## La griglia: fino a 150 pulsantiere { #the-grid-up-to-150-keypads }

Ogni pulsantiera ha un proprio numero, con cui QuizXpress Live identifica il giocatore (ad esempio pulsantiera 1: Squadra 1). Se nella [scheda Buzzer](../../setup/configuring-your-hardware-the-buzzers-tab-page.md) di Quiz Setup sono configurate fino a 150 pulsantiere, compare una griglia con tutti i numeri.

Quando si preme un tasto di una pulsantiera, nella griglia compare un segno di spunta accanto al suo numero.

Il pulsante in basso avvia il quiz. Le immagini mostrano la schermata prima che qualcuno si registri e dopo che si sono registrati tutti.

| ![](../../assets/images/image404.webp){ loading=lazy } | ![](../../assets/images/image405.webp){ loading=lazy } |
|---|---|

<a id="schermata-buzzer-assignment-piu-di-100-partecipanti"></a>

## Il contatore: più di 150 pulsantiere { #the-counter-more-than-150-keypads }

Con più di 150 pulsantiere una griglia diventa difficile da leggere. QuizXpress Live mostra allora un contatore con il numero di pulsantiere registrate. Il pulsante in basso avvia il quiz.

![](../../assets/images/buzzer-assignment-more-than-100.webp){ width="605" loading=lazy }

<a id="sony-buzzer-assignment-screen"></a>

## Schermata di assegnazione buzzer Sony { #schermata-sony-buzzer-assignment }

Un buzzer Sony non ha un numero proprio, quindi i nomi delle squadre inseriti in Quiz Setup non si possono collegare in anticipo a un buzzer. La schermata di assegnazione risolve il problema: mostra i nomi delle squadre uno alla volta in un carosello e, quando una squadra vede il proprio nome davanti, preme il buzzer per registrarsi.

![](../../assets/images/image403.webp){ width="605" loading=lazy }

In basso ci sono due pulsanti: la freccia circolare azzera l'assegnazione, per ricominciare da capo, e il pulsante a destra avvia il quiz.

Se nella [scheda Giocatori/Squadre](../../setup/setting-up-teams-the-teams-tab-page.md) di Quiz Setup è spuntato ‘Giocatori/Squadre Anonime’, con i buzzer Sony si usa invece la griglia o il contatore.

## Tasti { #keys }

| Tasto | Che cosa fa |
|---|---|
| Spazio, Invio, B o PagGiù | Avvia il quiz. |
| Esc o F5 | Azzera la registrazione, così tutti possono registrarsi di nuovo. |
| F1 | Registra in una sola volta tutte le pulsantiere configurate in Quiz Setup: utile per i test. |

## Quando la schermata di registrazione viene saltata { #when-the-registration-screen-is-skipped }

La schermata di registrazione non compare:

- se nella [scheda Avanzate](../../setup/other-settings-the-advanced-tab-page.md#registra-automaticamente-tutte-le-pulsantiere-configurate-saltando-la-schermata-di-registrazione) di Quiz Setup è spuntato ‘Registra automaticamente tutte le pulsantiere configurate saltando la schermata di registrazione’;
- con i sistemi di buzzer Tastiera e Game Port, che hanno un'assegnazione fissa;
- in modalità headless e con uno skin per quiz su carta.

In questi casi tutte le pulsantiere configurate vengono registrate automaticamente.
