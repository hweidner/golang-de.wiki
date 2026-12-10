# Go und andere Sprachen

Artikel über Vergleiche zwischen Go und anderen Sprachen,
Interoperabilität mit anderen Sprachen und Migration (größtenteils
englisch).

## Allgemeines

- [From X to Go](https://github.com/golang/go/wiki/FromXToGo) aus dem
  offiziellen Go Wiki enthält Erfahrungsberichte bei der Migration von
  anderen Programmiersprachen nach Go.
- Russ Cox vom Go Projekt beschreibt in [Profiling Go
  Programs](http://blog.golang.org/profiling-go-programs), wie man das
  Programm mittels des Profiles aus der Go Toolchain analysiert,
  optimiert und dadurch nahezu die Performance des C++
  Gegenstücks erreicht.
- [Dockerizing Java, Ruby, Go, Elixir, and Crystal: A Comparative
  Exercise](https://medium.com/@alistairisrael/dockerizing-java-ruby-go-elixir-and-crystal-a-comparative-exercise-part-1-4a077ba71e99)
  vergleicht Go, Java, Ruby, Elixir und Crystal bei der Dockerisierung einfacher Anwendungen.

## Programmiersprachen-Index

* [Redmonk Index](https://redmonk.com/sogrady/category/programming-languages/)
  basierend auf Rankings aus GitHub (Code) und StackOverflow (Diskussionen)
* [Tiobe Index](https://www.tiobe.com/tiobe-index/) - Auswertung von Suchtreffern
  in verschiedenen Suchmaschinen
* [PyPl Index](https://pypl.github.io/PYPL.html) - Auswertung von Suchanfragen bei
  Google
* [StackOverflow Survey](https://survey.stackoverflow.co/2025/technology), jährliche
  Entwicklerbefragung zu verschiedenen Themen
* [IEEE Ranking](https://spectrum.ieee.org/top-programming-languages-2025),
  jährliche Analyse verschiedener Faktoren wie Web-Suchanfragen und Stellenangeboten
* [Top 14 programming languages for 2025](https://www.itransition.com/developers/in-demand-programming-languages)

## Performance (Vergleich mehrerer Sprachen)

- [Benchmark Game](https://benchmarksgame-team.pages.debian.net/benchmarksgame/)
  vergleicht Codegröße, Speicherverbrauch und Geschwindigkeit diverser
  Programmiersprachen anhand einem Dutzend ausgewählter Benchmarks.
- [Programming Language Benchmarks](https://programming-language-benchmarks.vercel.app/go)
  ist vom Benchmark Game abgeleitet, hat aber mehr verschiedene Benchmarks und
  andere Regeln bzgl. akzeptierter Implementierungen.
- [Loop Recognition in
  C++/Java/Go/Scala](https://days2011.scala-lang.org/sites/days2011/files/ws3-1-Hundt.pdf),
  ein Benchmark eines Graphen-Algorithmus mit C, Java, Scala und Go
  ([Sourcecode](https://github.com/hundt98847/multi-language-bench)).
- [Comparing compilation time of random code in C++, D, Go, Pascal and Rust](http://imgur.com/a/jQUav)
  vergleicht die Compilierzeiten synthetisch generierter Funktionen von Visual C++, Rust, D, GNU Pascal
  und Go unter Windows.
- [Server-side I/O Performance: Node vs. PHP vs. Java vs.
  Go](https://www.toptal.com/back-end/server-side-io-performance-node-php-java-go)
- [A comparison of three programming languages for a full-fledged next-generation sequencing
  tool](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/s12859-019-2903-5)
  vergleicht Laufzeitverhalten und Speicherverbrauch einer Bio-Informatik-Anwendung zwischen
  C++17, Java und Go.
- [Performance comparison: counting words in Python, Go, C++, C, AWK, Forth, and Rust](https://benhoyt.com/writings/count-words/)
- [Web Framework Benchmarks](https://www.techempower.com/benchmarks/) vergleicht Web Frameworks
  in verschiedenen Programmiersprachen miteinander.
- [Battle of the Serverless — Part 1: Rust vs Go vs Kotlin vs F# vs
  C#](https://shouldroforion.medium.com/battle-of-the-serverless-part-1-rust-vs-go-vs-kotlin-vs-f-vs-c-32a66613f919)
  vergleicht die Antwortzeiten der genannten Sprachen in AWS Lambda.
- [Battle of the Serverless — Part 1.5: Rust vs Go vs Kotlin vs F# vs C# vs Python vs
  TypeScript/Node.js](https://shouldroforion.medium.com/battle-of-the-serverless-part-1-5-608a73c5f9fa)
  erweitert den o.g. Vergleich um die Skriptsprachen Python und Typescript.
- [Benchmarking CSV File Processing: Golang vs NestJS vs PHP vs
  Python](https://dev.to/rocklinda/benchmarking-csv-file-processing-golang-vs-nestjs-vs-php-vs-python-332e)
- [Cutting 70% of Infra Costs with Go: A benchmark between Go, NextJS, Java and GraalVM](https://medium.com/@lucas01/insights-and-optimizations-from-benchmarking-frameworks-a089bf44320)
  vergleicht Web-Frameworks in Javascript, Java und Go bzgl. CPU-Last,
  Speicherverbrauch und Antwortzeiten.
  (Der Benchmark hat allerdings einige Mängel, wie in den Kommentaren sichtbar wird.)


## Algol

- [On Go](http://cowlark.com/2009-11-15-go/) beschreibt Go in Form
  eines Vergleichs mit einer Sprache names “Brand X”; gemeint ist
  ALGOL-68.

## Assembler

- [A Quick Guide to Go’s Assembler](http://tip.golang.org/doc/asm)
  behandelt die Einbindung von Assemblercode in Go.
- [A Foray Into Go Assembly Programming](https://blog.sgmansfield.com/2017/04/a-foray-into-go-assembly-programming/)
  über Assembler in Go-Programmen

## AWK

- [GoAWK](https://github.com/benhoyt/goawk) ist ein in Go geschriebener
  AWK Interpreter

## C

- [How to include C code in your Go
  package](http://dave.cheney.net/2013/09/07/how-to-include-c-code-in-your-go-package)
- [Cross compiling Go and hidden uses of
  CGO](http://dominik.honnef.co/posts/2013/12/cross_compiling_go_and_hidden_uses_of_cgo/)
- [Go vs. C: A Language Comparison of Concurrent Programming
  Features](http://dead10ck.github.io/2014/12/15/go-vs-c.html)
- [C, Go - a side by side reference sheet](http://hyperpolyglot.org/c) stellt die Syntax von
  C und Go tabellarisch nebeneinander dar.

## C++

- [Rewriting a Large Production System in
  Go](http://matt-welsh.blogspot.de/2013/08/rewriting-large-production-system-in-go.html)
  über die Neuimplementierung einer großen, in C++ geschriebenen
  produktiven Anwendung bei Google.
- Vortrag: [dl.google.com: Powered by
  Go](http://talks.golang.org/2013/oscon-dl.slide#1) über die
  Migration von Googles Download-Site von C++ nach Go.
- [Less is exponentially
  more](http://commandcenter.blogspot.de/2012/06/less-is-exponentially-more.html?m=1) -
  Manuskript zu einem Vortrag über die Motivation, von C++ zu Go
  zu wechseln.
- [C++ and Go](http://ttmmhe.blogspot.co.uk/2014/02/c-and-go.html)
  über die Einbindung von C++ Funktionen in Go Programme mit Swig.
- [Go language from Google, a Ford T with a Ferrari
  engine](http://www.scriptol.com/programming/go.php) vergleicht die
  Syntax und die Möglichkeiten von Go mit C++ und anderen Sprachen.
- [Fulfilling a Pikedream: the ups of downs of porting 50k lines of
  C++ to
  Go](https://togototo.wordpress.com/2015/03/07/fulfilling-a-pikedream-the-ups-of-downs-of-porting-50k-lines-of-c-to-go/).
- [A C++ developer looks at
  Go](https://www.murrayc.com/permalink/2017/06/26/a-c-developer-looks-at-go-the-programming-language-part-1-simple-features/)
  (dreiteilige Artikelserie).
- [Migrating Passenger from C++ to Go?](https://blog.phusion.nl/2018/09/18/migrating-passenger-from-cxx-to-go/)
  über die potenzielle Migration des bekannten Ruby Application Servers.

## C#

- [Go vs. C#](https://medium.com/@alexyakunin/go-vs-c-part-1-goroutines-vs-async-await-ac909c651c11)
  ist eine mehrteilige Artikelserie. In Teil 1 geht um Nebenläufigkeit, in
  Teil 2 um Garbage Collection.
- [Lessons Learned after 1 year of programming in Go as a C#
  developer](https://pajak.home.blog/2020/02/28/lessons-learned-after-1-year-of-programming-in-go-as-a-c-developer/)

## Clojure

- [Processing data with Clojure and Go](https://cjohansen.no/processing-data-with-clojure-and-golang/)
- [Rewriting an API Gateway Service from Clojure to Golang: AppsFlyer Experience
  Report](https://www.infoq.com/articles/api-gateway-clojure-golang)

## eBPF

- [An Applied Introduction to eBPF with Go](https://edgedelta.com/company/blog/applied-introduction-ebpf-go)

## Elixir

-  [Comparing Elixir and Go](https://blog.codeship.com/comparing-elixir-go/)

## Java

- [Go vs Java: Decoding Billions of Integers Per Second](http://zhen.org/blog/go-vs-java-decoding-billions-of-integers-per-second/)
  ist ein älterer Artikel aus der Zeit von Go 1.1. Die Zahlen sind nicht mehr gültig, die Methoden der Optimierung aber schon.
- [Comparing early days of Go and Java](https://medium.freecodecamp.com/comparing-early-days-of-go-and-java-db8163bc6798)
- [GoJava - Java bindings for Go packages](https://github.com/sridharv/gojava)
- [Go für Java-Entwickler](https://jaxenter.de/google-go-golang-java-55356)
  erklärt die Gemeinsamkeiten und Unterschiede.
- [Quarkus Vs Golang APIs in AWS Lambda — A Comparative Study](https://blog.devgenius.io/quarkus-vs-golang-apis-in-aws-lambda-a-comparative-study-f8628503a14d) -
  Quarkus ist ein Web Application Framework für Java, das mit hoher Geschwindigkeit und geringen
  Antworzeiten wirbt.
- [Why You Should Forget About Java and Python and All in
  Go](https://medium.com/@lordmoma/why-you-should-forget-about-java-and-python-and-all-in-go-b2b82d037763)

## Javascript / Node

- [From Node.js To Go, Why One Startup Made The
  Switch](http://thenewstack.io/from-node-js-to-go-why-one-startup-made-the-switch/)
  über einen Wechsel von Javascript zu Go, hauptsächlich wegen
  Problemen bei der Skalierbarkeit, hohen Latenzen und
  mühsamer Administration.
- [Farewell
  Node.js](https://medium.com/code-adventures/farewell-node-js-4ba9e7f3e52b)
  und Follow-Up [The March Towards
  Go](http://zef.me/6191/the-march-towards-go).
- [GopherJS lets you run your Go code in the
  browser](http://thechangelog.com/gopherjs-lets-run-go-code-browser/)
  über [GopherJS](https://github.com/gopherjs/gopherjs),
  einem Go-nach-Javascript-Compiler.
- [Two Go Developers Who Switched from JavaScript and
  Ruby](http://thenewstack.io/two-go-developers-switched-javascript-ruby/).
- [How We Built Uber Engineering’s Highest Query per Second Service Using Go](https://eng.uber.com/go-geofence/)
  über den Einsatz von Go in einem Geo-Informationssystem, das bisher node.js-zentriert war.
- [Making the Switch from Node.js to Golang](https://medium.com/@theflapjack103/the-way-of-the-gopher-6693db15ae1f)
- [Switching from JavaScript to Golang](https://dev.to/bjhaid_93/switching-from-javascript-to-golang-15km)
- From Javascript to Go [Part 1](https://dev.to/kaleman15/from-javascript-to-go-50ef),
  [Part 2](https://dev.to/kaleman15/from-javascript-to-go-ii-4cmo)
- [Moving From NodeJs To Go – Doing More, Faster For
  Less](https://similarweb.engineering/moving-from-nodejs-to-go-doing-more-faster-for-less/)
- [We Replaced Our React Frontend with Go and WebAssembly](https://dagger.io/blog/replaced-react-with-go)
- Artikel [TypeScript zehnmal schneller: Microsofts Pläne für die Programmiersprache](https://heise.de/-10312947)
  und Kommentar
  [Microsoft beerdigt TypeScript – und erfindet es in Go neu: Warum?](https://heise.de/-10317343) zu den
  Plänen von Microsoft, den Typescipt-Compiler und Language Server von bisher Javacript nach Go
  zu portieren und ihn dadurch um Faktor 10 zu beschleunigen.

## Kotlin

- [Programmiersprachen für Cloud-native Anwendungen:
  Golang und Kotlin im Vergleich](https://www.dev-insider.de/golang-und-kotlin-im-vergleich-a-929695/)
  (anderer Link mit selbem Text:
  [Golang und Kotlin im Vergleich](https://www.embedded-software-engineering.de/golang-und-kotlin-im-vergleich-a-934642/))

## Lisp

- [A LISP Toolkit for Go applications](https://github.com/spy16/slurp)

## Lua

- [Implementing Lua Coroutines in
  Go](http://0value.com/implementing-lua-coroutines-in-Go)
- [go-lua](https://github.com/Shopify/go-lua) ist ein LUA Interpreter in Go.
- [golua](https://github.com/arnodel/golua) ist ein Compiler und eine Runtime
  für Lua.
- [modernc.org/lua](https://pkg.go.dev/modernc.org/lua) ist ein Embedded
  LUA Interpreter in Go, der durch automatische Übersetzung der Original
  LUA Implementierung von C nach Go entstanden ist.

## Perl

- [DNS Servers in
  Go](http://news.ntppool.org/2012/10/new-dns-server.html) über die
  Reimplementierung der in Perl geschriebenen DNS Server aus dem
  NTP Pool Projekt in Go.
- Blog [High Order Go](http://higherordergo.blogspot.de/) über die
  Implementierung von Methoden zur funktionalen Programmierung aus dem
  Buch [High Order Perl](http://hop.perl.plover.com/) in Go
- [Calling Go Code from Perl](http://perladvent.org/2019/2019-12-04.html)
  aus dem Perl-Adventskalender 2019.

## PHP

- [Moving from PHP to Go](https://dannyvankooten.com/laravel-to-golang/)
- [PHP-devs anonymous](https://eliasvo.wordpress.com/2017/11/27/php-devs-anonymous/)
  über den Wechsel von PHP zu Go.
- [Goro](https://github.com/MagicalTux/goro), ein PHP-Interpreter in Go.
- [FrankenPHP](https://frankenphp.dev/) ist ein in Go geschriebener Application
  Server für PHP, basierend auf [Caddy](https://caddyserver.com/).
  ([Artikel auf Heise](https://heise.de/-9570404))
- [FrankenPHP vs PHP-FPM: Benchmarks, Surprises, and One Clear
  Winner](https://vulke.medium.com/frankenphp-vs-php-fpm-benchmarks-surprises-and-one-clear-winner-173231cb1ad5)
  ist der erste Teil einer (bisher) dreiteiligen Artikelserie über Benchmarks
  des in Go geschriebenen PHP Application Servers [FrankenPHP](https://frankenphp.dev/)
  im Vergleich zu PHP-PFM.

## Prolog

- Paket [golog](https://github.com/mndrix/golog), eine Prolog
  Engine in Go
- Paket [ut](https://github.com/kuba--/ut) - ein Unifikationsalgorithmus,
  wie er in der logischen Programmierung verwendet wird, in Go.

## Python

- [From Python to Go: migrating our entire API](https://www.repustate.com/blog/migrating-entire-api-go-python/)
  beschreibt die Motivation und Erfahrungen aus einer Migration einer
  in Python geschriebenen Anwendung der Computerlinguistik nach Go.
- Vortrag: [Go for
  Pythonistas](http://talks.golang.org/2013/go4python.slide#1) über
  den Umstieg von Python zu Go.
- [Rewriting a Blog in Go](http://de.slideshare.net/hermanschaaf/i-rewrote-my-blog-in-go-25274956)
  über die Portierung einer selbst geschriebenen Blog-Software von
  Python+Django nach Go+Revel.
- [Moving to Go - A Pragmatic Guide](http://blog.gopheracademy.com/moving-to-go)
  (von Python+Django).
- [It’s still about realtime, but Go demolished
  Python](http://highscalability.com/blog/2014/5/7/update-on-disqus-its-still-about-realtime-but-go-demolishes.html)
  über den Wechsel von Python zu Go beim Kommentar-Dienst Disqus.
- [PythonJS](http://pythonjs.blogspot.com.es/2014/09/python-to-go.html)
  ist ein Python-to-Go Übersetzer.
- [Why I started to use Golang more than Python or Ruby? ](https://www.whitesmith.co/blog/why-i-started-to-use-golang-more-than-python-or-ruby/)
- [Grumpy](https://github.com/google/grumpy) ist ein Python-2.7-to-Go Übersetzer, der von Google für
  interne Optimierungen an Youtube entwickelt wurde. Der Fokus liegt auf Nebenläufigkeit und Skalierbarkeit.
  Die Hintergründe erläutert der Blogartikel
  [Go running Python](https://opensource.googleblog.com/2017/01/grumpy-go-running-python.html).
- [See Python, See Python Go, Go Python Go](https://blog.heroku.com/see_python_see_python_go_go_python_go)
  über die Kombination von Python und Go am Beispiel eines Webservers.
- [Latency matters](https://blog.bethselamin.de/posts/latency-matters.html) -
  Python vs. Go beim Rendern eines Shellprompts
- [Cgo and Python](https://www.datadoghq.com/blog/engineering/cgo-and-python/)
  beschreibt, wie man (C-)Python in Go-Programme einbindet..
- [Golang vs Python: Which One To Choose?](https://www.edureka.co/blog/golang-vs-python/)
  vergleicht die Sprachen und liefert einfache Performancemessungen.
- [Starlight](https://github.com/starlight-go/starlight) ist ein
  Interpreter für eingebetteten Python-Code in Go-Programmen.
- [Einstein Analytics and Go](https://stackoverflow.blog/2019/10/07/how-salesforce-converted-einstein-analytics-to-go/)
  über die Migration einer Business Intelligence Software von Python nach
  Go bei Salesforce.
- [Go + Services = One Goliath Project](https://engineering.khanacademy.org/posts/goliath.htm)
  über die Umstellung innerhalb der Khan Academy von einem Monolithen zu
  Microservices und von Python 2 zu Go.
- [Why is Golang better than Python for Web Development?](https://www.brsoftech.com/blog/golang-better-than-python-for-web-development/)
- [Why we’re writing machine learning infrastructure in Go, not
  Python](https://towardsdatascience.com/why-were-writing-machine-learning-infrastructure-in-go-not-python-38d6a37e2d76)
- [Notes on the Go translation of Reposurgeon](https://gitlab.com/esr/reposurgeon/blob/master/GoNotes.adoc)
  über die Reimplementierung eines Versionsverwaltungs-Tools von Python nach Go.
- [Nine reasons to switch from Python to Go](https://medium.com/datadriveninvestor/nine-reasons-to-switch-from-python-to-go-f1b0cd746974)
- [One in two Pythonistas should learn Golang now](https://towardsdatascience.com/one-in-two-pythonistas-should-learn-golang-now-ba8dacaf06e8)
- Python and Go:
  [Part I: gRPC](https://www.ardanlabs.com/blog/2020/06/python-go-grpc.html),
  [Part II: Extending Python With Go](https://www.ardanlabs.com/blog/2020/07/extending-python-with-go.html)
- [Go vs Python](https://bitfieldconsulting.com/golang/go-vs-python)
- [Golang vs Python: Complete Comparison with their Top Frameworks](https://www.brsoftech.com/blog/golang-vs-python-with-frameworks/)
- [Faster Python with Go shared objects (the easy way)](https://blog.kchung.co/faster-python-with-go-shared-objects/)
- [Writing a Simple CLI Program: Python vs Go](https://dev.to/jidicula/writing-a-simple-cli-program-python-vs-go-59kf)
- Video: [Why I Switched from Python to Go Lang for AI Deployment](https://www.youtube.com/watch?v=WEVO_KJtZys)
- [Go vs. Python: Web Service Performance](https://medium.com/@dmytro.misik/go-vs-python-web-service-performance-1e5c16dbde76)
  vergleicht die Performance einer Web API, die mit einer selbst geschriebenen iterativen Quicksort
  Implementierung Arrays sortiert.
  Als Web Frameworks werden [FastAPI](https://fastapi.tiangolo.com/) und [GoFiber](https://gofiber.io/) verwendet,
  getestet wird mit dem [K6 Test Framework](https://k6.io/) der Grafana Labs.

## Ruby

- [How we went from 30 servers to
  2](http://blog.iron.io/2013/03/how-we-went-from-30-servers-to-2-go.html)
  beim Wechsel von Ruby zu Go, Folgeartikel: [Go after 2 years in
  production](http://blog.iron.io/2013/08/go-after-2-years-in-production.html)
- [Why Timehop Chose Go to Replace Our Rails
  App](https://medium.com/building-timehop/why-timehop-chose-go-to-replace-our-rails-app-2855ea1912d)
- [From Ruby to Go: a rewrite for the future](https://scoutapm.com/blog/from-ruby-to-go-a-rewrite-for-the-future)
- [Learn a New Language: Ruby or Go? ](https://dev.to/m_nevin/learn-a-new-language-ruby-or-go-3ifh)
- Video: [Why GitHub's CLI team switched from Ruby to Go](https://www.youtube.com/watch?v=fuYwyQllMpE) -
  `hub` ist das GitHub CLI Tool.
- [Thruster](https://discuss.rubyonrails.org/t/explaining-thruster-a-new-37signals-gem-that-speeds-up-your-app/85567)
  ist ein in Go geschriebener Application Server für Ruby on Rails Anwendungen.

## Rust

- [Go and Rust - objects without class](https://lwn.net/Articles/548560/).
- [Evaluation of performance and productivity metrics of potential
  programming languages in the HPC
  environment](http://octarineparrot.com/assets/mrfloya-thesis-ba.pdf) (PDF)
  ist eine Bachelorarbeit an der Uni Hamburg. Sie vergleicht C, Rust
  und Go in Bezug auf Performance und Softwarequalität beim Einsatz im
  High Performance Computing.
- [Rust vs. Go](https://blog.ntpsec.org/2017/01/18/rust-vs-go.html) über die
  Eignung der Sprachen zur (Re-)Implementierung des sicheren NTP-Servers
  [NTPsec](https://www.ntpsec.org/).
- [From Golang to Rust](http://technosophos.com/2018/05/27/the-go-developers-quickstart-guide-to-rust.html)
  ist eine Artikelserie aus derzeit fünf Artikeln, hier exemplarisch der erste.
- [The developer’s dilemma: Choosing between Go and Rust](https://sdtimes.com/softwaredev/the-developers-dilemma-choosing-between-go-and-rust/)
- [Go vs Rust? Choose Go](https://endler.dev/2017/go-vs-rust/)
- [Should I Rust, or Should I Go](https://codeburst.io/should-i-rust-or-should-i-go-59a298e00ea9)
- [Rust Versus Go? Why Not Both!](https://thenewstack.io/this-week-in-programming-rust-versus-go-why-not-both/)
- [Pros and Cons of Rust and Go](https://dmv.myhatchpad.com/insight/choosing-between-rust-or-go/)
- [Is Golang Better than Rust? Performance Guideline 2020](https://www.bacancytechnology.com/blog/golang-vs-rust)
- [Which Programming Language to Choose Between Go & Rust](https://morioh.com/p/2bf15115d666)
- [Go vs Rust Web Development : Which One to Choose?](https://codism.io/go-vs-rust-web-development-which-one-to-choose)
- [Rust vs. Go: Why They’re Better Together](https://thenewstack.io/rust-vs-go-why-theyre-better-together/)
- [Why Go and not Rust?](https://medium.com/khanakia/why-go-and-not-rust-a8baeb3c55b)
- [Go vs. Rust - Different horses for different courses](https://blog.digitalnephology.com/2021/11/22/go-vs-rust-different-horses-for-different-courses/)
- [Rust Versus Go - Which Is My Preferred Language?](https://medium.com/pragmatic-programmers/rust-versus-go-ac4a30cb7033)
- [Rust vs Go in 2024](https://bitfieldconsulting.com/posts/rust-vs-go)
- [Rust vs. Go](https://medium.com/@mcgeehan/rust-vs-go-cdb75665047c)
- [I Tried Rust in Production. Everything Died. Go Is King](https://abhinavvsingh.medium.com/i-tried-rust-in-production-everything-died-go-is-king-a1600eaa5b94)
- [Why Rust Is the Most Overrated Language of the Decade](https://abhinavvsingh.medium.com/why-rust-is-the-most-overrated-language-of-the-decade-4dbc1eaa8bf9)

## Scala

- [Scala vs. Go](https://www.quora.com/Scala-vs-Go-Could-people-help-compare-contrast-these-on-relative-merits-demerits)

## Swagger UI

- [Implementing Swagger in Go Projects](https://medium.com/julotech/implementing-swagger-in-go-projects-8579a5fb955)
  über die Einbindung mit den Tools [go-swagger](https://github.com/go-swagger/go-swagger) und
  [swag](https://github.com/swaggo/swag).

## Swift

- [Go vs. Swift - The Languages of The Modern Tech Giants](http://jakerockland.com/go-vs-swift.pdf)

## Zig

- [Zig Is Quietly Doing What Go Fans Always Wanted](https://abhinavvsingh.medium.com/zig-is-quietly-doing-what-go-fans-always-wanted-fe0778e16ce1)
- [Why Zig instead of C, Rust or Go?](https://tomas-svojanovsky.medium.com/why-zig-instead-of-c-rust-or-go-662a6c7031c4)

