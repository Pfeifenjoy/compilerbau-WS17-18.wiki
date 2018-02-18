Im folgenden werden die Schritte zur Installation des Compilers beschrieben.

## Voraussetzungen

Es werden folgende Programme benötigt.

* GHC >= v8.0.1
* Cabal >= v1.24.0
* JRE >= 1.8
* Git >= 2.14.3

## Erstellungsprozess

Um den Java Compiler zu bauen muss zuerst das Repository heruntergeladen werden. Hierzu kann git verwendet werden. Falls Git nicht auf dem Rechner installiert ist, kann das Repository alternativ auch über das WebUI von Github heruntergeladen werden.

```bash
git clone \
        -b 'v1.0.0' --single-branch --depth 1 \
        git@github.com:Pfeifenjoy/compilerbau-WS17-18.git
```

Dadurch wird das Repository in den Ordner „compilerbau-WS17-18“ geladen.

Anschließend muss in den Ordner des Quellcodes gewechselt werden. Dieser kann mit Hilfe von Cabal erstellt und installiert werden. Durch cabal install wird das Kommando jc installiert. Falls sich jc nicht im Pfad beﬁndet kann es alternativ mit ```cabal exec jc``` ausgeführt werden.

```bash
cd compilerbau-WS17-18/project
cabal install
cabal configure
cabal build
```

Sollten benötigte packages nicht installiert sein, müssen sie vorher ggf. mittels ```cabal update``` und ```cabal install``` installiert werden.

## Ausführen des Testframeworks

Das Testframework ist eine Haskell Testsuite, welche in Cabal erst aktiviert werden muss. Nachdem, oder während, das Project installiert wurde, müssen folgende Befehle ausgeführt werden.

```bash
cabal configure --enable-tests
```

Anschließend kann mit dem Befehl ```cabal test --show-details streaming``` das Testframework ausgeführt werden oder mit ```cabal repl test-core``` in den interaktiven Modus gesprungen werden.

```bash
cabal repl test-core
> main -- Anzeiger der Testinformationen
```

Mithilfe der main Funktion können dann die Testfälle ausgeführt werden und deren Ergebnisse angezeigt werden.

## Bedienung des Compilers

Das Programm jc bekommt als Argument eine Liste von Java Quelldateien, und generiert daraus Class-Files. Mithilfe des ﬂag -l LOG, e.g. cabal exec jc -- -l log *.java, wird eine log-Datei erstellt, welche die abstrakte Syntax etc. beinhaltet. Eine genauere Beschreibung der Abstrakten Syntax ist unter compilerbau-WS17-18/project/src/ABSTree.hs zu ﬁnden.

Der Hilfetext kann mittels ```cabal exec jc -- -h``` generiert werden.

```bash
usage : jc [source-files...] [-l  LOG] [-v] [-h] [--version]

mandatory arguments:
 source-files                  Path to the sources which are
                               compiled.

optional arguments:
 -l, --log  LOG                Specify log file.
 -v, --verbose                 Show extra information
 -h, --help                    show this help message and exit
 --version                     print the program version and exit
```

![Java Compiler](https://raw.githubusercontent.com/Pfeifenjoy/compilerbau-WS17-18/master/figs/tui.gif)