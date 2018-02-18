Neben den reinen Testfällen für die Funktionalität enthält das Testframework auch einige Beispielprogramme. Diese wurden mit 'normalen' Java-Programmen aufgerufen.

## Aufrufen von erzeugten Class-Files

Zunächst muss ein Beispielprogramm mithilfe des jc Tools übersetzt werden (in test/ExampleProgramms/).

```cabal exec jc -- Fibonacci/Class.java``` 

Das jc-Tool erzeugt das zugehörige ClassFile - in diesem Fall Fibonacci.class.

Anschließend kann mit den beigefügten Test-Java-Files die Funktionalität überprüft werden. Beispielsweise mit der TestFib.java Datei für die Fibonacci Klasse:

```java
class TestFib {
    public static void main(String[] args) {
        Fibonacci f = new Fibonacci();

        System.out.println(f.getFib(32));
    }
}
```

Da die Fibonacci.class im gleichen Verzeichnis wie die TestFib.java Datei liegt, wird diese automatisch gefunden (da der Classpath implizit das gleiche Verzeichnis ist) und kann mittels ```javac TestFib.java``` mit dem *normalen* Java-Compiler übersetzt werden. Anschließend kann die TestDatei, die das von jc erzeugte ClassFile nutzt wie folgt aufgerufen werden:

```java TestFib```
