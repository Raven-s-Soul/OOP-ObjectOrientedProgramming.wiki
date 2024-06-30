## Sommario
>- `java.lang.Class<T>`
>- Utilizzo della riflessione
>- Unchecked Cast Warning
>- Riflessione nello studio di caso
>   - DiaDia -> `FabbricaDiComandiRiflessiva`
>- Equivalenza tra oggetti di una gerarchia
>   - Esercizio

***

***La riflessione è una caratteristica del linguaggio Java.***

>Permette di scrivere codice che introspettivamente analizza (e modifica) lo codice compilato (nello stesso linguaggio Java).


## `java.lang.Class<T>`
>[!NOTE]
>Per ogni tipo T definito da un programma Java esiste un oggetto che descrive il tipo stesso
>- files `.class` 
>
>La classe generica `java.lang.Class<T> `
>- Offre metodi che consentono di analizzare la definizione della classe
>
>>Singolton garantito di classe, ovvero esiste solo un istanza di un una classe.
>>> I file `.class` vengono caricati come le dipendenza, appena prima che siano necessari.

_**Object provvede alle classi `.getClass()`**_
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
> [!NOTE]
>- Sviluppo di programmi con funzionalità complesse
>- Alcuni framework, come JUnit 
>   - il suo runner riesce a trovare i metodi annotati con @Test utilizzando proprio l’introspezione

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
### Unchecked Cast Warning
>[!CAUTION]
>Un Unchecked Cast Warning viene emesso dal compilatore per informare che l’uso dei tipi non è abbastanza stringente da permettergli di offrire garanzie a tempo statico sull’assenza di errori di tipo a tempo dinamico

>### Studio di Caso
>“vai nord” → it.uniroma3.diadia.ambienti.ComandoVai
>
>(1) Lettura istruzione
>- “vai sud”
>
>(2) Costruzione nome della classe
>-“it.uniroma3.diadia.comandi.ComandoVai”
>
>(3) Caricamento dell’oggetto Class con Class.forName()
>
>(4) Instanziamo un oggetto di tale classe con newInstance()
>
>```java
>public interface FabbricaDiComandi {
>    public Comando costruisciComando(String istruzione) throws Exception;
>}
>```
>```java
>StringBuilder nomeClasse = new StringBuilder("it.uniroma3.diadia.comandi.Comando");
>nomeClasse.append( Character.toUpperCase(nomeComando.charAt(0)) );
>// es. nomeClasse: ‘it.uniroma3.diadia.comandi.ComandoV’
>nomeClasse.append( nomeComando.substring(1) ) ;
>// es. nomeClasse: ‘it.uniroma3.diadia.comandi.ComandoVai’
>comando = (Comando)Class.forName(nomeClasse.toString()).newInstance();
>comando.setParametro(parametro);
>return comando;
>```
>es DiaDia

### Note
- Il metodo `newInstance()` invoca il costruttore no-arg, che quindi deve essere visibile.

## Equivalenza tra oggetti di una gerarchia
>[!TIP]
>Il metodo polimorfo this.getClass() ritorna un riferimento al singleton associato con il tipo dinamico dell’oggetto «corrente»
>- Permette il controllo sul tipo dinamico di un oggetto

## Controlli sul Tipo Dinamico
> [!IMPORTANT]
>- La riflessione permette di codificare con relativa facilità alcuni controlli sul tipo dinamico di un oggetto
>- Basta aggiunge il tipo dinamico all’elenco delle proprietà confrontate
```java
@Override
public boolean equals(Object o) {
if (o==null || o.getClass()!=this.getClass()) return false;
else ... }

@Override
public int hashCode() {
return this.getClass().hashCode()+ ... /* altri hash da sommare... */;
}
```
## Gerarchia Totale e Disgiuntiva
### Refactoring di `equals()` & `hashCode()` con `abstract`
```java
public abstract class Persona {...
  @Override 
  public boolean equals(Object o) {
    if (o==null || o.getClass()!=this.getClass()) return false;
    Persona that = (Persona)o;
    return this.getNome().equals(that.getNome());
  }
  @Override 
  public int hashCode() {
    return this.getClass().hashCode() + this.getNome().hashCode();
  }
}

public class Studente extends Persona { ...
@Override
public boolean equals(Object o) {
return super.equals(o) && this.getCF().equals(((Docente)o).getCF());
}
@Override
public int hashCode() {
return super.hashCode() + this.getCF().hashCode();
}
```
## Gerarchia Parziale
>[!IMPORTANT]
>- E se invece avessimo perseguito la strada senza la classe Docente, ovvero aggiungendo il campo per il C.F. a Persona, lasciandolo comunque nullo per tutti gli studenti?
>- Si tratta di una gerarchia parziale: esistono oggetti che sono istanza della superclasse ma NON della sottoclasse
```java
public class Persona {
  private String cf; 
  ...
  @Override 
  public boolean equals(Object o) {
    if (o==null || o.getClass()!=this.getClass()) return false;
    Persona that = (Persona)o;
    return this.getNome().equals(that.getNome())
    && java.util.Objects.equals(this.getCF(), that.getCF()); // N.B. gestione null
  }  // java.util.Object's'
  @Override 
  public int hashCode() {
    return this.getClass().hashCode() + this.getNome().hashCode()
    + java.util.Objects.hashCode(this.getCF()); // N.B. gestione null
  }
}

public class Studente extends Persona {
  public Studente(String nome, String matricola) {
    super(nome, null); // Studenti senza C.F.
    this.matricola = matricola;
  }
  
  // The same as before
  @Override
  public boolean equals(Object o) {
    return super.equals(o) && this.getMatricola().equals(((Studente)o).getMatricola());
  }
  @Override
  public int hashCode() {
    return super.hashCode() + this.getMatricola().hashCode();
  }
}
```
***
## Conclusioni
>- La definizione di un criterio di equivalenza deve tenere conto di tutta la gerarchia.
>- Preferire soluzioni semplici
### Indicazioni per evitare i più comuni errori
>Laddove si utilizza Set<E>, Map<K,V> chiedersi sempre se per tutti i tipi attuali di E e K sia necessario definire un opportuno criterio di equivalenza
>- equals()/hashCode()
>- compareTo() e/o compare())
>- Se alla luce di questo ragionamento, lo stesso tipo dovrebbe supportare diversi criteri di equivalenza incompatibili, rivedere la modellazione