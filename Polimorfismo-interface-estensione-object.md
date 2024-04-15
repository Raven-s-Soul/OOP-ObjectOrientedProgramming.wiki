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




```java
```
```java
```
```java
```
```java
```
```java
```
```java
```