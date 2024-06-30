## Sommario
>- Introduzione
>- Nidificazione di Classi (non statica)
>    - Interne
>    - Locali
>    - Anonime
>- Nidificazione Statica
>    - Classi
>    - Interfacce
***

## Introduzione

***Una classe nidificata è una classe dichiarata all'interno del corpo della definizione di un’altra classe***
```java
public class ClasseEsterna {
  ...
  class ClasseInterna {
    ...
  }
}
```

### Quattro varianti di classi nidificate
>[!IMPORTANT]
>_**Interne**_
>
>_**Locali**_
>> dichiarate all’interno di un blocco di codice direttamente nel corpo di un metodo
>
>_**Anonime**_
>> consentono di NON specificare il nome della classe concreta
>
> ***Statiche***
> 

> [!WARNING]
> ***Statiche*** vs ***Non Statiche***, differenza sostanziale.

## Nidificata Interna
```java
public class Outer {
  private String outerName = “outer”;
  ...
  public class Inner {
    private String innerName = “inner”;
    public void saluta() {
      return innerName + “ ” + outerName;
    }}}

Outer outer = new Outer();
Outer.Inner inner = outer.new Inner();
assertEquals(“inner outer”, inner.saluta());
```
*Ogni istanza di una classe interna è legata ad un singolo oggetto della classe esterna in cui viene dichiarata*

>[!TIP]
>Se la classe interna dichiara una variabile (di istanza o locale) con lo stesso nome di una variabile di istanza della classe esterna, quest’ultima risulterà non più accessibile:
> - `<Nome_OuterClass>.this.<Nome_Variabile>`

> `ArrayList<E>` e `Iterator<E>`
### Utilizzi delle Classi Interne
>- Raggruppare logicamente classi che vengono utilizzate assieme senza essere costretti a renderle tutte visibili esternamente
>- Favorire l'incapsulamento: una classe interna può accedere anche ai dati privati della classe esterna
>- Favorire la coesione: tenendo la dichiarazione di una classe interna ben vicina ai suoi unici utilizzi

## Nidificate Locali
> [!IMPORTANT]
>***Una classe locale è una classe definita all'interno di un blocco di codice***
>- “usa-e-getta”
```java
{
  class LocalInner {
  ...
  }
  LocalInner inner = new LocalInner();
}
```
>- Le classi locali non possono mai essere istanziate dall'esterno
>- Classico esempio: comparatori
>- Quando una classe locale fa riferimento ad una variabile locale, una copia del valore di tale variabile viene “catturata”
>    - Non potrà accedere (e tantomeno modificare) l’originale ma solo la copia
>    - accedere alle variabili visibili nel blocco di codice in cui vengono definite, purché siano dichiarate `final`

## Nidificate Anonime
> [!NOTE]
>***Le classi nidificate locali spesso sono classi usa-e-getta***
>- Le classi anonime permettono di definire ed istanziare una classe in un'unica espressione
```java
Comparator<Studente> comp = new Comparator<Studente>() {
  @Override
  public int compare(Studente s1, Studente s2) {...}
}; // ; necessario
```
> [!TIP]
> può esisterne solo un’istanza, creata al momento stesso della definizione di classe
>
>Le classi nidificate anonime sono sostanzialmente delle classi nidificate locali senza nome
>- riferimento all'oggetto della classe esterna dalla quale sono create mediante <Nome_OuterClass>.this
>- accedere alle variabili visibili nel blocco di codice in cui vengono definite, purché siano dichiarate `final`

## Codice Oggetto (.class) per Classi Nidificate
> le classi interne vengono salvate in file di nome
>- `<NomeOuter>$<NomeInner>.class`
>
> per le classi anonime, si usa un numero progressivo
>- `<NomeOuter>.class, <NomeOuter>.class ...`
>
> Per le classi locali:
>- `<NomeOuter><NomeLocal>.class`,
>- `<NomeOuter><NomeLocal>.class` ...

## Classi Statiche Nidificate
***Le classi nidificate statiche sono classi dichiarate all'interno di altre classi usando il modificatore static***
```java
public class Outer {
  ...
  public static class Nested {
    ...
  }
}
```
>Le classi statiche, sono diverse da tutte le altre tipologie di classi nidificate viste sinora
>- Le sue istanze NON sono create a partire da un oggetto della classe esterna
>- Pertanto un'istanza di una classe statica nidificata non mantiene alcun legame con gli oggetti della classe in cui viene dichiarata
### Utilizzo delle Classi Statiche
>Possono essere usate quando non si ha la necessità di avere un riferimento ad un oggetto della classe esterna ma ha ancora senso mantenere le due classi (esterna vs interna) “vicine”.

>***DiaDia Esercizio***