## Sommario
>- Overloading
>- Costruttore primario e costruttori secondari
>- La classe String
>   - Il metodo toString()
>- Diagramma degli oggetti
>- Array
>- Costanti
>- Variabili e metodi di classe

## Overloading
Caratteristica che permette ad un linguaggio di programmazione di definire molteplici metodi/funzioni/procedure con lo stesso nome
```java
// Numero di dati
public int add(int a, int b) { 
  return a + b; 
}
public int add(int a, int b, int c) {
  return a + b + c;
}
// Tipo e l’ordine
public double add(int a, double b) {
  return a + b;
}
public double add(double a, int b) {
  return a + b;
}
```
*Compilatore a decidere quale versione di un metodo sovraccarico invocare.*
- Già durante la compilazione (a tempo statico)
- La scelta è definitiva, scritta nei .class generati

## Overloading di Operatori
Tipo `+` esegue sia la somma che la concatenazione delle String.

## Costruttore “Primario” e “Secondari”
```java
public Oggetto(Part part, int x, int y) {
  this.part= part;
  this.x= x;
  this.y= y;
}
public Oggetto() {
  this(new Part(0) , 0 , 0);
}
```
## String
String per rappresentare sequenze di caratteri immutabili
```java
String ratSpinning = new String("shimmy shimmy ya!");
... 
// Entrambe sono lecite.
String ratSpinning1 = "swalla!";
String ratSpinning2 = new String("swalla!"); 
assertNotEqual(ratSpinning1 , ratSpinning2 );           // Non sono la stessa cosa.
System.out.println(ratSpinning1.equals(ratSpinning2));  // Hanno la stessa informazione

ratSpinning.length();                                   // 17
ratSpinning1.length();                                  // 7
ratSpinning.charAt(0);                                  // 's'
ratSpinning.indexOf('!');                               // 16
ratSpinning.indexOf("ya");                              // 14
ratSpinning.indexOf("X");                               // -1 not found
...
string.replace(stringa1,stringa2);
```

## toString()


```java
```
```java
```
```java
```
```java
```