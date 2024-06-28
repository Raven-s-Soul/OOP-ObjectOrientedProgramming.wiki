## Sommario
>- Estensione di Interfacce
>- Estensione di Classi
>- La Classe `Object`

## Interface
Interfaccia che estende una interfaccia nota con nuovi metodi.
```java
public interface A {
  public void a1(int i);
  public String a2();
}
```
In Java (e analogamente in altri linguaggi) questo è possibile definendo una interface come una estensione di un'altra interface
```java
public interface B extends A {
  public void a1(int i);
  public String a2();
  public int b1();
}
```
Senza `extends A` non funzionerebbe
```java
A a = new ClasseCheImplementa_A();
B b = new ClasseCheImplementa_B();
a = b; // OK B è un sottotipo di A
```
>Usare correttamente l'estensione delle interface richiede esperienza
>- Il legame tra le due interface (tipo/sottotipo) è forte e deve essere ben giustificato dal dominio

Attraverso l’estensione delle interfacce è possibile definire nuovi tipi a partire da tipi già esistenti
- Riassumiamo tutti i meccanismi visti sinora per introdurre nuovi tipi in Java annunciando le linee guida per il loro utilizzo
- Esistono altri meccanismi (classi astratte, tipi enumerativi, classi nidificate) che per ragioni di natura prettamente didattica conviene rimandare

## Cosa si può estendere?
### Le Interfacce
>Permettono di definire nuovi tipi senza definire l’implementazione dei metodi che formano la specifica di tipo

### Le Classi
>Permettono di definire nuovi tipi ma richiedono l’implementazione di tutti i metodi che formano la specifica di tipo

### Le Classi Astratte
>Non trattate nel corso.

### Estensioni
- Estensione di interfacce
   - nuove interfacce definite come estensione di altre
   - nessun metodo nelle due interfacce possiede implementazione
- Estensione di classi
   - nuove classi definite come estensione di altre già esistenti
   - i metodi ereditano anche l’implementazione, che se necessario può essere sovrascritta ( override ).
- Per entrambe:
   - l’insieme dei metodi del tipo esteso comprende quelli pubblici del tipo base, più altri di nuova definizione

## Estensione di Classi
>L'estensione (o ereditarietà) consiste in:
>- aggiungendo campi (variabili e/o metodi) a quelli della classe originale
>- sovrascrivendo metodi della classe originale

### Terminologie
>La classe di partenza viene chiamata superclasse, o classe base, o classe genitore
>La classe definita per estensione a partire da una classe base viene chiamata classe estesa, o classe derivata, o sottoclasse, o classe figlia
>
>le classi sono organizzate in una gerarchia
>
>- La classe estesa conserva ("eredita") tutti i campi della classe base
>- La classe base viene considerata un supertipo della classe estesa
>

```java
public class Persona {
  private String nome;
  
  public Persona(String nome) {
    this.nome = nome;
  }

  public void setNome(String nome) {
    this.nome = nome;
  }

  public String getNome() {
    return this.nome;
  }

  public String toString() {
    return this.getNome();
  }
}
```

```java
public class Studente extends Persona {
  private String matricola;

  public Studente(String nome, String matricola) {
    // vediamo dopo
  }

  public void setMatricola (String matricola) {
    this.matricola = matricola;
  }

  public String getMatricola() {
    return this.matricola;
  }
  @Override
  public String toString() {
    // vediamo dopo
  }
}
```

Esempi Poliformismi
```java
public class ProvaPersona {
  public static void main(String[] args) {
    Persona p = new Studente("Paolo", "123456");
    p.setNome("Anna");
    System.out.println(p.getNome());
    Studente s = new Studente("Luigi","654321");
    s.setNome("Antonio");
  }
}

public class RiProvaPersona {
  public static void main(String[] args) {
  Persona p = new Studente("Paolo", "123456");
  p.setNome("Anna");
  p.setMatricola("33333"); // NON COMPILA!
  }
}
```
Se il metodo è ridefinito (overriding) si utilizza l'implementazione della classe estesa
- In definitiva si sceglie sempre l'implementazione del tipo dinamico
```java
@Override
public String toString() {
  return this.getNome() + " " + this.getMatricola();
}
```
# [17/04] Parte 2 


## Come usare il poliformismo tra istanze di sotto classi

```java
public class AltraProvaStudente{
  public static void main(String[] args) {

    Studente studente = new Studente("Paolo", "123456");
    Persona persona = new Studente("Anna", "654321");

    System.out.println(studente.toString());
    System.out.println(persona.toString());
  }
}
```
Macchina virtuale è l'unica che può creare gli oggetti tramite new e i costruttori.

#### Il costruttore di una classe estesa deve inizializzare:
- direttamente le proprie variabili di istanza
- indirettamente quelle ereditate dalla classe base

>Costruttore di `studente` delega chiama il costruttore di `persona`.
>
>Questa operazione in Java si effettua chiamando dal corpo del costruttore della classe estesa il costruttore della classe base mediante la parola chiave `super()` e specificando i parametri attuali del costruttore della classe base tipicamente sulla base dei parametri formali ricevuti.
```java
public Studente(String nome, String matricola) {
  super(nome);
  this.matricola = matricola;
}
```

In assenza di una chiamata esplicita, il compilatore ne inserisce automaticamente una al costruttore no-arg della superclasse.

#### La chiamata al costruttore della classe base deve essere la prima istruzione nel corpo del costruttore della classe estesa.

## La Classe Object
- Radice della gerarchia di tipi della classi di java.

E' una classe antenata, non esplicitamente dichiarata (offerta da java) l'estensione e derivazione dalla stessa.
- Metodi che hanno senso su tutti gli oggetti. (Tipo `toString()` -> `NomeClasse@indirizzoDiMemoria` )

*Documentazione di JavaDoc*:
```java
String toString();
boolean equals(Object O);
...
```
```java
@Override
public String toString() {
  return this.nome;
}
```
- Stampa il nome non piu `Classe@indirizzoDiMemoria`

> [!CAUTION]
>### Equals
> `public boolean equals(Object o)`
```java
// public class TestPersona 
@Test
public void testEquals() {
  Persona p1 = new Persona("Paolo");
  Persona p2 = new Persona("Paolo");
  assertEquals(p1, p2);
}

// public class  persona
@Override // overrides equals(Object o) di java.lang.Object
public boolean equals(Object o) {
  Persona that = (Persona)o; // ← (downcast)
  return this.getNome().equals(that.getNome());
}
```
>Utilizzare sempre l'annotazione @Override per ribadire al compilatore che si sta eseguendo una sovrascrittura
>- `@Override` risolve problemi.

#### Dire object è come dire di non sapere il tipo, tipo il (*void) in C.