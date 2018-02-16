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