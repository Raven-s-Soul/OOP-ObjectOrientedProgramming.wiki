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
