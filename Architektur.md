Das folgende Kapitel ist eine Übersicht der Architektur des Projektes. Es hat nicht den Anspruch eine Technische Dokumentation der Architektur zu sein, sondern einen Überblick der Komponenten des Projektes zu verschaﬀen.

*Bemerkung:* Im folgenden werden alle Pfade relativ zu compilerbau-WS17-18/project angegeben.

Insgesamt besteht das Projekt aus drei Unterprogrammen. Um maximale Widerverwendung zu gewährleisten wurden die Kernfunktionen in einer Bibliothek (Library) zusammengefasst. Diese Bibliothek ist unter src zu ﬁnden. Sie besteht wiederum aus folgenden Komponenten:

1. Lexer
2. Parser
3. Typchecker
4. Codegenerierer

Des Weiteren wurde ein Terminal User Interface (TUI) entwickelt, womit die Funktionen des Compilers ausgeführt werden können. Da die Funktionen in der Bibliothek implementiert sind, linked das TUI gegen die Bibliothek. Es basiert auf der argparser Bibliothek 1 und ist unter cli/main.hs zu ﬁnden.

Das Letzte Unterprogramm ist das Testframework, welches unter test zu ﬁnden ist und gleichermaßen wie das TUI gegen die Bibliothek linked.

## Implementierung der Hauptbibliothek

Ziel der Entwicklung der Hauptbibliothek war es einzelne Funktionen für das Lexen, Parsen, etc. zur Verfügung zu stellen. Als gemeinsame Datenstruktur wurde eine abstrakte Syntax verwendet. Die abstrakte Syntax ist unter *src/ABSTree.hs* zu ﬁnden. Des weiteren gibt es eine Lexer.lex methode, welche eine Liste an Tokens erzeugt. Anschließend erstellt der Parser mit *Parser.parse* aus dieser Liste eine abstrakte Syntax. Allgemein ist eine abstrakte Syntax eine Liste von Klassen. Da Java eine typisierte Sprache ist transformiert der Typchecker die abstrakte Syntax zu einer getypten abstrakten Syntax mittels *Typechecker.checkTypes*. Der Codegenerator erstellt dann mit *Codegen.GenerateClassFile. genClass* anhand der getypten abstrakten Syntax den Bytecode.

Die Implementierung des jeweiligen Schrittes ist unter den entsprechenden Ordnern zu ﬁnden.

| Komponente        | Pfad             |
| ------------- |:--------------------:|
| Lexer         | src/Lexer/Lexer.x    |
| Parser        | src/Parser/Parser.y  | 
| Typchecker    | src/TypeChecker.hs   |  
| Codegenerator | src/Codegen/*        |
| Testframework | test/*               |


## Implementierung des Testframeworks

Das Testframework besteht aus 3 Teilen. Aus dem Framework-Kern, den einzelnen Tesfällen und Beispielprogramme, für die der Compiler korrekte Übersetzungen liefert. 

### Framework-Kern

Der Framework-Kern implementiert die grundlegenden Funktionen zum automatisierten Testen von Testfällen und befindet sich unter **test/Utils/SUnit.hs**

### Testfälle

Die Testfälle befinden sich in den Ordnern **Correct** (für korrekte Testfälle) und **Wrong** (für entweder syntaktisch falsche Testfälle, oder Tesfälle, bei denen ein Typfehler auftritt).

Ein Testfall ist wie folgt implementiert:

Innerhalb des jeweiligen Ordners (Correct bzw. Wrong) liegen weitere Ordner mit den jeweiligen Namen der Testfälle. Innerhalb des Ordners liegt eine Class.java Datei, die das jeweilige Java-Programm repräsentiert. Neben der .java Klasse liegt in diesem Ordner noch eine Haskell-Datei namens Steps.hs. Diese Datei enthält die einzelnen Schritte des Compilers: 

* Zu erwartende Tokens
* Zu erwartende abstrakte Syntax
* Zu erwartende getypte abstrakte Syntax

Neben der Steps.hs liegt noch eine Classfile.hs Datei bei. Diese enthält die Struktur des zu erwartenden Classfiles (im Haskell-Format).

Ingesamt besteht das Test-Framework aus 21 gültigen und 12 ungültigen Testfälllen.

### Aufbau eines Testfiles

Ein Testfile ist wie folgt aufgebaut (hier am Beispiel der leeren Klasse - Ordnername EmptyClass):

Zugrunde liegende Java-Datei (gespeichert als **Class.java**)

```java
class Test {
}
``` 

Zugehörige **Steps.hs**

```haskell
module  Correct.EmptyClass.Steps where

import           ABSTree
import           Codegen.Data.ClassFormat
import           Data.HashMap.Lazy        (fromList)
import           Lexer.Token

emptyTokens = [Lexer.Token.CLASS,
              Lexer.Token.IDENTIFIER "Test",
              Lexer.Token.LEFT_BRACE,
              Lexer.Token.RIGHT_BRACE
              ]

emptyABS = [Class "Test" [] []]
emptyTypedABS = [Class "Test" [] []]
```

### Automatisiertes testen der Tesfälle

Damit Testfälle automatisiert ausgeführt werden können, müssen sogenannte Unit-Tests angelegt werden. Die einzelnen Tests wurden in **test/UnitTests/** angelegt. Ein neuer Unit-Test für den TypChecker kann beispielsweise in **test/UnitTests/TypeTests.hs** wie folgt angelegt werden:

```haskell 
TypeUnit "Correct/WhileLoopCondition" whileLoopConditionTypedABS
``` 

whileLoopConditionTypedABS repräsentiert in diesem Fall die zu erwartende getypte abstrakte Syntax des Java-Files **Correct/WhileLoopCondition/Class.java**. Damit diese eingebunden werden kann, wurden die Testfälle in Haskell als Module implementiert und können somit einfach importiert werden.

### Ausführen des Testframeworks

Innerhalb der **test-core repl** können die Tests dann automatisiert ausgeführt werden.

![Test-core repl](https://github.com/Pfeifenjoy/compilerbau-WS17-18/blob/master/figs/test-core.gif?raw=true)

### Beispielprogramme

Neben den Tesfällen, die lediglich die reine Funktionalität des Compilers abdecken, gibt es noch eine Reihe von *realistischeren* Anwendungsprogrammen für den Compiler. Diese finden sich unter **test/ExampleProgramms** und wurden über das Aufrufen des erzeugten .class-Files mit *normalen* Java-Programmen (und einer Ausgabe über System.out.println) getestet.

* Fakultät
* Fibonacci (rekursiv)
* Fibonacci (iterativ)
* Abgerundete Wurzel
* Gauß-Summe 
* Multiplikaton
* a^b
* Primzahlentest und nächste Primzahl bestimmen