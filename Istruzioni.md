# Istruzioni
## Quick start
Per lanciare l'applicazione (sono necessari i requisiti specificati [[qui|Prerequisiti]])
```
mvn clean install
mvn javafx:run
```
Maven si occuperà di installare tutte le dipendenze necessarie all'applicazione

## Packaging
Sono disponibili dei comandi Maven per ottenere una runtime custom dell'applicazione, contenente una JRE appropriata; oppure per creare un installer nativo per la piattaforma in uso.
### Immagine nativa ([[jlink|https://docs.oracle.com/en/java/javase/11/tools/jlink.html]])
```
mvn javafx:jlink
```
L'immagine output si troverà a `target/klotski`
### Installer nativo ([[jpackage|https://docs.oracle.com/en/java/javase/17/docs/specs/man/jpackage.html]])
```
mvn jpackage:jpackage
```
Verrà prodotto un installer per l'applicazione nativa **specifica per la piattaforma in uso** (es. Windows -> .exe) che, contenendo dipendenze e JRE, non necessiterà di ulteriori dipendenze a runtime.

## IntelliJ
Nel caso utilizzaste IntelliJ vengono fornite delle configurazioni per l'esecuzione di vari "step"
- **Test**: esegue tutti gli unit test
- **Solver**: lancia un'istanza locale del risolutore (immagine Docker)
- Maven
    - package: costruisce l'installer nativo (prima eseguire image)
    - clean: rimuove i prodotti della compilazione
    - install: installa le dipendenze specificate sul file pom.xml
    - run: compila ed esegue l'applicazione
    - image: crea un immagine runtime per l'applicazione

## Diagrammi e documentazione
La documentazione corredata si trova al seguente [[link|https://drive.google.com/drive/folders/1YeXZIv0I8A71u3VoL42PSkITvVEoP689?usp=sharing]]


