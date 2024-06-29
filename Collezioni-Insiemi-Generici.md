## Sommario
>- L'interface Set<E>
>- Criteri equivalenza tra elementi
>- HashSet<E>
>   - Tavole Hash (intuizione)
>   - hashCode(), equals()
>- TreeSet<E>
>   - compare(), compareTo()
***
## Interface `Set<E>`
>[!NOTE]
> ***è una collezione che non contiene duplicati***
>
> Offre tutti e soli i metodi della interface `Collection<E>`, con la restrizione (riportata nel contratto) che le classi che la implementano si impegnano a non ammettere la presenza di elementi duplicati.
>
> E’ necessario stabilire un criterio di equivalenza tra gli elementi dell’insieme al fine di rilevare (e gestire) l'inserimento di duplicati

## Criteri equivalenza tra elementi
**SortedSet<E>:**
>- HashSet<E>
>    - usa `equals()` e `hashCode()`
>- TreeSet<E>
>    - criterio di ordinamento naturale `Comparable<E>` o come arg del costruttore `Comparator<E>`

## Tavole Hash
- Utilizzo liste concatenate per ovviare alle collisioni delle chiavi per le stringhe
### `equals()`
>- Riflessività
>- Simmetria
>- Transitività
>- x.equals(null) deve restituire false
>- x.equals(y) deve restituire true
```java
@Override
boolean equals(Object o){
 //Calciatore that = (Calciatore)o;
 return this.getX() == ((this.getClass())o).getX();
}
```
### `hashCode()`
```java
@Override
public int hashCode() {
  return this.getNome().hashCode() + this.getCognome().hashCode() + this.getNumeroMaglia();
}
```
>[!CAUTION]
>Ogni qualvolta si scrive un metodo equals() è necessario (OBBLIGATORIO) scrivere anche il corrispondente metodo hashCode()

> Molte classi della libreria standard già forniscono una implementazione del metodo hashCode()

## TreeSet
> [!NOTE]
>Comparable.compareTo() o Comparator.compare()
>- Garantisce che gli elementi siano ordinati in accordo ad un criterio di ordinamento
```java
TreeSet(); // natural ordering of its elements.
TreeSet(Collection<? extends E> c); 
// add and natural ordering of its elements.
TreeSet(Comparator<? super E> comparator); 
// sorted according to the specified comparator.
```

### Alberi di Ricerca Binari
>*Per utilizzare una simile struttura dati è necessario che gli elementi si possano confrontare ed ordinare*
>- implementare l'interface Comparable<E> o ad un comparatore (implementazione di Comparator<E>) esterno
>

```java
public class Persona implements Comparable<Persona> {
  Set<Persona> s = new TreeSet<Persona>();
  @Override
  public int hashCode() {}
  @Override
  public boolean equals(Object o) {}
  @Override
  public int compareTo(Persona that) {
    return this.getNome().compareTo(that.getNome());
  }
```
```java
public class ComparatorePersone implements Comparator<Persona> {
  @Override
  public int compare(Persona p1, Persona p2) {
    return p1.getNome().compareTo(p2.getNome());
  }
}
public class Persona {
  ComparatorePersone cmp = new ComparatorePersone();
  Set<Persona> s = new TreeSet<Persona>(cmp);
  }
```
***
## Riassunto
>`TreeSet<E>` verifica l'esistenza di duplicati
>- tramite il metodo compareTo(), ed il tipo E deve implementare l'interface Comparable<E>;
>- oppure, tramite il metodo compare() dell’interfaccia Comparator una cui istanza gli è stata fornita all’atto dell’istanziamento (costruttori).
>> Meno efficiente


>`HashSet<E>` verifica l'esistenza di duplicati
>- tramite i metodi hashCode() e equals() del tipo E


## `NavigableSet<E>` - Skip
Specializzazione di `SortedSet<E>` denominata `NavigableSet<E>`
- E pollFirst() / E pollLast() 
    - Retrieves and removes the first (lowest) [last (highest)] element, or returns null if this set is empty
- `NavigableSet<E> descendingSet()`
```java
NavigableSet<E> subSet(E fromElement, boolean fromInclusive, E toElement, boolean toInclusive)
```