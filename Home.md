# Die Programmiersprache Go

Go (golang) ist eine neue Programmiersprache, deren Entwicklung
maßgeblich von Google getragen wird. Die Sprache ist imperativ und
modular, mit Anleihen aus der Objektorientierung und funktionalen
Sprachen. In die Entwicklung flossen Erfahrungen mit zahlreichen
Sprachen ein, darunter C, C++, Java, Perl, Python und Algol.

Die Sprache, Standardbibliothek und Toolchain sind erstklassig dokumentiert.
Daneben gibt es eine Reihe von Newsseiten, Diskussionsforen und Blogs, die sich ganz
oder teilweise der Go-Programmierung widmen. Diese Dokumente sind jedoch fast
ausschließlich in englischer Sprache verfasst. Deutschsprachige Informationen über
Go sind dagegen vergleichsweise rar.

Auf diesen Seiten entsteht nach und nach eine deutschsprachige Informationssammlung über
Go mit Anleitungen, Codebeispielen, Programmiertipps und Links auf interessante
Informationquellen. Wenn ihr Vorschläge oder Informationen habt, die hier publiziert werden
sollten, schreibt mir an hweidner (at) gmx (dot) net oder per [Telegram](http://t.me/hweidner).

## News

09.07.2020 - Das Go-Team hat die
[Veröffentlichung von Go 1.14.5 und 1.13.13](https://groups.google.com/forum/#!topic/golang-announce/f2c5bqrGH_g)
am kommenden Dienstag angekündigt. Die Releases sollen mehrere bisher nicht näher genannte
Sicherheitsprobleme beheben.

09.07.2020 - In der aktuellen Ausgabe des [TIOBE-Index](https://tiobe.com/tiobe-index/)
ist Go auf den 12. Platz geklettert. Andere moderne Programmiersprachen in dem 50 Einträge
umfassenden Ranking sind Swift (10), Rust (18), Dart (25), D (26), Kotlin (27) und Julia (36).

05.07.2020 - Die Programmsprachen-Statistikseite
[Languish](https://tjpalmer.github.io/languish/) führt aktuell Go auf Platz vier
bei der Popularität hinter den Platzhirschen Javascript, Python und Java. Andere
moderne Sprachen in den Top-20 sind Swift (14), Dart (16), Rust (17) und
Kotlin (18). Julia folgt erst auf Platz 42. Die Datengrundlage sind Contributions
und andere Aktivitäten auf GitHub.

16.06.2020 - Generics gehören zu den Dingen, die Entwickler an Go am meisten vermissen.
Nach verschiedenen Ansätzen liegt jetzt ein
[neuer, vereinfachter Design Draft](https://blog.golang.org/generics-next-step) vor. Damit
verbunden ist eine [Generics-Version des Go-Playground](https://go2goplay.golang.org/),
wo jeder generischen Code ausprobieren kann. Auch der Quelltext von Go enthält diese
Erweiterung in einem separaten Branch.

16.06.2020 - Das Package-Verzeichnis [pkg.go.dev](https://pkg.go.dev) wurde oft kritisiert, weil
bekannte Packages dort nicht gelistet waren, mutmaßlich wegen fehlerhafter Lizenzerkennung.
Jetzt wurde [die Software als Open Source veröffentlicht](https://blog.golang.org/pkgsite), so dass
jeder die Ursache selber prüfen kann.

[Alle Nachrichten](News)

## Infrastruktur

- [Compiler für Go](Compiler)
- [Laufzeitumgebung](Runtime)
- [Anbindung an Apache Webserver mit FastCGI](Apache)
- [Tipps und Tricks](Tipps)

## Sprache

- [Spracheigenschaften](Eigenschaften)
- [Die Syntax von Go in Beispielen](Syntax)
- [Referenzsemantik](Referenz) - wann wird *call by value*, wann *call by reference* verwendet?
- [Objektorientierung in Go](Objektorientierung)
- [Unicode, UTF-8, Strings und Byte Slices](UTF8)

## Externe Links

- [Deutschsprachige Artikel, Vorträge, Community](LinksDE)
- [Deutschsprachige Bücher und eBooks](Books)

## Internationale Links

- Links in englischer Sprache (wird noch überarbeitet)
- [Go und andere Sprachen (größtenteils englisch)](Other)
