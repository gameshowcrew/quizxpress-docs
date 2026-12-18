# Avvio di un quiz

Ci sono tre modi per eseguire il quiz davanti al pubblico:

1. In QuizXpress Studio, fai clic su ‘Avvia Produzione’ nella scheda QUIZ SHOW della barra multifunzione.
2. Fai doppio clic sul file del quiz (estensione ‘.qx’) in Esplora file di Windows, oppure fai clic con il pulsante destro e scegli ‘Play quiz’ (in Windows 11 si trova sotto ‘Mostra altre opzioni’).
3. Avvia ‘QuizXpress Live!’ dal menu Start di Windows e seleziona il file del quiz.

## Produzione o test { #production-run-or-test-run }

I pulsanti ‘Test’ e ‘Test da Domanda Attuale’ di Studio avviano il quiz come test, per controllarlo mentre lo crei (vedi [Testare il quiz](../../studio/testing-your-quiz.md)). Un test è diverso da uno show reale:

- Non scrive lo snapshot di ripristino, quindi dopo un blocco non puoi riprendere da dove eri (vedi [Modalità di ripristino](../../advanced/quizxpress-live-recovery-mode.md)).
- Usa le opzioni di test di Studio: saltare le schermate di benvenuto e Countdown (‘Avvio Rapido’), simulare il pubblico (‘Simula Pulsantiere’), la modalità finestra e l'avvio dalla domanda attuale.
- Il [menu del Quizmaster](../controlling-the-quiz.md#menu-di-aiuto-del-conduttore-del-quiz) compare se è attivato in Quiz Setup. In uno show reale il [controllo di avvio](the-launch-checker.md) lo disattiva.

Quando giochi davanti a un pubblico reale, usa sempre ‘Avvia Produzione’ oppure apri direttamente il file del quiz.

## Se il file del quiz non si apre { #when-the-quiz-file-cannot-be-opened }

Se il file è vuoto, non è un quiz (ad esempio un file zip rinominato in ‘.qx’) oppure è danneggiato, QuizXpress Live ti dice di quale caso si tratta. Se accanto a un quiz danneggiato c'è un backup (‘quiz.qx.bak’, che Studio crea a ogni salvataggio), QuizXpress Live ti propone di eseguire quello. Il backup è il quiz com'era al salvataggio precedente: viene eseguito così com'è e i due file restano invariati.

## Le schermate di uno show { #the-screens-of-a-show }

Uno show passa per queste schermate, ognuna descritta nella propria pagina:

1. [Il controllo di avvio](the-launch-checker.md), solo se qualcosa richiede la tua attenzione.
2. [La schermata di Benvenuto](the-welcome-screen.md).
3. [La schermata di assegnazione delle pulsantiere](the-keypad-and-buzzer-registration-screen.md).
4. [La schermata Countdown](the-countdown-screen.md).
5. [Le schermate del quiz](the-quiz-screen-voting-everybody-answers.md), alternate alla [classifica](the-leaderboard.md), ai [vincitori dei round](round-winners-screen.md) e al [grafico](chart-screen.md).
6. [La schermata Classifica Finale](the-final-score-screen.md).
