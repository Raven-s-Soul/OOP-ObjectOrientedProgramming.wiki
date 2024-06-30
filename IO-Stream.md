## Sommario
>- Gestione Input/Output in Java
>- Introduzione agli stream
>    - caratteri vs byte : charset ed encoding
>    - InputStreamReader
>    - Gerarchie per la gestione I/O in java.io:
>        - Reader/Writer
>        - InputStream/OutputStream
>- Esternalizzazione delle costanti
>    - java.util.Properties
>- Accesso alle risorse esterne
>    - Risoluzione dei nomi logici di risorse
>    - Class vs ClassLoader
***
## Gestione dell'I/O in Java
***Il package `java.io.*` di Java***
>[!IMPORTANT]
>La più importante astrazione per la manipolazione dell'I/O è quella di stream ( flusso )
>- «Stream»: collezione di dati a cui è possibile accedere sequenzialmente, accedendo ad un dato solo dopo aver acceduto al precedente nella sequenza
>    - Uno stream può essere di Input (lettura file, ecc ecc)
>    - Uno stream può essere di Output (scrivere file, ecc ecc)

### Stream: Caratteri vs Byte
> [!NOTE]
>Uno stream di byte può essere interpretato in molti modi
>- Stream di caratteri (testi)
>- Stream binari (es. immagini, eseguibili, .class, ecc. ecc.)

>[!TIP]
>Per accedere agli stream esistono classi che agiscono da «lettori» e «scrittori» estendendo queste classi astratte
>- Stream di caratteri: Reader e Writer
>- Stream di byte: InputStream, OutputStream
>
> Molti tipi di sorgenti e destinazioni:
>- Stringhe: StringReader, StringWriter
>- File: FileReader, FileWriter, FileInputStream

>Java internamente gestisce una variante della codifica UTF-16 per il charset unicode (a 16 bit) per permettere al tipo primitivo char di coprire gli alfabeti più diffusi

```java
Reader in = new InputStreamReader( new FileInputStream("test.txt"), "UTF-8") );
```
### Principali Metodi di Reader/Writer
***Reader***
>[!NOTE]
> - int read()
> - int read(char cbuf[])
> - int read(char cbuf[], int offset, int length)

***Writer***
>[!NOTE]
> - int write(int c)
> - int write(char cbuf[])
> - int write(char cbuf[], int offset, int length)

*Tutti questi metodi lanciano una checked exception: `java.io.IOException`*
> Per ottenere le segnature dei corrispondenti metodi in InputStream ed OutputStream basta sostituire:
> - char → byte
### Composizione per Decorazione
> Esempio - Il reader decorato è “iniettato” tramite costruttore nel «decoratore»
```java
Reader br = new BufferedReader(new FileReader(“file.txt”));
```

**Reading** 
>1) open a stream
>1) while more information
>1) read information
>1) close the stream

**Writing**
>1) open a stream
>1) while more information
>1) write information
>1) close the stream

```java
import java.io.*;

public class FileCopier {
    public static void main(String[] args) {
        FileReader in = null;
        FileWriter out = null;

        try {
            in = new FileReader(args[0]);
        } catch (FileNotFoundException e) {
            e.printStackTrace();
            return;
        }

        try {
            out = new FileWriter(args[1]);
        } catch (IOException e) {
            e.printStackTrace();
            return;
        }

        boolean eof = false;
        int c;

        try {
            while (!eof) {
                c = in.read();
                if (c != -1)
                    out.write(c);
                else
                    eof = true;
            }
        } catch (IOException e) {
            e.printStackTrace();
            return;
        }
        finally {
            try {
                if (in != null)
                    in.close();
                if (out != null)
                    out.close();
            } catch (IOException e) {
                e.printStackTrace();
            }
        }
    }
}
```
```java
public Map<String, Integer> countWordOccurrences(String fileName) throws IOException {
    Map<String, Integer> word2count = new HashMap<>();
    BufferedReader reader = new BufferedReader(new FileReader(fileName));
    String line;

    while ((line = reader.readLine()) != null) {
        Scanner scannerLinea = new Scanner(line);

        while (scannerLinea.hasNext()) {
            String word = scannerLinea.next();
            int count = 0;

            if (word2count.containsKey(word)) {
                count = word2count.get(word);
            }

            count = count + 1;
            word2count.put(word, count);
        }
    }

    reader.close();

    return word2count;
}
```
## `java.nio`
Versione migliorata di `java.io`

