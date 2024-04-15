## Studio di Caso
### La qualità del codice rimane bassa
> [!NOTE]
>Esempio In `DiaDia`:
>- Per introdurre un nuovo comando dobbiamo:
>- aggiungere un elemento nell'array ElencoComandi
>- aggiungere un metodo nella classe DiaDia
>- modificare il metodo processaIstruzione(String)
>> 
>>- Ma proviamo a ragionare in termini di responsabilità ed a "pensare in avanti"
>> 
>> Ragionevole supporre che in futuro nel nostro gioco possano essere introdotti nuovi comandi
>>
>> Ogni comando introdotto dobbiamo modificare la classe DiaDia come abbiamo appena descritto, tale classe crescerà a dismisura

### Soluzione
>- DiaDia conosce e realizza i dettagli di tutti i comandi
>   - dovrebbe limitarsi a chiamare l'esecuzione di un comando, senza conoscerne i dettagli
>- La classe Comando va trasformata in una interface.
>- L'interface Comando deve offrire il metodo 
```java
public void esegui(Partita partita)
```
>- Tutti i comandi del gioco saranno realizzati da oggetti istanze di classi che implementano l'interface Comando:
>   - l'implementazione del metodo esegui(Partita partita) codifica la semantica del comando specifico
>
>la classe DiaDia sulla base delle istruzioni lette da tastiera l'implementazione opportuna del comando
>- Al comando istanziato chiederà quindi di eseguire il metodo esegui(Partita partita), senza preoccuparsi di come avverrà l'esecuzione

```java
private boolean processaIstruzione(String istruzione) {
  Comando comandoDaEseguire;
  FabbricaDiComandi factory = new FabbricaDiComandi()
  comandoDaEseguire = factory.costruisciComando(istruzione);
  comandoDaEseguire.esegui(this.partita);
  if (this.partita.vinta())
    System.out.println("Hai vinto!");
  if (!this.partita.giocatoreIsVivo())
    System.out.println("Hai esaurito i CFU...");
  return this.partita.isFinita();
}
```
- L'oggetto factory (istanza di FabbricaDiComandi) ha la responsabilità di creare un oggetto Comando.

Invochiamo semplicemente il metodo esegui() (che è polimorfo): in sostanza lasciamo al comando la responsabilità di eseguire il comando
- Spariscono dalla classe tutti i metodi che implementano i comandi.

```java
public interface Comando {

/**
* esecuzione del comando
*/
public void esegui(Partita partita);

}
```

## implementazione
La classe ComandoVai implementa il comando che permette di cambiare stanza
```java
public class ComandoVai implements Comando {
  private String direzione;

  public ComandoVai(String direzione) {
    this.direzione = direzione;
  }

  /**
  * esecuzione del comando
  */
  @Override
  public void esegui(Partita partita) {
    // qui il codice per cambiare stanza ...
  }
}
```
```java
@Override
public void esegui(Partita partita){
  Stanza stanzaCorrente = partita.getStanzaCorrente();
  Stanza prossima = null;
  if(direzione == null){
    System.out.println("Dove vuoi andare? Direzione");
    return;
  }
  prossimaStanza = ...
}
```

- I comandi possono avere un parametro
- Come facciamo ad impostarne il valore?
   - attraverso il costruttore 
      - Es. ComandoVai(String direzione)
   - oppure, introducendo (nella interface) un metodo setter
      - setParametro(String parametro)
```java
public interface Comando {

  /**
  * esecuzione del comando
  */
  public void esegui(Partita partita);

  /**
  * set parametro del comando
  */
  public void setParametro(String parametro);

}
```
Inserire setParametro nelle classi.
### FabbricaDiComandi
```java
public class FabbricaDiComandi {

public Comando costruisciComando(String istruzione) {
  
  Scanner scannerDiParole = new Scanner(istruzione);
  String nomeComando = null;
  String parametro = null;
  Comando comando = null;
  if (scannerDiParole.hasNext())
    nomeComando = scannerDiParole.next(); // prima parola: nome del comando
  if (scannerDiParole.hasNext())
    parametro = scannerDiParole.next(); // seconda parola: eventuale parametro
  if (nomeComando == null)
    comando = new ComandoNonValido();
  else if (nomeComando.equals("vai"))
    comando = new ComandoVai();
  else if (nomeComando.equals("prendi"))
    comando = new ComandoPrendi();
  else if (nomeComando.equals("posa"))
    comando = new ComandoPosa();
  else if (nomeComando.equals("aiuto"))
    comando = new ComandoAiuto();
  else if (nomeComando.equals("fine"))
    comando = new ComandoFine();
  else if (nomeComando.equals("guarda"))
    comando = new ComandoGuarda();
  else comando = new ComandoNonValido();
    comando.setParametro(parametro);
  return comando;
  }
}
```
Migliorato significativamente la qualità del codice della classe DiaDia.