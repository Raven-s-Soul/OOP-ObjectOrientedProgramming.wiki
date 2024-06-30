## Sommario
>- Introduzione alle eccezioni
>- Gestione eccezioni in Java
>   - Lato Client
>   - Lato Server
>- La gerarchia delle eccezioni Java
>   - Checked vs Unchecked Exception
>- Testing ed eccezioni
>- Conclusioni

***

### Anomalie
>- Implementazione non corretta
>   - l'applicazione non è conforme alle specifiche
>   - Cfr. Analisi e Progettazione del Software
>- Errori logici
>   - Cfr. Fondamenti di Informatica

>Alcune situazioni anomale possono essere causate dall'ambiente «esterno» al programma:
>- URL o nome file errato
>- Hard Disk pieno
>- Interruzione di rete
>- Mancanza di permessi appropriati per una risorsa esterna (ad es. file, connessioni verso DBMS)

La gestione del caso anomalo:
```java
try{
   ... // Code Here
}catch(ExceptionType E){
System.out.println("Errore: " + E);
}
```

## Oggetti «Client» e «Server»
>[!NOTE]
>Gli oggetti server offrono servizi (metodi)
>- Vengono erogati (invocati) su richiesta degli oggetti client

### domande:
> [!TIP]
>- se un oggetto server «fallisce», come comunica l’anomalia all'oggetto client?
>
>A fronte di un fallimento del server:
>- come se ne accorge il client?
>- cosa può fare e come recupera la situazione?

> [!IMPORTANT]
> ***«sollevare» eccezioni:***
>- per segnalare ai client la situazione anomala interrompendo il normale flusso di esecuzione
>
> ***«catturare» eccezioni:***
>- per implementare eventuali azioni di gestione dell’anomalia
>
> ***«imporre» la gestione:***
>- il client è forzato a prendere in carico esplicitamente la gestione dell'eccezione sollevate dal server

## java.lang.Throwable
`throw` -> `throw new IllegalArgumentException()`

### Costruttori:
>[!NOTE]
> Throwable() 
>>   - Constructs a new throwable with null as its detail message.
>
> Throwable(String message)
>>   - Constructs a new throwable with the specified detail message.
>
> Throwable(String message, Throwable cause)
>>   - Constructs a new throwable with the specified detail message and cause.

### Metodi più significativi:
> Throwable getCause()
>>   - Returns the cause of this throwable or null if the cause is nonexistent...
>
> String getMessage()
>>   - Returns the detail message string of this throwable.
>
> StackTraceElement[] getStackTrace()
>>   - ...programmatic access to the stack trace ... by printStackTrace()
>
> void printStackTrace()
>>   - Prints this throwable and its backtrace to the standard error stream.

### Esempio Eccezioni
>- Collections.nCopies():
>- public static <T> List<T> nCopies(int n, T o)
>    - returns: an immutable list consisting of n copies of the specified object. throws: IllegalArgumentException - if n < 0
>
>- IllegalArgumentException(String s)
>    - Constructs an IllegalArgumentException with the specified detail message.
>- IllegalArgumentException(String message, Throwable cause)
>    - Constructs a new exception with the specified detail message and cause.
>- IllegalArgumentException(Throwable cause)
>    - Constructs a new exception with the specified cause ...

#### Per indicare che si sono rilevate anomalie:
- Prima viene costruito l'oggetto Throwable: 
```java 
e = new IllegalArgumentException("eta>0"); 
```
>– Poi l'oggetto viene “lanciato” con l'istruzione: `throw e;`
- Spesso, più direttamente: 
```java
throw new IllegalArgumentException("eta>0");
```
>[!CAUTION]
>I tipi di eccezioni che un metodo lancia possono divenire parte integrante della sua stessa segnatura mediante la clausola throws
```java
throws IllegalArgumentException {
  if (arg<=0) {
    throw new IllegalArgumentException("arg>0");
  }
```

### Effetti di una Eccezione
>- Il metodo che lancia una eccezione finisce prematuramente
>- senza eseguire l’istruzione return
>- Non viene restituito nessun valore
>- Il controllo (lato client) NON ritorna al punto di chiamata (da parte del client) del metodo del server

## Gestione dell'Eccezione
```java
try {
  <blocco codice che può sollevare un’eccezione>
} catch (ExceptionType e) { 
// tipo (NullPointerException e) o (IllegalArgumentException e)
  <blocco codice di gestione eccezione>
  /* ignora e vai dritto (Alternativa)*/
}

// Altenativa 2
 throws ExceptionType { // NullPointerException o IllegalArgumentException 
  <blocco codice che può sollevare un’eccezione> }
```

***DiaDia utilizzo ed esempio.***

> [!WARNING]
>Classi che definiscono nuova tipologie di eccezione devono estendere Exception o RuntimeException, e quindi essere sottotipi di java.lang.Throwable
> 
> `try { ... } catch (Exception e) {// <gestione di una generica exception>...}`
> - qualsiasi eccezione verrebbe catturata
> - potresti usare il catch meno specifico fino a quello meno specifico
```java
try { server.metodoServer(); }
catch (FileNotFoundException e) {// <gestione di una file-not-found exception>}
catch (IOException e) {// <gestione generica I/O exception>}
catch (Exception e) {// <gestione di una generica exception>}
// alternativa
catch(IllegalArgumentException |IOException |IllegalStateException e ){}
```

## `finally`
***Tipicamente serve a garantirsi il rilascio di risorse costose (come file, o connessioni ad un DBMS) anche in presenza di situazioni anomale.***
```java
finally { « blocco di codice sempre eseguito » }
```
### try-with-resources Statement
>- «richiesta oggetto/risorsa»
>- «utilizzo»
>- «rilascio oggetto/risorsa»
***
## Linee Guida Gestione Eccezioni
>- Se il metodo incontra una condizione anomala che non sa gestire, allora dovrebbe lanciare un’eccezione
>- Evitare l’uso di eccezioni solo fornire risultati
>- Se un metodo scopre che il client ha violato il suo contratto (ad es. inviandogli argomenti errati), meglio che sollevi una unchecked exception, ad es. una IllegalArgumentException
>- Se un metodo non riesce a rispettare il contratto, allora sollevi una checked o una unchecked exception
>- Se si lancia una eccezione per una anomalia, che si ritiene il programmatore del client possa voler gestire, allora si sollevi una checked exception
>- Si definisca una nuova classe exception (o si riusi una già esistente) per ciascun distinto tipo di condizione anomala che potrebbe spingere un metodo a lanciare eccezioni

## Conclusioni

- La gestione delle anomalie risulta parte integrazione, tutt’altro che trascurabile, della normale attività di programmazione
- La modellazione dei diversi tipi di anomalie è parte integrante della normale attività di modellazione del dominio

>[!CAUTION]
> i test possono accettare delle eccezioni se configurati correttamente.