Alcune operazioni prima macchinose ora sono realizzabili con singoli metodi statici di utilità in `java.nio.file.Files`
```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.Paths;

public class FileCopyTest {
    public static void main(String[] args) throws IOException {
        Path source = Paths.get("src.txt");
        Path destination = Paths.get("copied.txt");
        Files.copy(source, destination);
    }
}
```

> ***DiaDia***

### «Esternalizzazione» delle Costanti
Scrivere in un file dei config o simili e peggere in run-time.

## java.util.Properties: Accesso alle Proprietà
***java.util.Properties è un sottotipo di Map<Object,Object> che gestisce una collezione di proprietà («property»), ovvero coppie di stringhe nome/valore***

>`String getProperty(String key)`
>
>`Object setProperty(String key, String value)`

>`Properties()`
>- Creates an empty property list with no default values.
>
>`Properties(Properties defaults)`
>- Creates an empty property list with the specified defaults.

## java.util.Properties: Lettura/Scrittura da Testo/XML
>
>***void load(InputStream inStream)***
>- reads a property list (key and element pairs) from the input byte stream. 
>
>***void load(Reader reader)***
>- Reads a property list (key and element pairs) from the input character stream in a simple line-oriented format.
>
>***void loadFromXML(InputStream in)***
>- Loads all of the properties represented by the XML document on the specified input stream into this properties table.
>
>***void store(OutputStream out, String comments)***
>- writes this property list (key and element pairs) in this Properties table to the output stream in a format suitable for loading into a Properties table using the load(InputStream) method
>
>***void store(Writer writer, String comments)***
>
>***void storeToXML(OutputStream os, String comment)***
>
>___void storeToXML(OutputStream os, String comment, String encoding)___



```java
import java.io.*;
import java.util.Properties;

public class EsempioProperties {
    public static void main(String[] args) throws IOException {
        Properties prop = new Properties();
        prop.setProperty("cfu_iniziali", "10");
        prop.setProperty("peso_max_borsa", "20");
        prop.store(new FileWriter("diadia.properties"), "Configurazione del gioco DIADIA");
        prop.storeToXML(new FileOutputStream("diadia.xml"), "Configurazione del gioco DIADIA");
    }
}
```
## Dipendenze da «Risorse»

> [!CAUTION]
>***Evitare***
>- `new FileReader("/home/rossi/diadia/diadia.properties")`
> 
>In generale è da evitare sempre l’utilizzo di percorsi assoluti (ovvero che dipendono dall’ambiente di sviluppo)


### Nomi Logici delle Risorse
>I servizi necessari sono offerti da due classi
>- java.lang.Class
>- java.lang.ClassLoader (responsabile caricamento classi)

***URL getResource(String name)***
> Finds a resource with a given name

***InputStream getResourceAsStream(String name)***
> Returns an input stream for reading the specified resource

>[!TIP]
>Esistono alcune sottili differenze: a differenza dei nomi delle classi, i nomi logici delle risorse usano ‘/’ come separatore, e possono essere:
> - Relativi: NON cominciano per ‘/’
> - Assoluti: cominciano per ‘/’

> ***Class vs Classloader***

```java
package p;
public class NameSolver {
    private static final String RNS_R = "p/r.txt";
    private static final String ABS_R = "/p/r.txt";
    private static final String REL_R = "r.txt";

    Class<?> clazz = this.getClass();
    ClassLoader loader = clazz.getClassLoader();

    System.out.println("ClassLoader.getResource(\\""+ABS_R+"\\")=\\t"+ loader.getResource(ABS_R));
}
```

***Per tenere separate le risorse dal codice sorgente è buona prassi creare una cartella apposita per contenerle***
- E’ però importante ricordarsi di includerla nel classpath

***
### Verifica «Preliminare» sulla Mancanza di Dipendenze Verso l’Ambiente di Sviluppo
`InputStream getResourceAsStream()`
permette di usare la risorsa anche dopo aver creato il .jar

> ***DiaDia***