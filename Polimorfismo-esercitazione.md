## Esercizio L.java
```java
interface  C {
     public void dim(C c);
     public void dim(L l);
     public void dim(K k);
}

class K implements C {
     public void dim(C c) {
	System.out.println("K.dim(C) ");
     }
     public void dim(L l) {
	System.out.println("K.dim(L) ");
     }
     public void dim(K k) {
	System.out.println("K.dim(K) ");
     }
}

public class L implements C {
     public void dim(C c) {
	System.out.println("L.dim(C) ");
     }
     public void dim(L l) {
	System.out.println("L.dim(L) ");
     }
     public void dim(K k) {
	System.out.println("L.dim(K) ");
     }

     public static void main(String args[]) {
	C a = new K();
        C b = new L();
        a.dim(b); // R1
        L a1 = new L();
        a1.dim(a); // R2
     }
}
```

Qual'è la risposta giusta?
> - R1 = K.dim(C)
> - R2 = L.dim(C)
```java
a1.dim(a);
```
- dim invocata dal tipo dinamico di ***a1***, mentre di ***a*** il tipo statico.

`L'interprete decide in run-time quale funzione in base al tipo dinamico.`

## Polimorfismo Esercitazione

