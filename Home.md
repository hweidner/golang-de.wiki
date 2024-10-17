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

17.10.2024 - [Portmaster](https://github.com/safing/portmaster) ist ein freier
(GPLv3) in Go geschriebener Privatsphären-Proxy, der auf verschiedenen
Netzwerk-Layern arbeitet.

06.10.2024 - Google hat die Verfügbarkeit einer Alpha-Version von [Firebase Genkit für Go
angekündigt](https://developers.googleblog.com/en/introducing-genkit-for-go-build-scalable-ai-powered-apps-in-go/).
Damit lassen sich KI-Funktionen in Go-Code nutzen.
([Artikel bei Heise](https://heise.de/-9962288))

19.09.2024 - Ein neues Feature der nächsten Version Go 1.24, die im Februar 2025
erscheinen soll, werden Typ-Aliase für parametrisierten (generischen) Typen sein.
In einem [Artikel im Go-Blog](https://go.dev/blog/alias-names) beschreibt Robert
Griesemer, worum es genau geht, warum das Feature benötigt wird und wie man es
heute schon testen kann.

17.09.2024 - Der Markt an Linux-Distributionen und dazugehöriger Paketmanager ist
unübersichtlich. Hinzu kommen distributionsübergreifende Lösungen wie Appimage.
[App](https://github.com/hkdb/app) ist ein in Go geschriebenes Tool, das die
Funktionen zahlreicher Paketmanager unter einem einzigen CLI Tool vereint.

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
