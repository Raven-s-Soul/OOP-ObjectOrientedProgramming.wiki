## Sommario
> -***Array***, sono uno strumento di basso livello.
>### Introduzione alle Collezioni
>- Interface Collection<E>
>- Iterare una collezione: Iterator<E>
>- Rimuovere elementi da una collezione
>### Liste
>- aggiungere elementi
>- iterare sugli elementi della lista
>### Ordinamento di liste
>- Comparable, Comparator
***

## Il Java Collection Framework (JCF)
**Iterable** -> **Collection** -> **Set / List / Map**

> [!IMPORTANT]
> ***List<E>*** : N/A
>- Lista normale con index
>>-  ArrayList<E>
>>-  LinkedList<E>

> [!IMPORTANT]
> ***Set<E>*** : SortedSet
> - Collezione senza duplicati e senza index
>>- HashSet<E>
>>- TreeSet<E>

> [!IMPORTANT]
> ***Map<K,V>*** : SortedMap
>- Coppia Key, Value - no duplicati (1 key = 1 value)
>>-  HashMap<K,V>
>>-  TreeMap<K,V>

### Metodi Base Collection<E>
> [!NOTE]
>- boolean isEmpty();
>- int size();
>- boolean contains(Object element); // usa equals()
>- boolean add(E element);
>- boolean remove(Object element); // usa equals()
>- Iterator<E> iterator();
### Metodi Bulk
> [!NOTE]
>- boolean containsAll(Collection<?> c);
>- boolean addAll(Collection<? extends E> c);
>- boolean removeAll(Collection<?> c); // usa equals()
>- boolean retainAll(Collection<?> c);
>- void clear();

***

# Interface Collection
> [!WARNING]
>### Set<E>
>Offre tutti e soli i metodi della interface Collection.
>
>Le classi che la implementano si impegnano a non ammettere la presenza di elementi duplicati.
>>- sarà necessario utilizzare un meccanismo di modellazione del criterio di equivalenza tra elementi dell’insieme
>>- bisognerà utilizzarlo per definire un criterio di equivalenza tra gli elementi ospitati nell'insieme

> [!WARNING]
>### List<E>
>***Possono contenere elementi duplicati*** e hanno delle operazioni specifiche, quali:
>> - `Accesso posizionale`: permette di accedere agli elementi di tipo E in base alla loro posizione nella lista (in maniera simile a quanto avviene per gli array)
>> - `Ricerca`: permette di ricercare la posizione di un elemento nella lista

> [!WARNING]
>### Map<K,V>
>*Collezione di coppie chiave-valore*, operazioni specifiche, quali:
>>- Accesso per chiave: ottenere il valore associato ad una chiave
>>- Cancellare una coppia in cui compare una chiave
>>- Inserire una nuova coppia nella mappa
>>- Ottenere una collezione contente tutte le chiavi o tutti i valori

***

### java.util.Collections
java.util.Collection`s`
>- ordinamento
>- ricerca max e min
>- shuffle (mescolamento casuale)
>- reverse
>- fill...
```java
//Array operations
Object[] toArray();
<T> T[] toArray(T[] a);
```
>[!TIP]
>## Iterare una collezione: Iterator
>Gli iteratori sono creati invocando il factory method `iterator()`, munita dei metodi:
>-  boolean hasNext()
>    - true se e solo se esiste un altro elemento da scandire
>-  E next() 
>    - Restituisce il prossimo elemento della collezione nella scansione corrente ed avanza
>    - Eccezione (che interrompe il programma) java.util.NoSuchElementException
>-  void remove()
>    - rimuove l'ultimo elemento restituito da `next()`

### Eccezione `next()`
```java
@Test(expected = NoSuchElementException.class)
public void testNext_oltreLaFineSollevaEccezione() {
Iterator<String> it = this.vuota.iterator();
it.next();
```
## Iterazione
```java
private List<Attrezzo> attrezzi;
Iterator<Attrezzo> iteratore = this.attrezzi.iterator();

while (iteratore.hasNext()) {
	Attrezzo a = iteratore.next();
	…
}
for(Attrezzo a : this.attrezzi){ // Oppure
	a.func();
}
```
>[!CAUTION]
>## Rimuovere elementi da una collezione
>- remove(Object o) di Collection // boolean equals(Object o))
>- remove() di Iterator
>    - Se si stanno cercando elementi da rimuovere attraverso un iteratore, deve poi essere usato il metodo remove() dell'iteratore stesso per renderlo «consapevole» dei cambiamenti alla «sua» collezione

***

## Liste
- E get(int index)
- int indexOf(Object o)
>[!NOTE]
> `ArrayList<E>`
> 
> Quando il numero di elementi è prossimo alla capacità dell'array, viene istanziato un nuovo array di dimensione maggiore
>>    - la dimensione è abbastanza stabile
>>    - è necessario un accesso indicizzato
> Costruttori:
```java
ArrayList<E>() // initial capacity of ten
ArrayList(Collection<? extends E> c) 
// Crea e inserisce gli elementi della collezione
ArrayList<E>(int initialCapacity) // initial capacity of ?
```

>[!NOTE]
> `LinkedList<E>` (lista concatenata)
>
>>   - la dimensione può variare anche significativamente
>>   - gli accessi sono perlopiù sequenziali
> Costruttori:
```java
LinkedList<E>() // lista vuota
LinkedList<E>(Collection<? extends E> c) 
// Riempie in ordine del iteratore
```

#### DiaDia es.

## Osservazioni
```java
java.util.List
java.util.ArrayList

add(E element) // Aggiungere in ArrayList<E>
```
in ***LinkedList*** è possibile
```java
addFirst();
addLast();
getFirst();
getLast();
removeFirst();
removeLast();
```
***

## Ordinamenti e Ricerche
- Comparable, Comparator
