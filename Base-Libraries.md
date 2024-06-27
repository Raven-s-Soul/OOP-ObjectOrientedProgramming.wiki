## Librerie

Ogni buon programmatore dovrebbe saper utilizzare le librerie e saperle affrontare.

>- La più semplice che abbiamo utilizzato per adesso è "String".
>- Sapere come trovare e utilizzare altre classi.
>> Serve conoscere solo l’interfaccia, non l’implementazione

#### La documentazione delle librerie Java è in formato HTML
```
– javadoc
```

#### Class API: Application Programmers’Interface
> – Descrizione delle interfacce per tutte le classi della libreria

## La documentazione
>- nome della classe
>- descrizione generale della classe
>- lista dei costruttori e dei metodi
>- valori di ritorno e parametri per costruttori e metodi
>- descrizione dello scopo di ciascun costruttore e di ciascun metodo

#### non include
>- Campi privati (tutti i campi dovrebbero essere privati)
>- Metodi privati
>- Il corpo dei metodi e dei costruttori

#### Le classi che progettiamo dovrebbero essere documentate

### Elementi di una documentazione di una classe:
>- Il nome della classe
>- Un commento che descriva lo scopo e caratteristiche generali della classe
>- Un numero di versione
>- Il nome degli autori
>- Riferimenti ad altre classi
>- Documentazione per ciascun costruttore e per ciascun metodo

### Elementi di una documentazione di ciascun costruttore/metodo:
>- Nome e tipo di ciascun parametro
>- Una breve descrizione di ciascun parametro
>- Una descrizione dello scopo e della funzione del costruttore/metodo
>- Il nome del metodo
>- Il tipo di ritorno
>- Una descrizione del valore ritornato

### Per documentazione usare
```
javadoc
javadoc -h      //dettagli
javadoc *.java  //generare documentazione
```
## Forma generale Classe:
```java
/**
* Nome-classe: commento che descrive
* scopo e caratteristiche generali della classe
*
* @author nome-autore
* @see riferimento ad altra classe
* @see riferimento ad altra classe
* @version versione
*/
public class Nome-classe {
```

## Forma generale Costruttore:
```java
/**
* Commento che descrive scopo e caratteristiche
* generali del costruttore
*
* @param nome-parametro breve descrizione
*/
Nome-classe(...) {
```

## Forma generale Metodi:
```java
/**
* Commento che descrive scopo e caratteristiche
* generali del metodo
*
* @param nome-parametro breve descrizione
* @return valore di ritorno, breve descrizione
*/
public type nome-metodo(...) {
```

## Package
Le classi sono raggruppate in *package*.
>- Mantenere assieme classi concettualmente e logicamente correlate
>- Creare spazi di nomi che evitino conflitti
>- Definire un dominio di protezione (cfr modificatori di accesso)
>
>Una classe può usare tutte le classi dello stesso package e tutte le classi pubbliche di altri package.
### Accedere alle classi pubbliche di un altro package in due modi
```java
//Usando il nome completamente qualificato di una classe, 
//cioè anteponendo il nome del pacchetto alla classe:
java.util.Scanner s = new java.util.Scanner(input);
```

```java
//Importando la classe e scrivendone direttamente il nome
import java.util.Scanner;
...
Scanner s = new Scanner(input);
```

>- È bene organizzare il proprio codice organizzando le classi in package
>- Le classi che appartengono ad un package devono dichiarare la propria appartenenza al package tramite la dichiarazione
```java
package nome-package;
```
>- La dichiarazione di appartenenza ad un package deve comparire all’inizio del file
>- Una classe può appartenere al più ad un package

### Convenzione dei nomi
>- Il nome di un package deve essere univoco.
>- A tal fine di solito il nome del package comprende il nome del dominio Internet dell’organizzazione, scritto in ordine inverso
```java
package it.uniroma3.diadia;
```

```java
//classe può essere usata al di fuori del
//package solo se è dichiarata pubblica
package it.uniroma3.diadia;
public class Stanza {
...
}
```

>- Il nome di un package possiede una struttura gerarchica
>- Tale struttura deve trovare corrispondenza diretta nel file system
>- Ad esempio le classi del package

```java
it.uniroma3.diadia
```
>devono essere memorizzate nella cartella
```java
it/uniroma3/diadia
```

### IDE si occupa di tutto nel compilare.
>Implementazione sul compilare tramite non IDE non inclusa nei appunti attuali.

# Ricapitolazione
>- Java offre un insieme estremamente vasto e ricco di librerie
>- Le librerie sono documentate in un formato standard
>- Nella definizione delle nostre classi è possibile creare automaticamente documentazione standard
>- Usando opportunamente i commenti javadoc
>- Le librerie (e le applicazioni) sono organizzati in package
>- Creazione di uno spazio univoco dei nomi
>- Raggruppamento delle classi
>- Definizione di un nuovo livello di visibilità