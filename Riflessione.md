## Sommario
>- `java.lang.Class<T>`
>- Utilizzo della riflessione
>- Unchecked Cast Warning
>- Riflessione nello studio di caso
>   - DiaDia -> `FabbricaDiComandiRiflessiva`
>- Equivalenza tra oggetti di una gerarchia
>   - Esercizio

>*La riflessione è una caratteristica del linguaggio Java.*
>
>Permette di scrivere codice che introspettivamente analizza (e modifica) lo codice compilato (nello stesso linguaggio Java).
>

## java.lang.Class<T>

>Per ogni tipo T definito da un programma Java esiste un oggetto che descrive il tipo stesso
>- files `.class` 

>La classe generica java.lang.Class<T> 
>- Offre metodi che consentono di analizzare la definizione della classe

Singolton garantito di classe, ovvero esiste solo un istanza di un una classe.
- Aka. `static` 

I file `.class` vengono caricati come le dipendenza, appena prima che siano necessari.

Object provvede alle classi `.getClass()`
- Riferimento alla classe in base al tipo dinamico.
```java
import java.lang.reflect.Method;
import java.util.Iterator;

public class EsempioRiflessione {
    public static void main(String[] args) {
        Class<Iterator> classeDiIterator = Iterator.class;
        for (Method m : classeDiIterator.getMethods())
            System.out.println(m);
    }
}
```

## Uso della Riflessione
- Sviluppo di programmi con funzionalità complesse
- Alcuni framework, come JUnit 
   - il suo runner riesce a trovare i metodi annotati con @Test utilizzando proprio l’introspezione

### Caricamento a Tempo di Esecuzione di Oggetti Class

```java
public static Class<?> forName(String className)
```

String to Class
```java
Class<ComandoVai> classeDiVai = (Class<ComandoVai>) // warning: unchecked cast
Class.forName("it.uniroma3.diadia.comandi.ComandoVai");
Comando vai = (Comando)classeDiVai.newIstance();
```

Unchecked Cast Warning - TODO

### Studio di Caso
“vai nord” → it.uniroma3.diadia.ambienti.ComandoVai

(1) Lettura istruzione
- “vai sud”

(2) Costruzione nome della classe
-“it.uniroma3.diadia.comandi.ComandoVai”

(3) Caricamento dell’oggetto Class con Class.forName()

(4) Instanziamo un oggetto di tale classe con newInstance()

```java
public interface FabbricaDiComandi {
    public Comando costruisciComando(String istruzione) throws Exception;
}
```
es DiaDia

## Equivalenza tra oggetti di una gerarchia
TODO

