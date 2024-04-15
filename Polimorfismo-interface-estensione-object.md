## Sommario
- Estensione di Interfacce
- Estensione di Classi
- La Classe `Object`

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
pag 35
```java

```
```java
```