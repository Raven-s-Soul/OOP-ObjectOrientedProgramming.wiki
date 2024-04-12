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

Date le seguenti classi:
- Punto
- Cerchio
- Rettangolo

```java
public class Punto {
  private int x,y;
  public Punto (int x, int y) {
    this.x = x;
    this.y = y;
  }
  public void setX(int x){
    this.x = x;
  }
  public void setY(int y){
    this.y = y;
  }
  public int getX(){
    return this.x;
  }
  public int getY(){
    return this.y;
  }
}

public class Cerchio {
  private int raggio;
  private Punto centro;
  public Cerchio(Punto centro, int raggio) {
    this.raggio = raggio;
    this.centro = new Punto(centro.getX(), centro.getY());
  }
  public void trasla(int deltaX, int deltaY) {
    this.centro.setX(this.centro.getX() + deltaX);
    this.centro.setY(this.centro.getY() + deltaY);
  }
  public Punto getCentro() { return this.centro; }
    public int getRaggio() { return this.raggio; }
}

public class Rettangolo {
  private int altezza, base;
  private Punto vertice;
  public Rettangolo(Punto vertice, int altezza, int base) {
    this.altezza = altezza;
    this.base = base;
    this.vertice = new Punto(vertice.getX(), vertice.getY());
  }
  public void trasla(int deltaX, int deltaY) {
    this.vertice.setX(this.vertice.getX() + deltaX);
    this.vertice.setY(this.vertice.getY() + deltaY);
  }
  public Punto getVertice() { return this.vertice; }
  public int getBase() { return this.base; }
  public int getAltezza() { return this.altezza; }
}
```

Introdurre una classe GruppoDiForme `Un gruppo di forme può essere traslato`
- void trasla(int deltaX, int deltaY) `trasla tutto il raggruppamento (cioè tutti gli oggetti che compongono il raggruppamento)`

- void aggiungiForma(Forma forma) `aggiunge una forma al raggruppamento`