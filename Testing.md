
## Sommario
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

***Esercizio p.17***

### Codice di Test
> - Accanto al codice di produzione si sviluppa sempre del codice di test
> - Unico motivo di esistere del codice di test è quello di verificare la correttezza a tempo di esecuzione del codice principale
> - ma non fa parte del codice consegnato a fine progetto

#### Unitari Automatici (unit-testing automatico)
> - si codificano nel medesimo linguaggio di programmazione
> - ***framework (JUnit)***

#### Test su frammenti di un sistema piuttosto che sull’intero sistema
> Concettualmente un test unitario si articola in questi passi
> 1) mettere uno o più oggetti da testare in un stato iniziale ben noto
> 2) invocare i metodi degli oggetti
> 3) controllare che alla fine gli oggetti si trovino nello stato atteso

>>>Automazione dei Test - Skip
>>>
>>>Automazione Artigianale - Skip
>>>
>>>Soluzione Artigianale - Skip
>>>
>>>Automazione del Testing - Skip

### Strumenti per assistere il programmatore, particolare unit-testing *JUnit*
```java
import static org.junit.jupiter.api.Assertions..*;
import org.junit.jupiter.api.Test;
// import di classi ed annotazioni Junit
public class SequenzaTest {

// test-case
@Test // Annotazione di metodo come test-case
public void testMassimoPositivi() {
  Sequenza seq = new Sequenza(5);
  seq.setElemento(0,1);
  seq.setElemento(1,5);
  seq.setElemento(2,8);
  seq.setElemento(3,3);
  seq.setElemento(4,4);
  assertEquals(8, seq.massimo()); // Asserzione
}

// test-case
@Test
public void testMassimoegativi() {
  ...
  ...
}
...
}
```
## JUnit: Struttura Classi di Test
*Convenzioni inutili*
```java
import static org.junit.jupiter.api.Assertions.*;
import org.junit.jupiter.api.Test;
@Test
public void "test"+"Nome/TipoDelTest"() {
...
}
```

## JUnit: Asserzioni
>- **Vero** = Il quesito chiesto come asserzione è verificato 
>- **Falso** = ...

## JUnit: Metodi assertXYZ()
>- assertNotNull()
>- assertTrue()
>- assertFalse()
>- assertSame()...

***JUnit: assertEquals()***

### Le “Tre Fasi” in Pratica
>
> 1) mettere un “frammento” del sistema in un stato iniziale noto
> 
> Il frammento comprende un solo oggetto Sequenza opportunemente popolato di valori `nell’es. si tratta di interi tutti positivi`
> 
> 2) inviare una serie di sollecitazioni, tipo `seq.massimo()`
> 3) controllare tramite asserzioni che si raggiunga lo stato finale atteso, `assertEquals(...)`

> [!WARNING]
> ### Per compilare ed eseguire i test, devono essere presenti le librerie di JUnit nel *classpath*
> Il resto per JUnit ed Eclipse vedere sulle slide del prof.
> - barra verde: il test è andato a buon fine
> - barra blue: il test è fallito violando una asserzione
> - barra rossa: il test è fallito causando un errore
> 
> Una nuova cartella "Source code" chiamato *test*
> 
> Può convenire fattorizzare il codice di creazione di questi oggetti. Ad es.
> - utilizzando metodi *setUp()*
> - mediante i cosidetti factory methods
>
> L’annotazione *@BeforeEach* è possibile indicare quali metodi eseguire prima di ciascuna invocazione di un test-case
>
> 
```java
import static org.junit.jupiter.api.Assertions.*;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

public class SequenzaTest {
  private Sequenza positivi; //Fixture
  private Sequenza negativi; //
  
  @BeforeEach // Metodo eseguito prima di ogni invocazione di test-case
  public void setUp() { 
  ...
  }

  @Test
  public void testMassimoPositivi() {...}
  @Test
  public void testMassimoNegativi() {...}

}
```

***l’Importanza dei Nomi (Nomi Auto-esplicativi)***

>[!TIP]
>### Qualità dei Test-Case
>**Lunghezza ottimale, sarebbe il minimo possibile una linea di codice.**
>
>E’ possibile perseguire questo obiettivo utilizzando alcuni accorgimenti
>- fixtures
>- factory methods
>- minimalità
>
>
>## Factory Methods
> Fattorizzare il codice di creazione della fixture. 
> - (Funzioni di supporto come `setUp()`)
>
>## Minimali
>L’uso di test minimali rende molto più semplice la ricerca degli errori
>- Nulla è più minimale di una sequenza vuota!
```java
public class Sequenza {
...
  public int massimo() {
    if (this.sequenza.length==0)
    throw new java.util.NoSuchElementException();
    // ...
  }
}

// FIX
  @Test  //(expected = java.util.NoSuchElementException.class)
  public void testMassimoDiSequenzaVuota() {
    new Sequenza().massimo();
  }
```

### *“Si nasce minimali, non ci si diventa”*
>- Conviene sempre partire dai test più semplici, perché sono quelli che permetteranno di rimuovere la maggior parte dei bug il minor sforzo possibile
>- E’ poi naturale aumentare, via via, la complessità degli scenari di testing
>
>- Uno dei più gravi e purtroppo frequenti errori di chi viene introdotto allo unit-testing è aspettare la fine della scrittura di tutto il codice principale per cominciare a scrivere il codice di test
>
>Risulta più conveniente scriverli continuativamente, durante o addirittura prima della scrittura del codice principale.

>>>Testing Continuo - Skip
>>>
>>>Testing - Punto di Vista di un Programmatore-Utilizzatore (3) - Skip
>>>
>>>Test Driven Development - Skip
>>>
>>>Sviluppo Guidato dai Test - Skip
>>>
>>>Motivazioni del Testing: Conclusioni - Skip