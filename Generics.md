## Introduzione
*Notare che le coppie sono una forma molto rudimentale di collezione*

>La classe Coppia deve offrire dei servizi per gestire una coppia di oggetti del medesimo tipo:
>- Metodi per ottenere/cambiare
>   - il primo elemento della coppia
>   - il secondo elemento della coppia

### Possibile Soluzione Basata sul Polimorfismo
Definiamo una classe che gestisce una coppia di oggetti istanza di Object.
```java
public class Coppia {
    private Object primo;
    private Object secondo;

    public Coppia() {}

    public Coppia(Object primo, Object secondo) {
        this.primo = primo;
        this.secondo = secondo;
    }

    public Object getPrimo() {
        return this.primo;
    }

    public Object getSecondo() {
        return this.secondo;
    }

    public void setPrimo(Object primo) {
        this.primo = primo;
    }

    public void setSecondo(Object secondo) {
        this.secondo = secondo;
    }
}
```

### Funziona
```java
import org.junit.Test;
import static org.junit.Assert.*;

public class CoppiaSenzaGenericsTest {
    @Test
    public void testCheCompilaEdEsegue() {
        Coppia coppia = new Coppia();
        String pippo = new String("Pippo");
        String pluto = new String("Pluto");
        Persona p1 = new Persona(pippo);
        coppia.setPrimo(p1);
        Persona p2 = new Persona(pluto);
        coppia.setSecondo(p2);
        Persona persona = (Persona) coppia.getPrimo();
        assertSame(p1, persona);
    }
}
```
### Compila ma crasha in run-time
```java
import org.junit.Test;
import static org.junit.Assert.*;

public class CoppiaSenzaGenericsTest {
    @Test
    public void testCheCompilaMaNonEsegue() {
        Coppia coppia = new Coppia();
        String pippo = new String("Pippo");
        String pluto = new String("Pluto");
        Persona p1 = new Persona(pippo);
        Persona p2 = new Persona(pluto);
        coppia.setPrimo(pippo);
        coppia.setSecondo(pluto);
        assertSame(pippo, ((Persona) coppia.getPrimo()).getNome()); // (Persona) coppia.getPrimo()) genera un crash
    }
}
```
***obiettivo: coppie di oggetti dello stesso tipo***

***risultato: coppie di oggetti non necessariamente dello stesso tipo!***

## Tipi e Metodi Generici
```java
public class Coppia<T> {...} // <T> oppure T, E, V ...

public class Coppia<T> {
    private T primo;
    private T secondo;

    public Coppia(T primo, T secondo) {
        this.primo = primo;
        this.secondo = secondo;
    }
    public T getPrimo() {
        return this.primo;
    }
    public T getSecondo() {
        return this.secondo;
    }
    ...
   // Mutabili
   public void setPrimo(T primo) {
        this.primo = primo;
   }
   public void setSecondo(T secondo) {
        this.secondo = secondo;
   }
}
```
## Generics Multiply
```java
public class Esempio<T, S> {...}
```

## Classi Wrapper
>- int → Integer
>- double → Double
>- float → Float
>- char → Character
>- boolean → Boolean

```java
int i = 18;
Integer iwrap = new Integer(i);
...
int value = iwrap.intValue();
```

### Metodi più frequentemente usati:
- metodi `xxxValue()`
- metodi `valueOf()` e `parseXxx()`
- metodo `equals()`

## Boxing/Unboxing
In sostanza una tecnica di conversione automatica di tipi primitivi nei corrispondenti oggetti di un tipo wrapper e viceversa

- int     → float
- float   → int
- int     → Integer
- Integer → int

### Attenzione allo Zucchero (Sintattico)

## Upper-Bounded
Significa: un riferimento ad un oggetto (qui usato come parametro di un metodo) del tipo generico Coppia istanziato sullo stesso tipo T, o su un suo sottotipo, su cui è istanziata la coppia/oggetto corrente Coppia<T>.
```java
public class Coppia<T> {
  ...
  public void copyAll(Coppia<? extends T> c)
  ...
}
```
***un riferimento ad un oggetto Coppia istanziato su `T` o su un qualsiasi supertipo di `T`***
```java
Coppia<? super T>
```

## Metodi Statici Generici
```java
// prende come parametro una coppia e ne inverte gli elementi
// (il primo elemento diventa il secondo e viceversa)
public static <T> void reverse(Coppia<T> c) {
  T tmp = c.getPrimo();
  c.setPrimo(c.getSecondo());
  c.setSecondo(tmp);
}

// prende due parametri: una coppia ed un elemento; riempie
// entrambi gli elementi della coppia con l'elemento ricevuto
static <T> void fill(Coppia<? super T> coppia, T elemento){
  coppia.setPrimo(elemento);
  coppia.setSecondo(elemento);
}

// Non confonderlo con copyAll()
static <T> void copy(Coppia<? super T> dest, Coppia<? extends T> src) {
   dest.setPrimo(src.getPrimo());
   dest.setSecondo(src.getSecondo());
}
```

### La Regola Mnemonica PECS
Semplice regola per ricordare il tipo dei parametri formali nelle segnature di collezioni
- `P`roducer `E`xtends `C`onsumer `S`uper

1) Utilizzare <? extends T> per i parametri di collezioni che “producono” elementi
2) Utilizzare <? super T> per i parametri di collezioni che “consumano” elementi

```java
static <T> void fill(List<? "super" T> list, T obj)
static <T> boolean addAll(Collection<? "super" T> c, T... elements)
static <T> void copy(List<? "super" T> dest, List<? "extends" T> src)

static void reverse(List<?> list) 
// <?> Preferibile quando non è strettamente 
// necessario dare un nome al tipo formale
```
***
[Oracle Generics Tutorial](https://www.oracle.com/technetwork/java/javase/generics-tutorial-159168.pdf)

[Angelika Langer Java Generics](http://www.angelikalanger.com/GenericsFAQ/JavaGenericsFAQ.html)