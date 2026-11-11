# Compiler für Go

## Gc

[Gc](http://golang.org/cmd/gc/) ist der offizielle Compiler des Go-Projektes.
Ein neues Go-Release beinhaltet immer den Gc.
Gc war bis Version 1.4 in C geschrieben.
Derzeit werden eine Reihe von Betriebssystemen und Prozessorarchitekturen
unterstützt, darunter Linux, Windows und MacOS auf amd64, i386, ARM, MIPS und
s390x.

Die jeweils aktuelle Version des Compiler kann
[hier](http://code.google.com/p/go/downloads/list) herunter geladen
werden. Für Debian ab wheezy ist er als Paket
[golang](http://packages.debian.org/stable/golang) verfügbar.

Ein Go-Programm kann mit Gc direkt ausgeführt oder compiliert werden.
Bei der direkten Ausführung wird es zunächst unterhalb von /tmp
compiliert und dann ausgeführt.

    $ go run hello.go

    $ go build hello.go
    $ ./hello

Seit Go 1.5 ist der Compiler vollständig in Go (und kleinen Teilen in Assembler)
geschrieben. Im Compiler und der Runtime gibt es keinen C-Code mehr. Ein C-Compiler
wird nur noch benötigt, wenn man Software compilieren möchte, die
[CGO](https://golang.org/cmd/cgo/) verwendet.

Bei einem Build mit dem offiziellen Compiler und der dazugehörigen Toolchain
wird normalerweise ein statisch gelinktes Binary erzeugt. Nur wenn CGO verwendet
wird, ist das Binary dynamisch gelinkt. CGO wird allerdings auch von den weit
verbreiteten Bibliotheken [net](https://pkg.go.dev/net) und
[os/user](https://pkg.go.dev/os/user) verwendet, um bei der Namensauflösung
von Hostnamen und Benutzern auf die
[NSS-Mechanismen](https://de.wikipedia.org/wiki/Name_Service_Switch)
zurückgreifen zu können. Der Artikel
[Statically compiling Go programs](https://www.arp242.net/static-go.html)
bechreibt, wie der Compiler hier genau vorgeht und wie man das Verhalten
beeinflussen kann.

## GccGo

[GccGo](http://golang.org/doc/install/gccgo) ist ein Compiler auf Basis
der GNU Compiler Collection. Das dazugehörige Debian-Paket ist
[gccgo](http://packages.debian.org/stable/gccgo). Es werden alle
offiziellen Architekturen in Debian Wheezy unterstützt.

    $ gccgo -Wall -O2 -s -o hello hello.go
    $ ./hello

GccGo erzeugt dynamisch gelinkte Binaries. Sie sind üblicherweise gegen
die folgenden Bibliotheken gelinkt:

    $ ldd hello
        linux-vdso.so.1 =>  (0x00007fffb31ff000)
        libgo.so.0 => /usr/lib/x86_64-linux-gnu/libgo.so.0 (0x00007fa704c26000)
        libm.so.6 => /lib/x86_64-linux-gnu/libm.so.6 (0x00007fa7049a4000)
        libgcc_s.so.1 => /lib/x86_64-linux-gnu/libgcc_s.so.1 (0x00007fa70478d000)
        libc.so.6 => /lib/x86_64-linux-gnu/libc.so.6 (0x00007fa704403000)
        /lib64/ld-linux-x86-64.so.2 (0x00007fa707938000)
        libpthread.so.0 => /lib/x86_64-linux-gnu/libpthread.so.0 (0x00007fa7041e7000)

## Weitere Compiler

Neben den beiden oben genannten Compilern gibt es weitere
Implementierungen von Go.

- [LLGo](https://github.com/go-llvm/llgo) ist ein Compiler Go, der auf
  der LLVM (Low Level Virtual Machine) Infrastruktur basiert. Es gibt
  [Überlegungen](http://www.golem.de/news/llgo-go-compiler-auf-basis-von-llvm-1411-110789.html),
  ihn in den Standard-Lieferumfang von LLVM zu integrieren.
- [gollvm](https://go.googlesource.com/gollvm/) ist ein weiterer Go Compiler auf Basis
  von LLVM. Das Projekt ist relativ jung und wird von Google vorangetrieben.
- [Mugo](https://github.com/benhoyt/mugo) ist ein experimenteller Compiler für einen
  Subset von Go. Er erzeugt ausschließlich X86-64 Assembler für Linux und unterstützt
  einen gerade so großen Anteil von Go, dass er sich selber übersetzen kann
  ([Artikel dazu](https://benhoyt.com/writings/mugo/)).

## Interpreter

- Der [SSA
  Interpreter](https://godoc.org/golang.org/x/tools/go/ssa/interp)
  ist ein Interpreter, der Go Quelltext parst und direkt ausführt.
- [gomacro](https://github.com/cosmos72/gomacro) ist ein interaktiver Go
  Interpreter und Debugger.
- [Yaegi](https://github.com/traefik/yaegi), ein anderer Go-Interpreter.
- [LGo](https://github.com/yunabe/lgo) und
  [GoNB](https://github.com/janpfeifer/gonb) sind Go-Kernel für Jupyter Notebook
- [Gore](https://github.com/motemen/gore), ein REPL (read-eval-print-loop)
  zum interaktiven Testen von Go-Code
- [MVM](https://github.com/mvm-sh/mvm) ist ein weiterer Go-Interpreter vom
  selben Autor wie Yaegi

## Transpiler

- [GopherJS](https://github.com/gopherjs/gopherjs) übersetzt Go-Quelltext
  nach Javascript, das im Browser ausgeführt werden kann. Damit lassen
  sich moderne Web-Anwendungen vollständig in Go implementieren.
- [Joy](https://mat.tm/joy/) ist ein anderer Go-to-Javascript Compiler.
  Die Entwicklung ist noch nicht so weit wie bei GopherJS, dafür soll der
  erzeugte Javascript-Code schneller, schlanker und besser lesbar sein.
- [Gomoku](https://github.com/lpereira/gomoku) übersetzt Go-Programme nach
  C oder C++.
- [Dingo](https://github.com/MadAppGang/dingo) ist ein Transpiler, der Go um
  weitere Features ergänzt und nach Go übersetzt. Zu den Features gehören
  Sum Types, vereinfachte Fehlerbehandlung und Konstrukte der Funktionalen
  Programmierung.
- [Go++](https://github.com/telgatech/gpp) erweitert Go um Features aus anderen
  Sprachen wie Vererbung, Funktionsüberladung oder Exceptions und ist ein
  Transpiler nach Go.

## Preprocessors

* [Gown](https://github.com/glycerine/gown) (Go+Own) ist ein Präprozessor, der
  Compile-Time Ownership-Modell bietet, vergleichbar mit dem Borrow-Checker
  von Rust/Pony.

## Embedded Systems

- [EmGo](https://github.com/ziutek/emgo) ist ein (Cross-)Compiler für
  Embedded Systems auf Basis von ARM Cotrex-M Prozessoren.
- [TinyGo](https://github.com/aykevl/tinygo) ist ein Go-Compiler für
  Embedded Systems auf Basis von LLVM. Derzeit werden ARM und
  AVR-Plattformen sowie WebAssembly unterstützt.
- [TamaGo](https://github.com/f-secure-foundry/tamago) - Go auf Bare Metal
  ARM Systemen

## Andere Sprachen

- [XGo](https://github.com/goplus/xgo) ist eine Erweiterung von Go, die viele
  syntaktische Vereinfachungen anbietet und das einfache Mischen von Code
  in Go, C/C++, Python und Javascript ermöglicht. XGo ist der Nachfolger
  der Sprache Go+, die Go für Schüler, Studenten, wissenschaftliche Anwendungen
  und Skripting attraktiver machen sollte.
- [Borgo](https://github.com/borgo-lang/borgo) ist ein Compiler für eine
  Programmiersprache, die die Einfachheit von Go mit der Ausdrucksstärke von
  Rust kombinieren soll. Der Compiler ist ein Transpiler nach Go.
- [GoAWK](https://benhoyt.com/writings/goawk/) ist ein POSIX-kompatibler
  AWK-Interpreter, geschrieben in Go.
- [cxgo](https://github.com/gotranspile/cxgo) ist ein Transpiler von C nach Go.
- [GoJa](https://github.com/dop251/goja) ist eine Javascript Runtime in Go.
- [Elvish](https://elv.sh/) ist eine in Go geschriebene Shell.
- [Goro](https://github.com/MagicalTux/goro) ist ein PHP-Interpreter in Go.
- [FrankenPHP](https://frankenphp.dev/) ist ein PHP Application Server als
  Plugin des Webservers [Caddy](https://caddyserver.com/).
- [Go-Starlark](https://github.com/google/starlark-go) ist ein Interpreter
  für Starlark, ein Derivat von Python ohne Klassen und Exceptions.

