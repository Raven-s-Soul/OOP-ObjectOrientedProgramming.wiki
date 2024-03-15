> [!NOTE]
>## Identità
>
>Un oggetto può essere distinto dagli altri (anche e soprattutto da esemplari della stessa tipologia).
>

> [!WARNING]
> ## Stato
>
> Informazioni memorizzate in variabili di istanza (o campi o attributi).
>
> ### Proprietà 
>
> - Tipo: `Nome`, proprietà<sub>_1</sub>, proprietà<sub>_2</sub>, ...
>
> ### Rete di oggetti
> 
> Puntatori usati nei oggetti.
>

> [!NOTE]
> ## Comportamento degli oggetti
>
> Metodi: `funzioni` che si possono invocare sull'oggetto.
>

> [!TIP]
># Classe
>
>`Fabbrica` o `Stampo` di un tipo di oggetto.
>
> Costruttori <!TODO>

`Punto.java` - Notare il nome del file deve essere uguale al nome della classe.

```java
public class Punto{

private int x , y;

public void setX(int posX){
  x = posX;
}

public void getX(){
  return x;
}
 ...
}
```

```java
Punto origine = new Punto();
origine.setX(0);
origine.setY(0); 
```

