# Die Programmiersprache Go

Go (golang) ist eine relativ junge Programmiersprache, deren Entwicklung
maßgeblich von Google getragen wird.
Seit März 2012 steht Go in Version 1 als freie Software mit einem
[Go 1 Kompatibilitätsversprechen](https://go.dev/doc/go1compat) zur Verfügung.

Go ist eine imperative und modulare Programmiersprache
mit Anleihen aus der Objektorientierung und funktionalen Sprachen.
Ein starker Fokus liegt auf den eingebauten Sprachmitteln für
nebenläufige Programmierung.
In die Entwicklung flossen Erfahrungen mit zahlreichen Sprachen ein,
darunter C, C++, Java, Perl, Python und Algol.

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

12.11.2024 - Für den Betrieb von Anwendungen in Kubernetes oder auf Docker Hosts
wird eine Container Registry benötigt. Zwischen der Minimalimplementierung
[Docker Registry v2](https://hub.docker.com/_/registry) und Feature-Monstern wie
[Harbor](https://goharbor.io/) platziert sich
[Zot Registry](https://zotregistry.dev/) als guter Allrounder.

09.11.2024 - In der November-Ausgabe des [Tiobe-Index](https://www.tiobe.com/tiobe-index/)
erreicht Go mit dem siebten Platz eine neue Bestmarke. Das Editorial stellt fest,
dass Go gekommen sei, um zu bleiben.

07.11.2024 - Auf der [FOSDEM 2025](https://fosdem.org/2025/) wird es wieder einen
Go Developer Room geben. Gestern wurde dazu der
[Call for Papers](https://lists.fosdem.org/pipermail/fosdem/2024q4/003613.html)
veröffentlicht.

05.11.2024 - Der diesjährige
[GitHub Report](https://github.blog/news-insights/octoverse/octoverse-2024/)
listet Go auf Platz 10 der meistgenutzten Programmiersprachen und auf Platz 3
beim Wachstum. Bewertet wird die Anzahl der beitragenden Personen, nicht der
Beiträge selbst. ([Artikel bei Heise](https://heise.de/-10003572))

29.10.2024 - Anfang des Jahres schlug die
[XZ-Utils Backdoor](https://en.wikipedia.org/wiki/XZ_Utils_backdoor)
große Wellen, bei dem ein anonymer Contributor unter dem Pseudonym "Jia Tan"
ausführbaren Binärcode in Testdateien versteckte.
Der Blogbeitrag [Jia Tanning Go Code](https://www.arp242.net/jia-tan-go.html)
beschreibt, wie sich bei Go-Projekten Code in vermeintlichen Unit Test Dateien
verstecken lässt.

20.10.2024 - Multipath TCP ist ein seit 2009 entwickelter Standard für die Nutzung
unabhängiger Pfade zum Failover oder Kanalbündelung bei TCP-Verbindungen.
Seit [Linux 5.6](https://www.mptcp.dev/) kann MPTCP praktisch konfigurationsfrei
genutzt werden, wenn die beteiligten Anwendungen dies unterstützen.
Bei Go ist das seit Go 1.21 mit der Einstellung `GODEBUG=multipathtcp=1` der Fall.
Laut der [vorläufigen Go 1.24 Release Notes](https://tip.golang.org/doc/go1.24)
soll die Nutzung von MPTCP ab Go 1.24 für Serverapplikationen zum Default werden.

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
