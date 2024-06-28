## Sommario
> 
> - Riferimenti tipati
> - Java Interface
> - Principio di sostituzione
> - Polimorfismo e late binding
> - Tipo statico e tipo dinamico
> - Interfacce come ruolo

## Riferimenti Tipati
```java
Strumento s; // s riferimento al tipo "Strumento"


public class Musicista {
  private String nome;

  public Musicista(String nome) {
    this.nome = nome;
  }
  public void suona(Strumento s) {
    s.produciSuono();
  }
}
```
>- Il metodo suona(Strumento s) prende come parametro un riferimento ad un oggetto il cui tipo è Strumento
>- Nel corpo del metodo è possibile invocare su s tutti i metodi offerti dal tipo Strumento
>- intuiamo che Strumento offre il metodo public void produciSuono()


## Java Interface
>Una interface specifica un tipo in termini dei servizi, ovvero dei metodi, che questi può offrire.
>- non specifica i dettagli implementativi dei vari servizi, specifica solamente in che modo i servizi possono essere invocati (nome, parametri, tipo restituito)

```java
public interface Strumento {
  public void produciSuono();
}
```
>- L'interface Strumento definisce il tipo di oggetti che possono offrire il metodo produciSuono().
>
>- In una interface non c'è nessun dettaglio relativo alla implementazione
>   - Niente variabili
>   - Niente costruttori
>   - Niente corpo dei metodi
>   - Le interface non si possono istanziare
>   - Ma una classe può implementare una (o più) interface
>   - Una classe che implementa una interface garantisce che le sue istanze rispettino il tipo 11 specificato nella interface

```java
public class Tamburo implements Strumento {
  public void produciSuono() {
    System.out.println("bum-bum-bum");
  }
}
```
>`implements` serve a specificare che la classe Tamburo implementa l'interfaccia Strumento
>- Tamburo sono in grado di offrire i metodi del tipo Strumento

## Tipi, Sottotipi & Supertipi
>- interface definisce un tipo

>Se la classe C implementa una interface I diciamo che:
>- C è un sottotipo di I
>- I è un supertipo di C

### Esempio
> - Tamburo è un sottotipo di Strumento
> - Strumento è un supertipo di Tamburo

## Principio di Sostituzione
*Un sottotipo può essere usato al posto di un suo supertipo*
```java
public void suona(Strumento s){
  s.produciSuono();
}
```
Possiamo passargli anche un riferimento ad un oggetto istanza di una qualunque classe che implementi l'interfaccia Strumento

### Esempio
```java
public static void main(String[] args){
  Chitarra c = new Chitarra();
  Strumento t = new Tamburo();
  Musicista ludovico = new Musicista("Ludovico");
  ludovico.suona(c);
  ludovico.suona(t);
}
```

## Upcasting
La promozione da un tipo ad un suo supertipo viene chiamata upcasting
```java
Strumento s;
// variabile s: contiene un riferimento ad un oggetto che rispetta il tipo Strumento
Chitarra c;
// variabile c: contiene un riferimento ad un oggetto che rispetta il tipo Chitarra
c = new Chitarra();
// un oggetto Chitarra e ne abbiamo assegnato il riferimento alla variabile c
s = c;
// assegnato il riferimento all'oggetto c alla variabile s
```
Lecito perchè l'oggetto c è istanza della classe Chitarra che implementa il supertipo Strumento.

## Polimorfismo e late binding

Consideriamo:
```java
public class Musicista {
  private String nome;

  public Musicista(String nome){
    this.nome = nome;
  }

  public void suona(Strumento s){
    s.produciSuono();
  }
}
```

>- Cosa succede a tempo di esecuzione, quando al parametro s è legato un oggetto?
>- Ma il codice da eseguire non è noto se non a tempo di esecuzione
>
>***collegamento tra segnatura e corpo del codice da eseguire per produciSuono() viene stabilito solo a tempo di esecuzione ( late binding )***
>
>comportamento polimorfo del parametro formale Strumento s

***Aka. in runtime viene usato il tipo dinamico per la definizione dell interfaccia.***

## Tipo statico e tipo dinamico

```java
Strumento s = new Chitarra();
```
>- È lecita, per il principio di sostituzione
>- Qual è il tipo della variabile s?
>- Dobbiamo distinguere tra:
>   - Tipo statico
>   - Tipo dinamico

>Il tipo statico di s è Strumento
>- Il tipo statico è determinato a tempo di compilazione

***Il tipo dinamico è quello dell'oggetto realmente istanziato e quindi referenziato in memoria***
>
>Il tipo dinamico di s è Chitarra
>- Il tipo dinamico stabilisce quale sarà l'implementazione usata

Il tipo statico viene assegnato dal compilatore e determina l'insieme dei metodi che possono essere invocati

Il tipo dinamico interviene a tempo di esecuzione e determina l'implementazione che viene eseguita

> A tempo di esecuzione viene eseguito il metodo del tipo dinamico
>
> Il compilatore non solo non conosce, ma neanche può prevedere, in generale, i tipi dinamici

