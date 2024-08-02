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

02.08.2024 - In einer
[E-Mail an die Liste golang-dev](https://groups.google.com/g/golang-dev/c/0OqBkS2RzWw)
hat Russ Cox nach 12 Jahren seinen Abschied als Leiter des Go-Projektes und des
Go-Teams bei Google bekannt gegeben. Seine Aufgaben übernimmt Austin Clemens,
bisher Leiter des Go Core Teams, in dem die Kernbestandteile Compiler, Runtime,
Toolchain und Standard Library entwickelt werden, für die der sechsmonatige
Releasezyklus gilt. Neuer Leiter des Core Teams wird Cherry Mui.
Russ Cox wird sich vemehrt in das Projekt [Oscar](https://go.dev/s/oscar) einbringen,
ein KI-gestütztes Assistenzsystem für die Open Source Entwicklung.

29.07.2024 - Auf der diesjährigen Open Source Konferenz [FrOSCon](https://froscon.org/),
die am 17./18.8.2024 in St. Augustin bei Bonn stattfindet, gibt es mit
[Hugo](https://programm.froscon.org/2024/events/3108.html),
[Strategies for Efficient Log Management in Large-Scale Kubernetes Clusters](https://programm.froscon.org/2024/events/3069.html),
["Day 2 Ops" Linux for Kubernetes and Container Workloads](https://programm.froscon.org/2024/events/3103.html),
[Erfolgreiche Phishing Awareness Projekte mit Gophish](https://programm.froscon.org/2024/events/3050.html),
[A Comparative Analysis of Embedded Container Runtimes](https://programm.froscon.org/2024/events/3028.html) und
[Flatcar Linux: what's new in this Container OS?](https://programm.froscon.org/2024/events/3038.html)
mehrere Vorträge zu in Go geschriebener Software.

14.07.2024 - [tau](https://github.com/taubyte/tau) ist eine interessantes neues
PaaS System zum Deployment selbst entwickelter Software.

09.07.2024 - In den letzten Jahren gab es mehrere Softwareprojekte, die von einer
Open Source Lizenz auf eine proprietäre "source available" Lizenz geschwenkt sind;
zu den prominentesten Beispielen gehören die [Produkte von Hashicorp](https://heise.de/-9243497).
Anfang Juni ist auch das Microservice-Framework [go-micro](https://github.com/micro/go-micro)
zur Business Source License (BSL)
[gewechselt](https://github.com/micro/go-micro/pull/2712/commits/4342302d1c6a6f37990929239906fb3410749006).
Doch dieser Schritt wurde nach einem Monat
[rückgängig gemacht](https://github.com/micro/go-micro/commit/b56cfaf818e28b634918a37d80f1b3f5c26a3b92),
das Framework steht wieder unter der Apache License 2.0.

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
