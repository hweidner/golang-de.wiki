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

17.10.2024 - [Portmaster](https://github.com/safing/portmaster) ist ein freier
(GPLv3) in Go geschriebener Privatsphären-Proxy, der auf verschiedenen
Netzwerk-Layern arbeitet.

06.10.2024 - Google hat die Verfügbarkeit einer Alpha-Version von [Firebase Genkit für Go
angekündigt](https://developers.googleblog.com/en/introducing-genkit-for-go-build-scalable-ai-powered-apps-in-go/).
Damit lassen sich KI-Funktionen in Go-Code nutzen.
([Artikel bei Heise](https://heise.de/-9962288))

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
