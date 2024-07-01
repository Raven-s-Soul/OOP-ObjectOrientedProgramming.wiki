## Sommario
>- Definizione dei Tipi in Java
>- Java Record (Java 16+)
>    - Introduzione
>    - Sintassi
>    - Semantica
>- Sealed Types (Java 17+)
>    - Sigillatura di un tipo
>    - Sintassi
>    - Semantica
>    - Applicazioni
>    - Sealed ed Astrazione
>    - Quando sigillare
>    - Sealed vs Enum
>- Gerarchie Sigillate con Record
>- o `instanceof <Type> t`
***

## Java Record (Java 16+)
***Permettono di modellare oggetti immutabili***
- Tutti i record definiti hanno come supertipo comune java.lang.Record
- Proprio per mantenere semplice ed auto-contenuta l’implementazione, i java record, così come anche gli enum, vengono implicitamente considerati final e non possono essere estesi ne dichiarati abstract

```java
public record Punto(int x, int y) implements Forma {
  @Override
  public Punto trasla(int dx, int dy) {
    return new Punto(x()+dx,y()+dy());
  }
}
```
>Il costrutto di record, come anche i tipi sealed, si utilizzano quando si ha l’intenzione di esporre i sottotipi di una gerarchia
```java
assertEquals(new Punto(2,3), new Punto(2,3));
assertNotSame(new Punto(2,3), new Punto(2,3));
assertEquals(2, new Punto(2,3).x());
assertEquals(3, new Punto(2,3).y());
assertEquals("Punto[x=2, y=3]", new Punto(2,3).toString());
```
Il metodo toString() viene automaticamente definito
>I metodi accessori prendono il nome della proprietà (ad es. .x() ): NON hanno i prefissi tipici dei metodi getter

> [!CAUTION]
> È possibile anche aggiungere altri metodi, anche statici.
>
> NON si possono invece dichiarare altre variabili di istanza.
***
## Sealed Types
***meccanismo per meglio controllare l’estensione dei tipi e «disaccoppiarla» dai meccanismi per la scelta della loro visibilità***
>Classi non final: chiunque e da dovunque può estendere una classe che gli risulta visibile ed accessibile
>
>Classi final: nessuno può estendere la classe sebbene sia accessibile

>[!NOTE]
>I tipi (classi, interface, ed i Java «record») possono partecipare a gerarchie con tipi «sealed», lett. “sigillati”
>- controllano esplicitamente l’insieme dei loro sottotipi che “permettono”: li elencano subito già in fase di loro definizione

```java
public sealed interface Forma permits Punto, Cerchio, Rettangolo, Gruppo {
  public void trasla(int dx, int dy);
}
final class Gruppo implements Forma {...}
non-sealed class Gruppo implements Forma {...}
sealed class Gruppo implements Forma {...}
```
>[!IMPORTANT]
>Un tipo sigillato può essere esteso/implementato solo dai sottotipi che ha elencato esplicitamente
>
>Per ciascuno dei sottotipi elencati dobbiamo decidere l’esito della sigillatura per ciascun sottotipo:
> - `final`: non potrà più essere esteso
> - `sealed`: sigillerà, ricorsivamente, i suoi sottotipi
> - `non-sealed`: potrà essere esteso come sempre

>Spesso i tipi sigillati si usano con i Java record

### In quale situazioni può convenire la sigillatura di un tipo e perché?
>Lasciar trapelare, al di là della “barriera astrattiva” creata dal supertipo comune, tutti i sottotipi di una gerarchia risulta utile in alcune, specifiche, situazioni
>
>Data una gerarchia di tipi, si può voler far arrivare agli utilizzatori
>- la conoscenza di tutti e soli i sottotipi che la compongono
>- la conoscenza delle loro implementazioni (magari perché banali)
>
> Quindi si «sigillando» una gerarchia “si espongono” definitivamente i tipi che la compongono
>
>Ogni qualvolta l’astrazione che un tipo illimitatamente aperto all’estensione introduce risulta mal ripagata
***
## Tipi Sealed vs Enum
Le costanti di un tipo enumerativo possono e devono avere uno stato immutabile
- Pertanto è possibile associare dei dati ad ogni costante enumerativa
```java
enum Planet {
  MERCURY (3.303e+23, 2.4397e6),
  VENUS (4.869e+24, 6.0518e6),
  EARTH (5.976e+24, 6.37814e6),
  ...
}
```
>Esempi e contro-esempi sulle slide.
***
## Esempi
```java
public sealed interface Forma permits Punto, Cerchio, Rettangolo, Gruppo {
  public Forma trasla(int dx, int dy);
}

public record Punto(int x, int y) implements Forma {
  @Override
  public Punto trasla(int dx, int dy) {
    return new Punto(x()+dx,y()+dy());
  }
}
```

```java
import java.time.LocalDateTime;

sealed interface Celestial {
  record Planet(String name, double mass, double radius) implements Celestial {}
  record Star(String name,double mass,double temperature)implements Celestial {}
  record Comet(String name,double period,LocalDateTime lastSeen)implements Celestial {}
}
```
## Tipi Sealed: Dettagli Finali
>[!CAUTION]
>La parola chiave sealed può essere applicata sia alle classi che alle interface
>- Invece è un errore applicarla ad una classe od un tipo già finale o implicitamente tale come gli enum (ed i java record)
>    - Non ha senso, e non compila, una classe od una interface segnata com non-sealed se non possiede un supertipo diretto marcato come sealed
*** 
## `obj instanceof <Type>`
***`instanceof`: operatore che restituisce un risultato booleano***
- Un costrutto sempre presente nel linguaggio Java ma spesso origine ad ineleganti downcast
```java
class Calcolatore {
  public static double calcolaArea(Forma f) {
    if (f instanceof Cerchio) `{
      Cerchio c = (Cerchio)f;
      return Math.PI * c.raggio() * c.raggio();
    }
  ...
  }
}
```
***
- [JEP 394: Pattern Matching for instanceof](https://openjdk.org/jeps/394)
- [JEP 395: Records](https://openjdk.org/jeps/395)
- [JEP 409: Sealed Classes](https://openjdk.org/jeps/409)