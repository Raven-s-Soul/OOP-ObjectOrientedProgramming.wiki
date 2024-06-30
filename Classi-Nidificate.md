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
>    - Cose sfarfugliate sul utilizzo del `final` per le variabili utilizzate.

## Nidificate Anonime

```java
```
```java
```