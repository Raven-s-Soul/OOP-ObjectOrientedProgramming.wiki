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

> ***List<E>*** : N/A
>- Lista normale con index
>>-  ArrayList<E>
>>-  LinkedList<E>

> ***Set<E>*** : SortedSet
> - Collezione senza duplicati e senza index
>>- HashSet<E>
>>- TreeSet<E>

> ***Map<K,V>*** : SortedMap
>- Coppia Key, Value - no duplicati (1 key = 1 value)
>>-  HashMap<K,V>
>>-  TreeMap<K,V>

### Metodi Base Collection<E>
>- boolean isEmpty();
>- int size();
>- boolean contains(Object element); // usa equals()
>- boolean add(E element);
>- boolean remove(Object element); // usa equals()
>- Iterator<E> iterator();
### Metodi Bulk
>- boolean containsAll(Collection<?> c);
>- boolean addAll(Collection<? extends E> c);
>- boolean removeAll(Collection<?> c); // usa equals()
>- boolean retainAll(Collection<?> c);
>- void clear();

***
# Interface Collection
### Set<E>
Offre tutti e soli i metodi della interface Collection, con la restrizione che le classi che la implementano si impegnano a non ammettere la presenza di elementi duplicati.
>- sarà necessario utilizzare un meccanismo di modellazione del criterio di equivalenza tra elementi dell’insieme
>- bisognerà utilizzarlo per definire un criterio di equivalenza tra gli elementi ospitati nell'insieme

### List<E>
***Possono contenere elementi duplicati*** e hanno delle operazioni specifiche, quali:
> - `Accesso posizionale`: permette di accedere agli elementi di tipo E in base alla loro posizione nella lista (in maniera simile a quanto avviene per gli array)
> - `Ricerca`: permette di ricercare la posizione di un elemento nella lista

### Map<K,V>
*Collezione di coppie chiave-valore*, operazioni specifiche, quali:
>- Accesso per chiave: ottenere il valore associato ad una chiave
>- Cancellare una coppia in cui compare una chiave
>- Inserire una nuova coppia nella mappa
>- Ottenere una collezione contente tutte le chiavi o tutti i valori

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

## Iterare una collezione: Iterator
Gli iteratori sono creati invocando il factory method `iterator()`, munita dei metodi:
>-  boolean hasNext()
>   - true se e solo se esiste un altro elemento da scandire
>-  E next() 
>   - Restituisce il prossimo elemento della collezione nella scansione corrente ed avanza
>   - Eccezione (che interrompe il programma) java.util.NoSuchElementException
>-  void remove()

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

## Rimuovere elementi da una collezione

P36