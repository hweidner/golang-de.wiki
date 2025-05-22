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

22.05.2025 - Ian Lance Tailor
[verlässt Google](https://www.airs.com/blog/archives/670)
und nimmt eine Auszeit vom Go-Projekt.
Der Entwickler, der bereits seit den 80er Jahren für
[Taylor UUCP](https://github.com/quinot/taylor-uucp) bekannt ist,
war kurz nach der Veröffentlichung der ersten Go-Version dem Projekt beigetreten
und verantwortete das Go-Frontend für GCC.
Zudem war er maßgeblich am Design der Generics in Go 1.18 beteiligt.

22.05.2025 - Wieder wurde Go für Malware mißbraucht:
[Ein Trojaner](https://www.golem.de/news/fuer-kryptomining-neuer-zombie-trojaner-beisst-sich-durch-docker-container-2505-196424.html)
schürft auf fremde Stromkosten eine Kryptowährung und verbreitet sich über
ungeschützte Docker API Zugänge.

01.05.2025 - Für nächsten Dienstag (6.5.) ist die Veröffentlichung von
Go 1.24.3 and Go 1.23.9 angekündigt. Darin wird das Sicherheitsproblem
[CVE-2025-22873](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2025-22873)
behoben.

30.04.2025 - Zwei in Go geschriebene Tools beherrschen die Schlagzeilen rund
um die Cloud Native Computing Foundation.
Während [OpenTofu](https://opentofu.org/) zum
[Sandbox-Projekt](https://heise.de/-10367600) ernannt wurde, verlässt
[NATS](https://nats.io/) wohl die CNCF, um einen
[Lizenzwechsel vorzubereiten](https://heise.de/-10366601).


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
