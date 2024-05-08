## Esercitazione 08/05

Scrivere il codice del costruttore di Aula e del metodo addStudente(Studente s)
> Domanda 1:
> - produrre una soluzione considerando che è possibile modificare la classe Studente
>
> Domanda 2:
> - produrre una soluzione considerando che NON è possibile modificare la classe Studente, ma è possibile definire altre classi
>
> Domanda 3:
> - come la domanda 1, ma l'insieme degli studenti deve essere ordinato e non è possibile introdurre altre classi

```java
public class Studente {
	private String nome;

	public Studente(String nome) {
		this.nome = nome;
	}

	public String getNome() {
		return this.nome;
	}
}

public class Aula {
	private Set<Studente> studenti;

	public Aula() {
		// scrivere il codice
	}

	public boolean addStudente(Studente studente) {
		// scrivere il codice
	}
}
```

## Esercizio 1
```java
public class Studente {
    private String nome;

    public Studente(String nome) {
        this.nome = nome;
    }

    public String getNome() {
        return this.nome;
    }

    @Override
    public int hashCode() {
        return this.nome.hashCode();
    }

    @Override
    public boolean equals(Object o) {
        Studente that = (Studente) o;
        return this.getNome().equals(that.getNome());
    }
}

public class Aula {
    private Set<Studente> studenti;

    public Aula() {
        this.studenti = new HashSet<Studente>();
    }

    public boolean addStudente(Studente studente) {
        return this.studenti.add(studente);
    }
}
```
## Domanda 2
```java
public class Studente {
    private String nome;

    public Studente(String nome) {
        this.nome = nome;
    }

    public String getNome() {
        return this.nome;
    }
}

public class Aula {
    private Set<Studente> studenti;

    public Aula() {
        this.studenti = new TreeSet<>(new ComparatoreStudenti());
    }

    public boolean addStudente(Studente studente) {
        return this.studenti.add(studente);
    }
}

import java.util.*;

public class ComparatoreStudenti implements Comparator<Studente> {

    @Override
    public int compare(Studente s1, Studente s2) {
        return s1.getNome().compareTo(s2.getNome());
    }
}
```
## Domanda 3
```java
public class Studente implements Comparable<Studente> {
    private String nome;

    public Studente(String nome) {
        this.nome = nome;
    }

    public String getNome() {
        return this.nome;
    }

    @Override
    public int hashCode() {
        return this.getNome().hashCode();
    }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (o == null || getClass() != o.getClass()) return false;
        Studente studente = (Studente) o;
        return Objects.equals(getNome(), studente.getNome());
    }

    @Override
    public int compareTo(Studente that) {
        return this.getNome().compareTo(that.getNome());
    }
}

public class Aula {
    private Set<Studente> studenti;

    public Aula() {
        this.studenti = new TreeSet<>();
    }

    public boolean addStudente(Studente studente) {
        return this.studenti.add(studente);
    }
}
```

Eclipse genera automaticamente il codice dei metodi `equals()` e `hashCode()`

- In Java 6 le funzionalità offerte da SortedSet<E> sono state rinconsiderate ed estese
- Allo scopo si aggiunta una specializzazione di SortedSet<E> denominata NavigableSet<E>

`pollFirst()` / E `pollLast()`
- Retrieves and removes the first (lowest) [last (highest)] element, or returns null if this set is empty

`NavigableSet<E> descendingSet()`
Returns a reverse order view of the elements contained in this set


## NavigableSet<E>: Viste Attive
## NavigableSet<E> e Retrocompatibilità