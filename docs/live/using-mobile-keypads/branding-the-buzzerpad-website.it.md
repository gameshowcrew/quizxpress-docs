# Personalizzazione del sito web buzzerpad

Ci sono tre modi per dare il tuo aspetto al sito web buzzerpad (la pulsantiera web):

1. **Un tuo dominio.** Possiamo registrare un dominio per te e pubblicarvi una versione del sito con il tuo marchio. Per dettagli e prezzi, scrivi a info@quizxpress.it.
2. **Parametri nell'URL.** Aggiungi dei parametri al link del sito (vedi la tabella qui sotto). Metti il link sul tuo sito, così i giocatori non devono usare quello lungo, oppure nascondi i parametri con un servizio come https://tinyurl.com/.
3. **Un iFrame.** Incorpora il sito in un iFrame in una tua pagina e passa i parametri nel link dell'iFrame. In questo modo puoi mostrare nella stessa pagina anche la tua trasmissione (ad esempio YouTube). Per altre informazioni, scrivi a info@quizxpress.it.

Anche l'immagine di benvenuto della personalizzazione dell'app in Quiz Setup viene mostrata sulla pulsantiera web, mentre i giocatori aspettano la prima domanda (vedi [Personalizzare il marchio dell'app mobile](../../setup/setting-up-mobile-keypad-support.md#personalizzare-il-marchio-dellapp-mobile)). La personalizzazione non è disponibile con una licenza QuizXpress Home.

## Il codice QR { #the-qr-code }

Se mostri un codice QR sullo schermo (premi Q in Quiz Show), chi lo scansiona apre la pulsantiera web con il PIN già inserito. Per personalizzare anche quella pagina, aggiungi i tuoi parametri al codice QR in QuizXpress Director: nella scheda Mobile fai clic su ‘Impostazioni’ e, in ‘Impostazioni Visualizzazione Codice QR’, inserisci i parametri in ‘Estensione URL (parametri)’, senza il `?` iniziale (ad esempio `compact=1&themecolor=E46C0A`). ‘URL personalizzato (facoltativo)’ sostituisce l'indirizzo del server nel codice QR, ad esempio con quello di una tua pagina o di un tuo link breve. Vedi [La scheda Mobile](../quizxpress-director/the-mobile-tab.md#impostazioni).

## Personalizzare con i parametri URL { #customizing-with-url-parameters }

Il sito accetta questi parametri:

| Nome | Descrizione | Esempio |
|---|---|---|
| name | Il nome del giocatore. | name=John |
| fname | Il nome del giocatore, in un campo che non si può modificare. | fname=Peter |
| themecolor | Il colore principale del sito, in esadecimale senza `#`. Disattiva anche l'animazione pulsante della schermata di accesso. | themecolor=FE5602 |
| logincolor | Il colore di sfondo del riquadro di accesso, in esadecimale senza `#`. | logincolor=FFFFFF |
| loginbordercolor | Il colore del bordo del riquadro di accesso, in esadecimale senza `#`. | loginbordercolor=E46C0A |
| about | Il testo informativo della schermata di accesso. Codifica gli spazi e gli altri caratteri speciali (uno spazio è `%20`). | about=About%20QuizXpress |
| abouturl | L'indirizzo web a cui rimanda il testo informativo. Nasconde anche il link ‘Installa la nostra app’. | abouturl=https://www.quizxpress.com |
| gotext | Il testo del pulsante GO (codificalo come il testo informativo). | gotext=ENTER |
| compact | Passa 1 per una schermata di accesso più compatta. | compact=1 |
| logo | L'indirizzo web completo del tuo logo, che inizia con `http://` o `https://`. Il logo deve essere alto 120 pixel, con sfondo trasparente. Qualsiasi altro valore toglie il logo. | logo=https://www.quizxpress.com/logo.png |
| pin | Il PIN, così il giocatore non deve inserirlo. Il campo del PIN viene nascosto. | pin=12345 |
| ticket | Il codice del biglietto (vedi [Monetizzare vendendo biglietti](making-money-by-selling-tickets.md)). | ticket=AG1234F |
| tickets | Passa 1 per mostrare un campo ‘TICKET’ nella schermata di accesso, così i giocatori inseriscono lì il biglietto invece che in una finestra dopo aver toccato GO. Non si usa insieme a *ticket*. | tickets=1 |
| uid | Un'identità utente fissa, come GUID (formato esadecimale XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX). | uid=aed6373a-db53-499d-9428-a7ad22289272 |
| connect | Passa 1, insieme a *pin* e *fname* (o *name*), per accedere automaticamente. | pin=12345&fname=Player1&connect=1 |

Ad esempio:

[https://buzzerpad.eu/?compact=1&logo=https://quizxpress.com/files/quiztime.png&themecolor=E46C0A&about=About%20Quiz%20Time](https://buzzerpad.eu/?compact=1&logo=https://quizxpress.com/files/quiztime.png&themecolor=E46C0A&about=About%20Quiz%20Time)

Il risultato è questo:

![](../../assets/images/image397.webp){ width="286" loading=lazy }

Il logo ‘Quiz Time’ è stato caricato sul sito quizxpress.com per poterlo usare come logo personalizzato. Conserva il tuo logo sul tuo sito web.
