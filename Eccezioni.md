## Sommario
>- Introduzione alle eccezioni
>- Gestione eccezioni in Java
>   - Lato Client
>   - Lato Server
>- La gerarchia delle eccezioni Java
>   - Checked vs Unchecked Exception
>- Testing ed eccezioni
>- Conclusioni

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
Gli oggetti server offrono servizi (metodi)
- Vengono erogati (invocati) su richiesta degli oggetti client

>### domande:
>- se un oggetto server «fallisce», come comunica l’anomalia all'oggetto client?
>
>A fronte di un fallimento del server:
>- come se ne accorge il client?
>- cosa può fare e come recupera la situazione?

### «sollevare» eccezioni:
- per segnalare ai client la situazione anomala interrompendo il normale flusso di esecuzione

### «catturare» eccezioni:
- per implementare eventuali azioni di gestione dell’anomalia

### «imporre» la gestione:
- il client è forzato a prendere in carico esplicitamente la gestione dell'eccezione sollevate dal server

## java.lang.Throwable
`throw` -> `throw new IllegalArgumentException()`

### Costruttori:
- Throwable() 
>   - Constructs a new throwable with null as its detail message.
- Throwable(String message)
>   - Constructs a new throwable with the specified detail message.
- Throwable(String message, Throwable cause)
>   - Constructs a new throwable with the specified detail message and cause.

### Metodi più significativi:
- Throwable getCause()
>   - Returns the cause of this throwable or null if the cause is nonexistent...
- String getMessage()
>   - Returns the detail message string of this throwable.
- StackTraceElement[] getStackTrace()
>   - ...programmatic access to the stack trace ... by printStackTrace()
- void printStackTrace()
>   - Prints this throwable and its backtrace to the standard error stream.

### Esempio Eccezioni
>- Collections.nCopies():
>- public static <T> List<T> nCopies(int n, T o)
>returns: an immutable list consisting of n copies of the specified object. throws: IllegalArgumentException - if n < 0
>
>- IllegalArgumentException(String s)
>Constructs an IllegalArgumentException with the specified detail message.
>- IllegalArgumentException(String message, Throwable cause)
>Constructs a new exception with the specified detail message and cause.
>- IllegalArgumentException(Throwable cause)
>Constructs a new exception with the specified cause ...

#### Per indicare che si sono rilevate anomalie:
- Prima viene costruito l'oggetto Throwable: 
```java 
e = new IllegalArgumentException("eta>0"); 
```
>– Poi l'oggetto viene “lanciato” con l'istruzione: throw e;
- Spesso, più direttamente: 
```java
throw new IllegalArgumentException("eta>0");
```
### Effetti di una Eccezione
>- Il metodo che lancia una eccezione finisce prematuramente
>- senza eseguire l’istruzione return
>- Non viene restituito nessun valore
>- Il controllo (lato client) NON ritorna al punto di chiamata (da parte del client) del metodo del server

