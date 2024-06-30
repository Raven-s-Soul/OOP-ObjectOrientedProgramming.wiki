## Contenuti
>- Classi astratte
>    - Metodi astratti
>    - Classi astratte o interface?
>- Metodi e Classi finali
>- Costanti enumerative
>    - Pre-Java 5
>    - Java 5 Enum
>    - Quando usarli
>    - Enum e Collezioni
***
## Classi astratte
> [!NOTE]
>- Le classi estese ereditano anche l'implementazione della classe base
>- La classe estesa è un sottotipo della classe base, quindi, vale il principio di sostituzione
>- le interface favoriscono il riuso del codice
>- Grazie al principio di sostituzione possiamo scrivere codice con metodi polimorfi
>

>[!IMPORTANT]
>Talvolta, classi diverse che implementano una medesima interface possono voler condividere anche una significativa porzione dell'implementazione
>> voler definire classi base pensate solo per essere estese e non per essere direttamente istanziate
>> - una parziale implementazione da condividere con le sottoclassi
>>     - variabili di istanza
>>     - implementazione di alcuni metodi «concreti»
>>     - implementazione di altri metodi «astratti»
>>> I metodi che rimangono privi di implementazione nella classe base possono poi essere «completati» nelle classi derivate

>[!CAUTION]
> ***Una classe astratta non può essere istanziata, ma possono essere istanziate le classi (concrete) che la estendono***
> - vale la relazione sottotipo-supertipo, e quindi il principio di sostituzione
> - ***I metodi `abstract` non hanno corpo***.
> - Sono `abstract` tutte le classi che hanno almeno 1 metodo `abstract` o che non ha ancora corpo.

> DiaDia esmpio

### Esempio
```java
public abstract class AbstractPersonaggio {
   <variabili in comune ...>
   public AbstractPersonaggio(String n, String s) {
     <...>
   }
  public String getNome() {
    return this.nome;
  }
  <...>
  abstract public String agisci(Partita partita);
  // Da implementare nelle implementazioni
  
  <...>
```

## Classi Astratte vs Interface

***Classe astratta***
> - pro: permette di riutilizzare l’implementazione
> - contro: limita fortemente le possibilità di estensione
>> Si testano i metodi concreti della superclasse direttamente

***Interface***
> - pro: nessun limite di estensione
> - contro: nessun meccanismo di riutilizzo del codice

***

## Metodi e Classi finali
>[!IMPORTANT]
>Per evitare che un metodo possa essere ridefinito si usa il modificatore final, ***no @Override nell'estends***.
> - ***Ovvero è la keyword per indicare che è una costante.***
```java
final float pi = 3.14;
public final int func() {...}
public static final class Ragna{ ... }
```

***
## Costanti enumerative

***Enum***
> Costanti Enumerative: valori costanti raccolti in insiemi finiti e stabili.
> - i 12 mesi dell’anno ed i 7 giorni della settimana
> - i 7 tipi di tetramino nel gioco Tetris!
> - i 4 punti cardinali

Pre Java-5
```java
public interface Direzione {
  // Da NORD in senso orario
  static final public int NORD = 0;
  static final public int OVEST = 1;
  static final public int SUD = 2;
  static final public int EST = 3;
}
```
```java
// soluzione diffusamente utilizzata
public final class Direzione {
  private int ordinal;
  private Direzione(int index) { this.ordinal = index; }
  public int getOrdinal() { return this.ordinal; }
  static public final Direzione NORD = new Direzione(0);
  static public final Direzione EST = new Direzione(1);
  static public final Direzione SUD = new Direzione(2);
  static public final Direzione OVEST = new Direzione(3);
  static private final Direzione[] cardinali = { NORD, EST, SUD, OVEST };
  static public Direzione[] values() { return cardinali; }
}
```
***After java-5***
```java
java.lang.Enum

public enum Direzione {
  NORD, EST, SUD, OVEST;
} // Si è un Array.
```
```java
public enum Direction {
  NORD() {
    @Override public Direction opposta() {
      return SUD;
  }
}, ...
  OVEST() {
    @Override public Direction opposta() {
      return EST;
    }
  };
  public abstract Direction opposta();
}
```
>- Per ogni Enum dichiarato il compilatore genera una sottoclasse (ad es. Direzione) della classe astratta generica `java.lang.Enum` che modella il tipo enumerato
>- Una sua sottoclasse per ciascun valore costante (ad es. NORD)
>- `public abstract class Enum<E extends Enum<E>> implements Comparable<E>`

### Metodi
***`ordinal()`***
> Index

***`name()`***
> Nome

>[!TIP]
>Può avere altri metodi.

```java
import static Direzione.*;

assertEquals(0, NORD.ordinal());
assertEquals(1, EST.ordinal());
assertEquals(2, SUD.ordinal());
assertEquals(3, OVEST.ordinal());
assertSame(Direzione.class, NORD.getDeclaringClass());
assertNotSame(Direzione.class, NORD.getClass());
assertNotSame(EST.getClass(), NORD.getClass());
assertSame(NORD, Direzione.valueOf("NORD"));

assertEquals("NORD", NORD.toString());
assertEquals("NORD", NORD.name());
```
### Enumerazioni: Criterio di Equivalenza
>- equals() e l’operatore == finiscono per modellare lo stesso criterio di equivalenza
>- hashCode() ritorna il valore restituito dal metodo ordinal()

###`values()` e `valueOf()`
```java
final Direzione[] expected = { NORD, EST, SUD, OVEST } ;
assertArrayEquals(expected , Direzione.values());

for(E c : E.values())
  System.out.println(c);

public static E valueOf(String name);
```

```java
import static Direzione.*;
public class DirezioneUtils {
  public static Direzione opposta(Direzione direzione) {
  switch (direzione) {
    case NORD: return SUD;
    case EST: return OVEST;
    case SUD: return NORD;
    case OVEST: return EST;
    default: return null;
  } } }
```

***Esercizzi*** + `java.util.EnumSet` + `java.util.EnumMap`