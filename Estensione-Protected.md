## Sommario:
>- Estensione nel caso di studio
>- Chiamate a metodi della superclasse
>- Accesso protetto ai membri
>- Overriding di metodi
>- Ancora sull'ereditarietà multipla
>- La gerarchia dei tipi
>- Considerazioni finali sui tipi
>- Esercizio: Overriding for Overloading

DiaDia con stanze "magiche":
- Stanza ordinaria, ha una descrizione, possiede una collezione di uscite, e può ospitare una collezione di attrezzi.
> - dopo N volte che in tale stanza viene posato (aggiunto) un qualsiasi attrezzo da parte del giocatore, la stanza inizierà a comportarsi «magicamente».
>   - l'attrezzo con nome 'chiave' e peso 2, la stanza memorizza un attrezzo con nome 'evaihc' e peso 4.
>- quando la stanza non si comporta magicamente, il comportamento rimane quello usuale.
>
>- stanza magica deve poter essere usata in qualsiasi punto in cui usiamo oggetti Stanza
>

### Cosa serve:
>
> - contatoreAttrezziPosati: memorizza il numero di attrezzi posati (aggiunti)
> - sogliaMagica: memorizza il numero di attrezzi da posare prima che si attivi il comportamento «magico» della stanza
> - SOGLIA_MAGICA_DEFAULT: valore di default per la soglia
>
> #### metodo privato:
>- private Attrezzo modificaAttrezzo(Attrezzo attrezzo) 
>   - che restituisce un attrezzo a partire dall'attrezzo passato come parametro
>- ridefinisce il metodo addAttrezzo(Attrezzo attrezzo) per implementare l'effetto magico
>- ha due costruttori: uno prende nome e soglia, l'altro solo il nome (e imposta la soglia al valore di default)

```java
public class StanzaMagica extends Stanza {
    private static final int SOGLIA_MAGICA_DEFAULT = 3;
    private int contatoreAttrezziPosati;
    private int sogliaMagica;

    public StanzaMagica(String nome) {
        this(nome, SOGLIA_MAGICA_DEFAULT);
    }

    public StanzaMagica(String nome, int soglia) {
        super(nome);
        this.contatoreAttrezziPosati = 0;
        this.sogliaMagica = soglia;
    }

    @Override
    public boolean addAttrezzo(Attrezzo attrezzo) {
        // Implement addAttrezzo method...
        return false;
    }

    private Attrezzo modificaAttrezzo(Attrezzo attrezzo) {
        StringBuilder nomeInvertito = new StringBuilder(attrezzo.getNome()).reverse();
        int pesoX2 = attrezzo.getPeso() * 2;
        return new Attrezzo(nomeInvertito.toString(), pesoX2);
    }
}

```

```java
@Override
public boolean addAttrezzo(Attrezzo attrezzo) {
    this.contatoreAttrezziPosati++;
    if (this.contatoreAttrezziPosati > this.sogliaMagica) {
        attrezzo = this.modificaAttrezzo(attrezzo);
    }
    return super.addAttrezzo(attrezzo);
}
```
>- I membri private della classe base non sono accessibili dall'esterno nemmeno da una sottoclasse
>- In Java esiste un altro modificatore di accesso, che consente di definire campi a cui sia consentito l’accesso da sottoclassi
#### È il modificatore di accesso `protected`
>- Un membro di una superclasse con accesso protetto è visibile a tutte le sottoclassi
> *Indipendentemente dal package di appartenenza*

```java
class Stanza {
  private String descrizione;
  protected Attrezzo[] attrezzi;
  protected numeroAttrezzi;
...
}
```

### [Livelli di visibilità in Java](https://it.wikibooks.org/wiki/Java/Modificatori_di_accesso)
![Livelli di visibilità in Java Immagine esplicativa](https://www.iprog.it/blog/wp-content/uploads/2014/03/Schermata-2014-03-22-alle-13.25.24.png)

`Default` o chiamata `Package Private`.


### Esercizio
>- Reimplementare StanzaMagica anche utilizzando l'estensione tra classi, impostando il modificatore di accesso delle variabili attrezzi e numeroAttrezzi della classe base Stanza a protected (anziché private)
>- Le successive evoluzioni del nostro studio di caso saranno un’occasione per vedere quali problemi la violazione dell'information hiding può comportare durante la manutenzione del codice...

### Controvarianza dei livelli di visibilità
Principio di Sostituzione (Faro nello studio della ereditarietà).
- sovrascritto → sovrascrivente
   - protected → protected
   - protected → public
   - public → public

Si può solamente allargare la visibilità, ma non si può togliere scendendo giù la gerarchia dei tipi.

# Part 2 pag 25
## Gerarchie di Classi

In Java una classe può essere estesa da molte classi, ma ogni classe estende sempre una ed una sola classe

***Non ci può essere «ereditarietà multipla» delle implementazioni***

> - Un'unica radice: Object
> - Ogni classe* ha una e una sola superclasse
> - Ogni classe può avere zero o più sottoclassi

#### Linearizzazione della derivazione delle classi (Non Java)

> Java si adotta una scelta molto conservativa:
> - ***una classe può implementare tante interfacce***
> - ma può estendere sempre e solo una unica superclasse

***Mixin***: Derivazione delle classi ma completamente distaccate.

## Implementazione di più Interfacce
```java
public interface Persona {...}
public class Dirigente implements Impiegato, Persona {...}
```

### Gerarchia delle Classi Lineare
In Java 8+
- metodi di interface con implementazioni di default

### L’importanza dei Tipi
La scelta dei corretti tipi da definire in un programma è un delicato esercizio di modellazione.

## Malattie:
>- «stringhite» `uso intensificato di stringhe rispetto ad altri tipi`
>- «mappite» `uso esagerato di collections`
>- [String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html) vs [StringBuilder](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/StringBuilder.html)
>   - StringBuilder si usa per oggetti mutabili
>   - String immutabile
>   - Non sono direttamente connessi tranne che per [CharSequence](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/CharSequence.html)
>

#### Esercizio
[Consiglio usare poliformismo](../Esercizio:-Overriding-for-Overloading)
