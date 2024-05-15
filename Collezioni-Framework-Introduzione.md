Iterable -> Collection -> Set / List / Map

Set<E> : SortedSet
- Collezione no dup e no index
List<E> : N/A
- Lista normale but with index
Map<K,V> : SortedMap
- Coppia Key and Value no dup 1 key 1 value

Implementazione:
- List<E>
-  ArrayList<E>
-  LinkedList<E>
- Set<E>
- HashSet<E>
- TreeSet<E>
- Map<K,V>
-  HashMap<K,V>
-  TreeMap<K,V>

Metodi Base Collection<E> :

- boolean isEmpty();
- int size();
- boolean contains(Object element);
- boolean add(E element);
- boolean remove(Object element);
- Iterator<E> iterator();

Metodi Bulk :
- boolean containsAll(Collection<?> c);
- boolean addAll(Collection<? extends E> c);
- boolean removeAll(Collection<?> c);
- boolean retainAll(Collection<?> c);
- void clear();

P18	

Iterare una collezione: Iterator<E>

Gli iteratori sono creati invocando il factory
method iterator()

Iterator<E>, munita dei metodi
-  boolean hasNext()
-  E next()
-  void remove()

Metodi:

next();
- eccezione (che interrompe il programma) java.util.NoSuchElementException
hasNext()

Vedere Esempio P28
```java
@Test(expected = NoSuchElementException.class)
public void testNext_oltreLaFineSollevaEccezione() {
Iterator<String> it = this.vuota.iterator();
it.next();
```


```java
Iterator<Attrezzo> iteratore = this.attrezzi.iterator();
while (iteratore.hasNext()) {
	Attrezzo a = iteratore.next();
	…
}

// Oppure
for(Attrezzo a : this.attrezzi)
	a.func();
```

Rimuovere elementi da una collezione

P36