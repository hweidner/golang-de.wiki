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

05.06.2025 - Die Fehlerbehandlung in Go gehört zu den am häufigsten kritisierten
Themen. [Das Go-Team diskutiert nun über neue syntaktische
Unterstützung.](https://go.dev/blog/error-syntax)

02.06.2025 - Für kommenden Donnerstag (5.6.25) ist die Veröffentlichung von
Go 1.24.4 und 1.23.10 geplant. Darin werden die Sicherheitsprobleme
[CVE-2025-4673](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2025-4673),
[CVE-2025-0913](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2025-0913) und
[CVE-2025-22874](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2025-22874)
adressiert.

02.06.2025 - Die kryptographischen Funktionen von Go wurden einem Security
Audit unterzogen. Das Go-Blog
[berichtet über die Ergebnisse](https://go.dev/blog/tob-crypto-audit).

28.05.2025 - Letzte Woche war Feature Freeze für Go 1.25. Der erste Release
Candidate soll im Juni, das finale Release im August erscheinen. Die
[vorläufigen Release Notes](https://tip.golang.org/doc/go1.25) geben einen
ersten Überblick über die Änderungen.

22.05.2025 - Ian Lance Tailor
[verlässt Google](https://www.airs.com/blog/archives/670)
und nimmt eine Auszeit vom Go-Projekt.
Der Entwickler, der bereits seit den 90er Jahren für
[Taylor UUCP](https://github.com/quinot/taylor-uucp) bekannt ist,
war kurz nach der Veröffentlichung der ersten Go-Version dem Projekt beigetreten
und verantwortete das Go-Frontend für GCC.
Zudem war er maßgeblich am Design der Generics in Go 1.18 beteiligt.

22.05.2025 - Wieder wurde Go für Malware missbraucht:
[Ein Trojaner](https://www.golem.de/news/fuer-kryptomining-neuer-zombie-trojaner-beisst-sich-durch-docker-container-2505-196424.html)
schürft auf fremde Stromkosten eine Kryptowährung und verbreitet sich über
ungeschützte Docker API Zugänge.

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
