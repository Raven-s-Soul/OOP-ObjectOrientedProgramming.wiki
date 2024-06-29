# Sommario
>- Interface Map<K,V>
>   - Operazioni tipiche sulle mappe
>- Implementazioni di Map<K,V>
>   - unicità delle chiavi
***
## Mappe
> [!NOTE]
>Una mappa (o dizionario, o array associativo) è una collezione di coppie chiave-valore (entry), *** HashMap ****.
>- Le chiavi, in quanto tali, sono uniche.
>- Ad ogni chiave può essere associato un solo valore.
## Metodi Base
`V put(K chiave, V valore)`
>inserisce la coppia chiave-valore nella mappa;
>- se la chiave esiste già, allora il valore viene aggiornato e il metodo ritorna il valore vecchio
>- se la chiave non esiste viene inserita una nuova coppia, e il metodo ritorna null

`V get(Object chiave)`
>restituisce il valore associato alla chiave, null se la chiave non esiste nella mappa.

`V remove(Object chiave)`
>rimuove la coppia associata alla chiave e lo ritorna il valore

`boolean containsKey(Object chiave)`
>verifica se la chiave è presente nella mappa

`void putAll(Map<K,V> mappa)`
>inserisce nella mappa tutte le coppie della mappa passata come parametro

`void clear()`
>elimina tutte le coppie dalla mappa

`Set<K> keySet()`
>restituisce in un insieme tutte le chiavi

`Collection<V> values()`
>restituisce in una collezione tutti i valori

## Implementazioni di Map<K,V>
>Nel Java Collection Framework Map<K,V> e Set<K>
>- l’implementazione di HashSet<K> si basa su una istanza di HashMap<K,?>

Abbiamo diverse implementazioni di Map<K,V>, e SortedMap<K,V>, rispettivamente:
>- HashMap<K,V>
>>   - `hashCode() equals()`
>- TreeMap<K,V>
>>l'unicità delle chiavi in TreeMap<K,V> è «indotta» dal criterio di ordinamento delle chiavi stesse:
>>- Ordinamento «Naturale»: attraverso il metodo compareTo() delle chiavi (e le chiavi devono quindi implementare Comparable<K>), oppure
>>- Ordinamento «Esterno»: tramite il metodo compare() di un comparatore esterno Comparator<K> (passato al costruttore della mappa)

- Esempio + Esercizio - Skip
- Stanza Refactory for DiaDia - Skip

>Tipica domanda di POO:
>- *Ti ho do oggetti con delle proprietà, collezione che raggruppa in base a una proprietà.*

>[!WARNING]
> ***Boxing/Unboxing*** ricordare di usare i wrapper

***

## NavigableMap<K,V>
>Una specializzazione di SortedMap<K,V> denominata NavigableMap<K,V>
>- Implementata anche da TreeMap<K,V>
>- Valgono tutte le stesse considerazioni già fatte per NavigableSet<E> 

## Sovrautilizzo del JCF
Un ultimo invito alla cautela nell’uso immotivamente complicato delle collezioni nel JCF
```java
Map<String, Map<String, Set<Studente>>>
```
`java.lang.String` come strumento di modellazione universale [StringlyTyped](http://c2.com/cgi/wiki?StringlyTyped).