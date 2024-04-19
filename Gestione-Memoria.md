## Sommario
>- Allocazione di Oggetti
>   - L’operatore new
>   - Costruttori
>   - Costruttore di default
>- Stack e Heap
>   - Stack e Record di Attivazione
>   - Stack-Overflow
>   - Heap
>- Equivalenza di oggetti ed identicità dei riferimenti
>- Riferimenti in Java vs Puntatori in C
>- Gestione della Memoria
>   - Garbage Collection

## Costruttori
Ogni classe ha sempre (almeno) un costruttore che viene eseguito ogni volta che un oggetto di tale classe viene creato.
>- Costruisce lo stato iniziale di un nuovo oggetto.
#### Esempio
```java
public class Oggetto {
  private int x;
  
  public Oggetto(int x) {       // Costruttore
    this.x = x;
  }
}
...
Oggetto Alpha = new Oggetto(1); // Dove 1 è l'argomento del costruttore
```
## Costruttore di Default
>- Tutte le classi devono avere almeno un costruttore, sempre
>- Se non viene esplicitamente dichiarato, ne viene aggiunto uno implicitamente
>- E’ un costruttore senza parametri (costruttore no-args)
>- Appena viene definito esplicitamente un costruttore, il costruttore no-args non viene più generato automaticamente e non è più possibile invocarlo

## Variabili di Istanza: Valore di default e null
Consigliato l'uso di un costruttore che inizializzi le variabili di istanza di tipo riferimento
>- Onde evitare NullPointerException
>- Se non specificato altrimenti, le variabili di istanza di tipo riferimento sono inizializzate a null

### Costruttori Alternativi
> Spesso si definiscono molteplici costruttori con diversi parametri

## Stack
>Per la memorizzazione delle informazioni necessarie per l’esecuzione dei metodi, anche nidificati
> #### Conserva:
>- Stato dell’esecuzione
>- Variabili locali e loro valore
#### More:
>- Area di memoria assegnata dalla JVM all’inizio dell’esecuzione
>- Adibita a conservare quanto serve per mantenere lo stato dell’esecuzione
>   - Last In Fist Out
>   - Per gestire le invocazioni di metodo, comunque nidificate, a cominciare dal main()
>- Contiene i Record di Attivazione (RDA)

### Record di Attivazione (RDA)
>Ogni volta che un metodo viene invocato, il corrispondente RDA viene creato ed inserito in cima allo stack
>- Quando il metodo termina, il suo RDA viene rimosso
>- La gestione dello stack avviene in modo automatico e trasparente da parte della JVM

### Stack Overflow
*Lo stack ha una dimensione limitata.*

#### Contiene:
>- parametri attuali
>- eventuale riferimento all'oggetto corrente per invocazione (this)
>- variabili locali
>- valore di ritorno del metodo (se non è void)
>- il punto di ritorno dell’invocazione di metodo: l’istruzione successiva all’invocazione nel metodo chiamante

## Heap
>*Tutti gli oggetti creati con l'operatore new possiedono uno stato che viene conservato in un’area di memoria denominata Heap*
>
>Per la memorizzazione di oggetti creati tramite l’operatore `new`
>Conserva:
>- Oggetti e loro stato
>
### C vs Java
>- malloc
>   - alloca memoria nello heap
>   - restituisce l’indirizzo di tale area di memoria

>- new
>   - alloca memoria nello heap
>   - restituisce il riferimento all’oggetto appena allocato
>   - invoca un costruttore

*Il valore restituito dall'operatore new è il riferimento all'oggetto appena creato*
>La variabile locale unitario contiene il riferimento all'oggetto creato, NON l'oggetto stesso
>- unitario è un alias per l’indirizzo `0xffffffff` esempio

## Equivalenza tra Oggetti vs Identicità dei Riferimenti
```java
Punto origine = new Punto(0, 0);
Punto zeroZero = new Punto(0, 0);
if (origine == zeroZero)
  System.out.println(“uguali”);
else
  System.out.println(“diversi”);
```
Stampa diversi poichè origine e zeroZero puntano a oggetti diversi.
```java
String nome1 = new String(“alice”);
String nome2 = new String(“alice”);
System.out.println(nome1 == nome2); // Stampa: false
System.out.println(nome1.equals(nome2)); // Stampa: true
```
equals() si usa quando si vuole verificare l’equivalenza tra due oggetti distinti secondo un criterio definito.

### Attenzione: 
```java
varRif.equals(null);
```
valutando si ottiene:
>- false se varRif!=null
>- NullPointerException se varRif==null;

### Proprietà
- a.equals(a)                                   ( riflessiva )
- ( a.equals(b) ) == ( b.equals(a) ) ( simmetrica )

## Riferimenti in Java vs Puntatori C
>In Java i riferimenti sono stati progettati proprio per superare i limiti ed i difetti tipici dei puntatori in C
>- In Java è stato deciso di evitare alla radice i rischi tipici dei puntatori
>- Si “nasconde” al programmatore l'esistenza stessa del concetto di puntatore sostituendolo con il ben più “sicuro” riferimento ad oggetto

## Garbage Collector
Deallocazione della Memoria in Java in maniera automatica, come il `free` in C.
> La JVM si occupa, a tempo di esecuzione, di trovare gli oggetti inutilizzati e non più utilizzabili e recupera la loro memoria.

> L’algoritmo lavora inseguendo i riferimenti a cominciare da quelli contenuti dentro i RDA (var. locali e parametri attuali) nello Stack
>- esplora il grafo dei riferimenti dentro l’Heap
>- continua con quelli conservati nelle var. di istanza degli oggetti conservati nell’Heap
>- se un oggetto è
>   - Raggiungibile: allora viene mantenuto in memoria
>   - Non raggiungibile: la sua memoria viene marcata reclamabile

#### Catene di Riferimenti