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
- Il metodo suona(Strumento s) prende come parametro un riferimento ad un oggetto il cui tipo è Strumento
- Nel corpo del metodo è possibile invocare su s tutti i metodi offerti dal tipo Strumento
- intuiamo che Strumento offre il metodo public void produciSuono()


## Java Interface
Una interface specifica un tipo in termini dei servizi, ovvero dei metodi, che questi può offrire.
- non specifica i dettagli implementativi dei vari servizi, specifica solamente in che modo i servizi possono essere invocati (nome, parametri, tipo restituito)

```java
public interface Strumento {
  public void produciSuono();
}
```
- L'interface Strumento definisce il tipo di oggetti che possono offrire il metodo produciSuono().

- In una interface non c'è nessun dettaglio relativo alla implementazione
   - Niente variabili
   - Niente costruttori
   - Niente corpo dei metodi
   - Le interface non si possono istanziare
   - Ma una classe può implementare una (o più) interface
   - Una classe che implementa una interface garantisce che le sue istanze rispettino il tipo 11 specificato nella interface

```java
public class Tamburo implements Strumento {
  public void produciSuono() {
    System.out.println("bum-bum-bum");
  }
}
```
*implements* serve a specificare che la classe Tamburo implementa l'interfaccia Strumento
- Tamburo sono in grado di offrire i metodi del tipo Strumento

## Tipi, Sottotipi & Supertipi
- interface definisce un tipo

Se la classe C implementa una interface I diciamo che:
- C è un sottotipo di I
- I è un supertipo di C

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
- possiamo passargli anche un riferimento ad un oggetto istanza di una qualunque classe che implementi l'interfaccia Strumento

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
- Lecito perchè l'oggetto c è istanza della classe Chitarra che implementa il supertipo Strumento.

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

- Cosa succede a tempo di esecuzione, quando al parametro s è legato un oggetto?
- Ma il codice da eseguire non è noto se non a tempo di esecuzione

***collegamento tra segnatura e corpo del codice da eseguire per produciSuono() viene stabilito solo a tempo di esecuzione ( late binding )***

comportamento polimorfo del parametro formale Strumento s

//TODO Better explaing

## Tipo statico e tipo dinamico

```java
Strumento s = new Chitarra();
```
- È lecita, per il principio di sostituzione
- Qual è il tipo della variabile s?
- Dobbiamo distinguere tra:
   - Tipo statico
   - Tipo dinamico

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

## Interfacce come ruolo



```java

```
```java

```
```java

```