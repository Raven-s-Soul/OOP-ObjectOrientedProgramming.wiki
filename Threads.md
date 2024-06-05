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
```

Gia il thread quando fai .start() esegue direttamente run().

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