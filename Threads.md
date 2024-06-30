## Legge di Moore
>Dirittura di arrivo, nella miniaturizzazione.
>
>Architetture Multi-core.

### Programmazione concorrente
>Introduzione, ma nulla di che.

## Java Thread
> Flusso di esecuzione che condivide le stesse risorse.
> - Variabili atomiche (evitare che i thread tocchino le variabbili in contemporanea).
>
>Processo: allocazione autonoma delle risorse. (I dati non sono condivisi)
>- Modi opposti di utilizzo
>
>Colli di bottiglia, dati condivisi utili per la memoria nei server.
>
>La condivisone dei dati è nel heap per i threads.
>

```java
#include Java.lang.Thread;
Thread.start(); // chiamata asincrona
// interfaccia "Runnable"
Thread.join();  // aspetta la fine del thread
```

La VM poi da il lavoro al thread.

```java
public class PrintA implements Runnable {
  @Override
  public void Run(){
    <...>
  } 
}
public class MainThread {
  public static void main(String[] args) {
    Thread t = new Thread(new PrintA()):
    t.start();
    for (int j=0; j<100; j++)
      System.out.println(“Sono Main”);
  }
}
```

***Gia il thread quando fai .start() esegue direttamente run().***

### Assunzione di progresso finito

### thread.join()
>Attende che il thread aspetta che il thread finisce.

## Decomposizione Parallela
>Speed up, del singolo programma sequenziale.
>
>> I java thread possono accedere al multi-processing.
>> - I thread possono essere passati tra i vari core fisici, i quale è nascosto al programmatore.

- Esempio -> Vedere le slide.
- Non dice molto di utile

## Esempio: Estensione della Classe Thread
```java
public class GreeterA extends Thread implements Runnable {
  @Override
  public void run() {
    System.out.println(“Hello! I’m A”);
  }
}
public class GreeterB extends Thread implements Runnable {
  @Override
  public void run() {
    System.out.println(“Hello! I’m B”);
  }
}
public class MultiGreeter {
  public static void main (String[] args) {
    Thread greeterA = new GreeterA();
    Thread greeterB = new GreeterB();
    Thread threadA = new Thread(greeterA);
    Thread threadB = new Thread(greeterB);
    threadA.start();
    threadB.start();
  }
}
```