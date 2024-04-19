## Sommario
>- Riferimenti ad Oggetti
>   - Molteplici riferimenti verso lo stesso oggetto
>   - Riferimenti ed Effetti Collaterali
>- Riferimenti e passaggio dei parametri per valore
>- Metodi che restituiscono riferimenti
>- Riferimento nullo e NullPointerException
>- Campo d’Azione delle variabili e Shadowing
>- La parola chiave this
>- Convenzioni di Stile

## Riferimenti ad Oggetti

```java
Oggetto A;                     // Dichiaro.
A = new Oggetto("A");          // Usando new creo un "Oggetto" e ci punto.
Oggetto B = new Oggetto("B" ); // Creo e punto a un altro "Oggetto".

Oggetto C = A;
A = new Oggetto("A");
assertNotEquals( C , A );      // Ovvero A e C punto a Oggetti differenti.

Oggetto C = A;
assertEquals( C , A );         // Ovvero A e C punto allo stesso oggetto.
```

## Effetti Collaterali
```java
assertEquals( C , A );        
```
>*Conferma che una modica passando da A o C è equivalente.*

## Riferimenti per Valore
Quando una variabile contenente un riferimento è passata come argomento ad un metodo
>- il passaggio è per valore
>- viene copiato il riferimento contenuto nell’argomento
>- l'oggetto a cui fa riferimento NON viene copiato

#### Esercizi vari Skip

## Riferimento Nullo
*In Java esiste un solo letterale di tipo riferimento ad oggetto: null*
>- Indica l’assenza di un reale riferimento ad un oggetto esistente

## NullPointerException
Aka. (runtime-exception) è quando ***"cerchi di accedere a un riferimento null"***

## Campo d’Azione delle Variabili e dei Parametri 
Dovresti mettere tutti gli attributi privati e tramite set/get [encapsulation](https://en.wikipedia.org/wiki/Encapsulation_(computer_programming)) accederci.

## Shadowing
Evitare momenti dove non si sa quale delle variabile è usata tramite ***this*** che fa riferimento alla variabile della classe stessa.
```java
public void metodo (int Valore){
  this.Valore = Valore; 
}
```

## Convenzione di Stile
- Adottiamo comunque la convenzione di usare sempre e comunque this per referenziare variabili di istanza

### Motivazioni:
- si evita lo shadowing
- si favorisce la leggibilità del codice
