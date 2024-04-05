
### Sommario
> - Errori nel software
>    - errori di compilazione vs bug
>    - località dei bug
> - Testing
>    - motivazioni
>    - le tre fasi di un test
> - Unit-Testing
> - Introduzione a JUnit
> - Qualità dei test
> - Testing Continuo
> - TDD

> [!NOTE]
> ## Software ed Errori
> - Errori di Sintassi
>    - Compilatore li indica
> - Errori Logici
>    - Compilatore non aiuta
>    - noti come bug
>  
> ### Gli errori logici non si manifestano sempre immediatamente
> 
> Solitamente il compilatore da indicazioni precise per risolvere i problemi
```java
Diadia.java:27:invalid method declaration;
// 27 = riga errore
// invalid xxx tipo di errore

//Esempio tipo di errore
java.lang.NullPointerException
```
> [!CAUTION]
>## **Programmi statici, ma istanze dinamiche.**
>
> *Compilatori NON possono prevedere come evolverà l’esecuzione di un programma e non sono in grado di individuare gli errori dei programmatori.*
> 
> - il compilatore ci aiuta sugli aspetti statici (ad es. analizzando i tipi)
> - il compilatore non dice nulla di nuovo sugli aspetti dinamici (più di quanto non sia già implicato dagli aspetti statici)
> 
> **I bug sono errori nell’evoluzione dinamica di un programma**

> [!IMPORTANT]
> ## Debugging
> 
> - operazione molto costosa
> 
> ### Il costo della correzione di bug dipende da almeno due grandezze che ne determinano la località :
> - “dimensioni” del contesto (numero di linee di codice in cui il bug può annidarsi)
> - “tempo” che il bug impiega per manifestarsi (misura temporale di quanto dista la causa del bug)
> 
> ### Test in 3 fasi:
> 1. mettere il sistema in un stato iniziale ben noto
> 2. inviare una serie di sollecitazioni
> 3. controllare che alla fine il sistema si trovi nello stato atteso
> 
> Se ben progettati e mantenuti, *i test aiutano a confinare i bug* nella “zona verde”, ovvero con spiccata località
> - i bug si manifestano immediatamente e palesemente
> - la ricerca del bug è confinabile in poche linee facilmente localizzabili
> 
> Le esecuzioni che palesano un bug non sono mai troppo lunghe e complesse
> 
> ### Valore Aggiunto dal Testing
> 
> - Il test ha successo:
>    - garanzia sul comportamento dinamico del codice
> - Il test non ha successo:
>    - bug dovrebbe risultare facilmente localizzabile
> 
> ## Testing vs Regressione
> Se il test:
> - funzionava subito prima di effettuare un modifica
> - ma smette di funzionare subito dopo aver effettuato la modifica
> 
> E’ altamente probabile che l’errore è stato appena introdotto con la modifica
> - Ricerca «locale» e quindi economica
>
> ***Prevenendo la regressione***


***Esercizio 17***