```java
for(int i=0; i<orchestra.length; i++) {
  int numeroAcaso = r.nextInt(3);
  if (numeroAcaso==0)
    orchestra[i] = new Chitarra();
  if (numeroAcaso==1)
    orchestra[i] = new Tamburo();
  if (numeroAcaso==2)
    orchestra[i] = new Tromba();
}
```

## Tipo Statico e Tipo Dinamico: Overloading

L'overloading dei metodi viene risolto dal compilatore, quindi staticamente
- se abbiamo un metodo sovraccarico il compilatore guarda il tipo statico dei parametri per decidere qual’è il metodo da invocare

#### L'overloading si risolve vedendo i tipi statici, il late-binding vedendo i tipo dinamici.

> [!TIP]
> Consigliato fare gli es.
>

## Interfacce come ruolo
>Una classe può implementare più di una interface.
>
>Ciascuna interface implementata da una classe rappresenta uno specifico "ruolo" che la classe può assumere.
>
>Ragionare sui ruoli (ed usare le potenzialità del polimorfismo) ci aiuta a produrre codice altamente riutilizzabile.

>Un problema noto che si presta naturalmente ad un comportamento polimorfo degli oggetti interessati: l'ordinamento.
>
>Supponiamo di avere una classe che modella un "orario", espresso in ore e minuti.
>
>Supponiamo di voler ordinare una collezione di oggetti.

```java
public class Orario {
  private int ore;
  private int minuti;
  public Orario(int ore, int minuti) {
    this.ore = ore;
    this.minuti = minuti;
  }
  public int getOre() {
    return this.ore;
  }
  public int getMinuti() {
    return this.minuti;
  }
  public boolean minoreDi(Orario o) {
    if (this.getOre() > o.getOre())
      return false;
    if (this.getOre() == o.getOre())
      return (this.getMinuti() < o.getMinuti());
      return true;
  }
  public String toString() {
    return this.getOre()+":"+this.getMinuti();
  }
}
```
Per ordinare la collezione creiamo una opportuna classe che offre questa funzionalità attraverso il metodo `ordina( Orario[] )`.

Un qualsiasi algoritmo di ordinamento, esempio il «selection sort»
```java
public class OrdinatoreOrari {

  public static void ordina(Orario[] lista) {
    int imin;
    for (int ord=0; ord<lista.length-1; ord++) {
      imin = ord;
      for (int i=ord+1; i<lista.length; i++)
        if (lista[i].minoreDi(lista[imin])) {
          Orario temp=lista[i];
          lista[i]=lista[imin];
          lista[imin]=temp;
        }
      }
    }
  }
}
```
>Affinché gli oggetti dell'array possano essere ordinati, l'unica proprietà che questi oggetti devono avere è quella di possedere un metodo minoreDi(Orario).
>
>In altri termini l'ordinamento funziona su oggetti che sappiano interpretare il ruolo di «essere confrontati»
>
>Creiamo l'interface Comparabile: gli oggetti delle classi che la implementano sono in grado di essere confrontati tramite il metodo minoreDi(Comparabile)

```java
public interface Comparabile {
  public boolean minoreDi(Comparabile c);
}
```

```java
public class Ordinatore {

  public static void ordina(Comparabile[] lista){
    int imin;
    for (int ord=0; ord<lista.length-1; ord++){
      imin = ord;
      for (int i=ord+1; i<lista.length; i++)
        if (lista[i].minoreDi(lista[imin])){  // A.minoreDi(B)
          Comparabile temp=lista[i];
          lista[i]=lista[imin];
          lista[imin]=temp;
        }
      }
    }
  }
}
```

```java
public class Orario implements Comparabile {
...

public boolean minoreDi(Comparabile c) {
  Orario o;
  o = (Orario)c;
  if (this.getOre() > o.getOre())
    return false;
  if (this.getOre() == o.getOre())
    return (this.getMinuti() < o.getMinuti());
    return true;
  }
  ...
}
```

>Per rispettare l'interface Comparabile il metodo minoreDi() deve prendere come parametro un oggetto Comparabile
>- public boolean minoreDi(Comparabile c)
>- Quando però scriviamo il codice, dobbiamo poter usare i metodi specifici della classe Orario (altrimenti non potremmo implementare il metodo!)
>- Il compilatore non ce lo permette: il tipo statico del parametro è Comparabile

> [!CAUTION]
>
>È necessaria allora una “forzatura” sul tipo del parametro
>- In particolare forziamo l’utilizzo (a tempo statico ed anche dinamico>>) del sottotipo
>- Questa operazione viene chiamata downcasting (in opposizione all’upcasting)

> [!CAUTION]
>Quando si opera il downcasting:
>- Informiamo il compilatore che vogliamo “forzarlo” ad usare un certo tipo statico
>- Lo stesso introduce (a tempo statico, durante la compilazione) nel codice oggetto un controllo da eseguirsi a tempo dinamico, durante
>l’esecuzione: la macchina virtuale verifica che l'operazione sia lecita e possibile
>- Ovvero verifica che l'oggetto sia di un tipo dinamico effettivamente sottotipo del tipo statico forzato
>- In caso contrario il programma abortisce sollevando una eccezione di tipo
>**java.lang.ClassCastException**