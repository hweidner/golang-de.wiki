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

20.10.2020 - [ko](https://github.com/google/ko) ist ein Tool zur nahtlosen Integration
in Go geschriebener Tools in eine Kubernetes-Umgebung. Go-Projekte können direkt über
ihren Import-Path in Kubernetes Deployments eingebunden werden.

19.10.2020 - In der Oktober-Ausgabe des [TIOBE Index](https://tiobe.com/tiobe-index/)
belegt Go den 14. Platz und setzt die steigende Tendenz beim Rating fort. Unter den
modernen Sprachen ist nur noch Swift (Platz 16) in den Top 20 vertreten, weiter hinten
folgen Rust (25), Dart (26), Julia, Kotlin und D (32-34).

18.09.2020 - GitHub hat die Version 1.0 seines in Go geschriebenen
[CLI Tools veröffentlicht](https://github.blog/2020-09-17-github-cli-1-0-is-now-available/).
Damit lassen sich viele Abläufe auf der GitHub Plattform automatisieren.

17.09.2020 - Die Cloud Native Foundation erhebt mit [KubeEdge](https://kubeedge.io/)
ein weiteres in Go geschriebenes Projekt
[in den Inkubator-Status](https://www.cncf.io/blog/2020/09/16/toc-approves-kubeedge-as-incubating-project/).
KubeEdge unterstützt die Orchestrierung von Anwendungen im Edge Computing.

12.09.2020 - Ein [Blogartikel](https://donatstudios.com/Go-v2-Modules) diskutiert die etwas
obskur anmutende Regel der Go-Modulunterstützung für Packages, die die Version 2 oder höher
erreicht haben. Es werden zwei Wege aufgezeigt, mit denen diese Regel erfüllt werden kann.
Der Beitrag schließt mit der Forderung, die Regel entweder optional zu machen oder
alternativ bereits mit den Versionen 0 und 1 zu erzwingen.

10.09.2020 - Gestern wurde Go 1.15.2 und 1.14.9 veröffentlicht. Das Release behebt kleinere
Fehler in allen Subsystemen.

01.09.2020 - Die angekündigten Go Updates 1.15.1 und 1.14.8 wurden heute veröffentlicht.
Die Sicherheitslücke betrifft den gesetzten Content Type bei HTTP-Antworten, wodurch es
zu Cross Site Scripting Angriffen kommen kann.

22.08.2020 - Auch Gauner nutzen Go: Die Malware hinter dem Botnetz "FritzFog"
[wurde in Go geschrieben](https://www.btc-echo.de/neuartiges-botnetzwerk-fritzfrog-befaellt-zahlreiche-server/).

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

- [Artikel, Vorträge, Community](LinksDE)
- [Bücher und eBooks](Books)

## Internationale Links

- Links in englischer Sprache (wird noch überarbeitet)
- [Go und andere Sprachen (größtenteils englisch)](Other)
