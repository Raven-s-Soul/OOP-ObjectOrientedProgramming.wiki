## Obbiettivo
- Rafforziamo la comprensione del legame tra l’overloading e l’overriding in Java svolgendo un particolare esercizio
- Vogliamo invocare un metodo sovraccarico proprio sulla base del tipo dinamico del suo parametro e NON sulla base del suo tipo statico
- N.B. NON è possibile farlo con i meccanismi offerti direttamente dal linguaggio Java
– In Java i metodi sovraccarichi sono risolti sulla base del tipo STATICO e mai sulla base del tipo DINAMICO!
- Mostriamo come mediante l’overriding di un metodo polimorfo ed il late-binding sia possibile «simulare» la risoluzione di un metodo sovraccarico sulla base del tipo dinamico di un parametro

## Esercizio
Consideriamo un semplice esempio: è data una gerarchia di tipi avente come radice l’interface Forma e sottotipi concreti Quadrato, Cerchio,... ma non è possibile cambiarne il codice

```java
public interface Forma {}

public class Cerchio implements Forma {
    private int raggio;

    public Cerchio(int raggio) {
        this.raggio = raggio;
    }

    public int getRaggio() {
        return this.raggio;
    }
}

public class Quadrato implements Forma {
    private int lato;

    public Quadrato(int lato) {
        this.lato = lato;
    }

    public int getLato() {
        return this.lato;
    }
}
```
NON è possibile modificare l’interface Forma per aggiungere il metodo
`public float getArea();`

```java
public class CalcolatoreDiArea {
    public float areaDi(Cerchio c) {
        int r = c.getRaggio();
        return 3.14f * r * r;
    }

    public float areaDi(Quadrato q) {
        int l = q.getLato();
        return l * l;
    }

    public static void main(String args) {
        CalcolatoreDiArea calcolatore = new CalcolatoreDiArea();
        Forma cerchio = new Cerchio(1);
        Forma quadrato = new Quadrato(2);
        System.out.println(calcolatore.areaDi(cerchio));  // ERRORE: NON COMPILA
        System.out.println(calcolatore.areaDi(quadrato)); // ERRORE: NON COMPILA
    }
}
```
L’interface Forma viene cambiata per ospitare un metodo che permetta a tutti i tipi di forme di «accettare» un generico `Calcolatore`:
```java
public interface Forma {
public float accetta(Calcolatore c);}
```
Questo deve saper distinguere tutti i tipi di forme della gerarchia
```java
public interface Calcolatore {
public float calcola(Cerchio c);
public float calcola(Quadrato q);}
```

Design Pattern
```java
@Override
public float accetta(Calcolatore c) { // N.B. il tipo statico
    // di this è quello della classe corrente, qui Cerchio
    return c.calcola(this); // tipo statico Cerchio
}
```

## Solution
```java
public interface Forma {
    public float accetta(Calcolatore c);
}

public class Cerchio implements Forma {
    // Implementation of Cerchio class...
    @Override
    public float accetta(Calcolatore c) {
        return c.calcola(this);
    }
}

public class Quadrato implements Forma {
    // Implementation of Quadrato class...
    @Override
    public float accetta(Calcolatore c) {
        return c.calcola(this);
    }
}

public interface Calcolatore {
    public float calcola(Cerchio c);
    public float calcola(Quadrato q);
}
```

