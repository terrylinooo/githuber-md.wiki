Name the language after the opening fence of a code block, and the block is highlighted on your site.

### Markdown

````
```php
echo "Hello, world!";
```
````

### HTML

```html
<pre><code class="language-php">echo "Hello, world!";
</code></pre>
```

Highlighting uses Prism or highlight.js, whichever is turned on in Githuber MD > Dashboard; when both are on, only Prism runs. Every language each library has is bundled with the plugin, and a page loads only the languages it uses. A language the library does not know is left unhighlighted.

## Rendered, not highlighted

These names draw a diagram or math instead, when that feature is turned on:

| Name | Feature |
| --- | --- |
| `mermaid` | Mermaid |
| `flow`, `flowchart` | Flowcharts |
| `seq`, `sequence` | Sequence diagrams |
| `katex` | KaTeX |
| `mathjax` | MathJax |

## Prism 1.30

| Name | Language | Also accepted |
| --- | --- | --- |
| `abap` | ABAP |  |
| `abnf` | ABNF |  |
| `actionscript` | ActionScript |  |
| `ada` | Ada |  |
| `agda` | Agda |  |
| `al` | AL |  |
| `antlr4` | ANTLR4 | `g4` |
| `apacheconf` | Apache Configuration |  |
| `apex` | Apex |  |
| `apl` | APL |  |
| `applescript` | AppleScript |  |
| `aql` | AQL |  |
| `arduino` | Arduino | `ino` |
| `arff` | ARFF |  |
| `armasm` | ARM Assembly | `arm-asm` |
| `arturo` | Arturo | `art` |
| `asciidoc` | AsciiDoc | `adoc` |
| `asm6502` | 6502 Assembly |  |
| `asmatmel` | Atmel AVR Assembly |  |
| `aspnet` | ASP.NET (C#) |  |
| `autohotkey` | AutoHotkey |  |
| `autoit` | AutoIt |  |
| `avisynth` | AviSynth | `avs` |
| `avro-idl` | Avro IDL | `avdl` |
| `awk` | AWK | `gawk` |
| `bash` | Bash | `sh`, `shell` |
| `basic` | BASIC |  |
| `batch` | Batch |  |
| `bbcode` | BBcode | `shortcode` |
| `bbj` | BBj |  |
| `bicep` | Bicep |  |
| `birb` | Birb |  |
| `bison` | Bison |  |
| `bnf` | BNF | `rbnf` |
| `bqn` | BQN |  |
| `brainfuck` | Brainfuck |  |
| `brightscript` | BrightScript |  |
| `bro` | Bro |  |
| `bsl` | BSL (1C:Enterprise) | `oscript` |
| `c` | C |  |
| `cfscript` | CFScript | `cfc` |
| `chaiscript` | ChaiScript |  |
| `cil` | CIL |  |
| `cilkc` | Cilk/C | `cilk-c` |
| `cilkcpp` | Cilk/C++ | `cilk-cpp`, `cilk` |
| `clike` | C-like |  |
| `clojure` | Clojure |  |
| `cmake` | CMake |  |
| `cobol` | COBOL |  |
| `coffeescript` | CoffeeScript | `coffee` |
| `concurnas` | Concurnas | `conc` |
| `cooklang` | Cooklang |  |
| `coq` | Coq |  |
| `cpp` | C++ |  |
| `crystal` | Crystal |  |
| `csharp` | C# | `cs`, `dotnet` |
| `cshtml` | Razor C# | `razor` |
| `csp` | Content-Security-Policy |  |
| `css` | CSS |  |
| `css-extras` | CSS Extras |  |
| `csv` | CSV |  |
| `cue` | CUE |  |
| `cypher` | Cypher |  |
| `d` | D |  |
| `dart` | Dart |  |
| `dataweave` | DataWeave |  |
| `dax` | DAX |  |
| `dhall` | Dhall |  |
| `diff` | Diff |  |
| `django` | Django/Jinja2 | `jinja2` |
| `dns-zone-file` | DNS zone file | `dns-zone` |
| `docker` | Docker | `dockerfile` |
| `dot` | DOT (Graphviz) | `gv` |
| `ebnf` | EBNF |  |
| `editorconfig` | EditorConfig |  |
| `eiffel` | Eiffel |  |
| `ejs` | EJS | `eta` |
| `elixir` | Elixir |  |
| `elm` | Elm |  |
| `erb` | ERB |  |
| `erlang` | Erlang |  |
| `etlua` | Embedded Lua templating |  |
| `excel-formula` | Excel Formula | `xlsx`, `xls` |
| `factor` | Factor |  |
| `false` | False |  |
| `firestore-security-rules` | Firestore security rules |  |
| `flow` | Flow |  |
| `fortran` | Fortran |  |
| `fsharp` | F# |  |
| `ftl` | FreeMarker Template Language |  |
| `gap` | GAP (CAS) |  |
| `gcode` | G-code |  |
| `gdscript` | GDScript |  |
| `gedcom` | GEDCOM |  |
| `gettext` | gettext | `po` |
| `gherkin` | Gherkin |  |
| `git` | Git |  |
| `glsl` | GLSL |  |
| `gml` | GameMaker Language | `gamemakerlanguage` |
| `gn` | GN | `gni` |
| `go` | Go |  |
| `go-module` | Go module | `go-mod` |
| `gradle` | Gradle |  |
| `graphql` | GraphQL |  |
| `groovy` | Groovy |  |
| `haml` | Haml |  |
| `handlebars` | Handlebars | `hbs`, `mustache` |
| `haskell` | Haskell | `hs` |
| `haxe` | Haxe |  |
| `hcl` | HCL |  |
| `hlsl` | HLSL |  |
| `hoon` | Hoon |  |
| `hpkp` | HTTP Public-Key-Pins |  |
| `hsts` | HTTP Strict-Transport-Security |  |
| `http` | HTTP |  |
| `ichigojam` | IchigoJam |  |
| `icon` | Icon |  |
| `icu-message-format` | ICU Message Format |  |
| `idris` | Idris | `idr` |
| `iecst` | Structured Text (IEC 61131-3) |  |
| `ignore` | .ignore | `gitignore`, `hgignore`, `npmignore` |
| `inform7` | Inform 7 |  |
| `ini` | Ini |  |
| `io` | Io |  |
| `j` | J |  |
| `java` | Java |  |
| `javadoc` | JavaDoc |  |
| `javadoclike` | JavaDoc-like |  |
| `javascript` | JavaScript | `js` |
| `javastacktrace` | Java stack trace |  |
| `jexl` | Jexl |  |
| `jolie` | Jolie |  |
| `jq` | JQ |  |
| `js-extras` | JS Extras |  |
| `js-templates` | JS Templates |  |
| `jsdoc` | JSDoc |  |
| `json` | JSON | `webmanifest` |
| `json5` | JSON5 |  |
| `jsonp` | JSONP |  |
| `jsstacktrace` | JS stack trace |  |
| `jsx` | React JSX |  |
| `julia` | Julia |  |
| `keepalived` | Keepalived Configure |  |
| `keyman` | Keyman |  |
| `kotlin` | Kotlin | `kt`, `kts` |
| `kumir` | KuMir (КуМир) | `kum` |
| `kusto` | Kusto |  |
| `latex` | LaTeX | `tex`, `context` |
| `latte` | Latte |  |
| `less` | Less |  |
| `lilypond` | LilyPond | `ly` |
| `linker-script` | GNU Linker Script | `ld` |
| `liquid` | Liquid |  |
| `lisp` | Lisp | `emacs`, `elisp`, `emacs-lisp` |
| `livescript` | LiveScript |  |
| `llvm` | LLVM IR |  |
| `log` | Log file |  |
| `lolcode` | LOLCODE |  |
| `lua` | Lua |  |
| `magma` | Magma (CAS) |  |
| `makefile` | Makefile |  |
| `markdown` | Markdown | `md` |
| `markup` | Markup | `html`, `xml`, `svg`, `mathml`, `ssml`, `atom`, `rss` |
| `markup-templating` | Markup templating |  |
| `mata` | Mata |  |
| `matlab` | MATLAB |  |
| `maxscript` | MAXScript |  |
| `mel` | MEL |  |
| `mermaid` | Mermaid |  |
| `metafont` | METAFONT |  |
| `mizar` | Mizar |  |
| `mongodb` | MongoDB |  |
| `monkey` | Monkey |  |
| `moonscript` | MoonScript | `moon` |
| `n1ql` | N1QL |  |
| `n4js` | N4JS | `n4jsd` |
| `nand2tetris-hdl` | Nand To Tetris HDL |  |
| `naniscript` | Naninovel Script | `nani` |
| `nasm` | NASM |  |
| `neon` | NEON |  |
| `nevod` | Nevod |  |
| `nginx` | nginx |  |
| `nim` | Nim |  |
| `nix` | Nix |  |
| `nsis` | NSIS |  |
| `objectivec` | Objective-C | `objc` |
| `ocaml` | OCaml |  |
| `odin` | Odin |  |
| `opencl` | OpenCL |  |
| `openqasm` | OpenQasm | `qasm` |
| `oz` | Oz |  |
| `parigp` | PARI/GP |  |
| `parser` | Parser |  |
| `pascal` | Pascal | `objectpascal` |
| `pascaligo` | Pascaligo |  |
| `pcaxis` | PC-Axis | `px` |
| `peoplecode` | PeopleCode | `pcode` |
| `perl` | Perl |  |
| `php` | PHP |  |
| `php-extras` | PHP Extras |  |
| `phpdoc` | PHPDoc |  |
| `plant-uml` | PlantUML | `plantuml` |
| `plsql` | PL/SQL |  |
| `powerquery` | PowerQuery | `pq`, `mscript` |
| `powershell` | PowerShell |  |
| `processing` | Processing |  |
| `prolog` | Prolog |  |
| `promql` | PromQL |  |
| `properties` | .properties |  |
| `protobuf` | Protocol Buffers |  |
| `psl` | PATROL Scripting Language |  |
| `pug` | Pug |  |
| `puppet` | Puppet |  |
| `pure` | Pure |  |
| `purebasic` | PureBasic | `pbfasm` |
| `purescript` | PureScript | `purs` |
| `python` | Python | `py` |
| `q` | Q (kdb+ database) |  |
| `qml` | QML |  |
| `qore` | Qore |  |
| `qsharp` | Q# | `qs` |
| `r` | R |  |
| `racket` | Racket | `rkt` |
| `reason` | Reason |  |
| `regex` | Regex |  |
| `rego` | Rego |  |
| `renpy` | Ren'py | `rpy` |
| `rescript` | ReScript | `res` |
| `rest` | reST (reStructuredText) |  |
| `rip` | Rip |  |
| `roboconf` | Roboconf |  |
| `robotframework` | Robot Framework | `robot` |
| `ruby` | Ruby | `rb` |
| `rust` | Rust |  |
| `sas` | SAS |  |
| `sass` | Sass (Sass) |  |
| `scala` | Scala |  |
| `scheme` | Scheme |  |
| `scss` | Sass (SCSS) |  |
| `shell-session` | Shell session | `sh-session`, `shellsession` |
| `smali` | Smali |  |
| `smalltalk` | Smalltalk |  |
| `smarty` | Smarty |  |
| `sml` | SML | `smlnj` |
| `solidity` | Solidity (Ethereum) | `sol` |
| `solution-file` | Solution file | `sln` |
| `soy` | Soy (Closure Template) |  |
| `sparql` | SPARQL | `rq` |
| `splunk-spl` | Splunk SPL |  |
| `sqf` | SQF: Status Quo Function (Arma 3) |  |
| `sql` | SQL |  |
| `squirrel` | Squirrel |  |
| `stan` | Stan |  |
| `stata` | Stata Ado |  |
| `stylus` | Stylus |  |
| `supercollider` | SuperCollider | `sclang` |
| `swift` | Swift |  |
| `systemd` | Systemd configuration file |  |
| `t4-cs` | T4 Text Templates (C#) | `t4` |
| `t4-templating` | T4 templating |  |
| `t4-vb` | T4 Text Templates (VB) |  |
| `tap` | TAP |  |
| `tcl` | Tcl |  |
| `textile` | Textile |  |
| `toml` | TOML |  |
| `tremor` | Tremor | `trickle`, `troy` |
| `tsx` | React TSX |  |
| `tt2` | Template Toolkit 2 |  |
| `turtle` | Turtle | `trig` |
| `twig` | Twig |  |
| `typescript` | TypeScript | `ts` |
| `typoscript` | TypoScript | `tsconfig` |
| `unrealscript` | UnrealScript | `uscript`, `uc` |
| `uorazor` | UO Razor Script |  |
| `uri` | URI | `url` |
| `v` | V |  |
| `vala` | Vala |  |
| `vbnet` | VB.Net |  |
| `velocity` | Velocity |  |
| `verilog` | Verilog |  |
| `vhdl` | VHDL |  |
| `vim` | vim |  |
| `visual-basic` | Visual Basic | `vb`, `vba` |
| `warpscript` | WarpScript |  |
| `wasm` | WebAssembly |  |
| `web-idl` | Web IDL | `webidl` |
| `wgsl` | WGSL |  |
| `wiki` | Wiki markup |  |
| `wolfram` | Wolfram language | `mathematica`, `nb`, `wl` |
| `wren` | Wren |  |
| `xeora` | Xeora | `xeoracube` |
| `xml-doc` | XML doc (.net) |  |
| `xojo` | Xojo (REALbasic) |  |
| `xquery` | XQuery |  |
| `yaml` | YAML | `yml` |
| `yang` | YANG |  |
| `zig` | Zig |  |

## highlight.js 11

| Name | Language | Also accepted |
| --- | --- | --- |
| `1c` | 1C:Enterprise |  |
| `abnf` | Augmented Backus-Naur Form |  |
| `accesslog` | Apache Access Log |  |
| `actionscript` | ActionScript | `as` |
| `ada` | Ada |  |
| `angelscript` | AngelScript | `asc` |
| `apache` | Apache config | `apacheconf` |
| `applescript` | AppleScript | `osascript` |
| `arcade` | ArcGIS Arcade |  |
| `arduino` | Arduino | `ino` |
| `armasm` | ARM Assembly | `arm` |
| `asciidoc` | AsciiDoc | `adoc` |
| `aspectj` | AspectJ |  |
| `autohotkey` | AutoHotkey | `ahk` |
| `autoit` | AutoIt |  |
| `avrasm` | AVR Assembly |  |
| `awk` | Awk |  |
| `axapta` | X++ | `x++` |
| `bash` | Bash | `sh`, `zsh` |
| `basic` | BASIC |  |
| `bnf` | Backus–Naur Form |  |
| `brainfuck` | Brainfuck | `bf` |
| `c` | C | `h` |
| `cal` | C/AL |  |
| `capnproto` | Cap’n Proto | `capnp` |
| `ceylon` | Ceylon |  |
| `clean` | Clean | `icl`, `dcl` |
| `clojure-repl` | Clojure REPL |  |
| `clojure` | Clojure | `clj`, `edn` |
| `cmake` | CMake | `cmake.in` |
| `coffeescript` | CoffeeScript | `coffee`, `cson`, `iced` |
| `coq` | Coq |  |
| `cos` | Caché Object Script | `cls` |
| `cpp` | C++ | `cc`, `c++`, `h++`, `hpp`, `hh`, `hxx`, `cxx` |
| `crmsh` | crmsh | `crm`, `pcmk` |
| `crystal` | Crystal | `cr` |
| `csharp` | C# | `cs`, `c#` |
| `csp` | CSP |  |
| `css` | CSS |  |
| `d` | D |  |
| `dart` | Dart |  |
| `delphi` | Delphi | `dpr`, `dfm`, `pas`, `pascal` |
| `diff` | Diff | `patch` |
| `django` | Django | `jinja` |
| `dns` | DNS Zone | `bind`, `zone` |
| `dockerfile` | Dockerfile | `docker` |
| `dos` | Batch file (DOS) | `bat`, `batch`, `cmd` |
| `dsconfig` | dsconfig |  |
| `dts` | Device Tree |  |
| `dust` | Dust | `dst` |
| `ebnf` | Extended Backus-Naur Form |  |
| `elixir` | Elixir | `ex`, `exs` |
| `elm` | Elm |  |
| `erb` | ERB |  |
| `erlang-repl` | Erlang REPL |  |
| `erlang` | Erlang | `erl` |
| `excel` | Excel formulae | `xlsx`, `xls` |
| `fix` | FIX |  |
| `flix` | Flix |  |
| `fortran` | Fortran | `f90`, `f95` |
| `freedesktop` | FreeDesktop config | `desktop`, `systemd` |
| `fsharp` | F# | `fs`, `f#` |
| `gams` | GAMS | `gms` |
| `gauss` | GAUSS | `gss` |
| `gcode` | G-code (ISO 6983) | `nc` |
| `gherkin` | Gherkin | `feature` |
| `glsl` | GLSL |  |
| `gml` | GML |  |
| `go` | Go | `golang` |
| `golo` | Golo |  |
| `gradle` | Gradle |  |
| `graphql` | GraphQL | `gql` |
| `groovy` | Groovy |  |
| `haml` | HAML |  |
| `handlebars` | Handlebars | `hbs`, `html.hbs`, `html.handlebars`, `htmlbars` |
| `haskell` | Haskell | `hs` |
| `haxe` | Haxe | `hx` |
| `hsp` | HSP |  |
| `http` | HTTP | `https` |
| `hy` | Hy | `hylang` |
| `inform7` | Inform 7 | `i7` |
| `ini` | TOML, also INI | `toml` |
| `irpf90` | IRPF90 |  |
| `isbl` | ISBL |  |
| `java` | Java | `jsp` |
| `javascript` | JavaScript | `js`, `jsx`, `mjs`, `cjs` |
| `jboss-cli` | JBoss CLI | `wildfly-cli` |
| `json` | JSON | `jsonc`, `json5` |
| `julia-repl` | Julia REPL | `jldoctest` |
| `julia` | Julia |  |
| `kotlin` | Kotlin | `kt`, `kts`, `ktm`, `ktx` |
| `lasso` | Lasso | `ls`, `lassoscript` |
| `latex` | LaTeX | `tex` |
| `ldif` | LDIF |  |
| `leaf` | Leaf |  |
| `less` | Less |  |
| `lisp` | Lisp |  |
| `livecodeserver` | LiveCode |  |
| `livescript` | LiveScript | `ls` |
| `llvm` | LLVM IR |  |
| `lsl` | LSL (Linden Scripting Language) |  |
| `lua` | Lua | `pluto` |
| `makefile` | Makefile | `mk`, `mak`, `make` |
| `markdown` | Markdown | `md`, `mkdown`, `mkd` |
| `mathematica` | Mathematica | `mma`, `wl` |
| `matlab` | Matlab |  |
| `maxima` | Maxima |  |
| `mel` | MEL |  |
| `mercury` | Mercury | `m`, `moo` |
| `mipsasm` | MIPS Assembly | `mips` |
| `mizar` | Mizar |  |
| `mojolicious` | Mojolicious |  |
| `monkey` | Monkey |  |
| `moonscript` | MoonScript | `moon` |
| `n1ql` | N1QL |  |
| `nestedtext` | Nested Text | `nt` |
| `nginx` | Nginx config | `nginxconf` |
| `nim` | Nim |  |
| `nix` | Nix | `nixos` |
| `node-repl` | Node REPL |  |
| `nsis` | NSIS |  |
| `objectivec` | Objective-C | `mm`, `objc`, `obj-c`, `obj-c++`, `objective-c++` |
| `ocaml` | OCaml | `ml` |
| `openscad` | OpenSCAD | `scad` |
| `oxygene` | Oxygene |  |
| `parser3` | Parser3 |  |
| `perl` | Perl | `pl`, `pm` |
| `pf` | Packet Filter config | `pf.conf` |
| `pgsql` | PostgreSQL | `postgres`, `postgresql` |
| `php-template` | PHP template |  |
| `php` | php |  |
| `plaintext` | Plain text | `text`, `txt` |
| `pony` | Pony |  |
| `powershell` | PowerShell | `pwsh`, `ps`, `ps1` |
| `processing` | Processing | `pde` |
| `profile` | Python profiler |  |
| `prolog` | Prolog |  |
| `properties` | .properties |  |
| `protobuf` | Protocol Buffers | `proto` |
| `puppet` | Puppet | `pp` |
| `purebasic` | PureBASIC | `pb`, `pbi` |
| `python-repl` | python-repl | `pycon` |
| `python` | Python | `py`, `gyp`, `ipython` |
| `q` | Q | `k`, `kdb` |
| `qml` | QML | `qt` |
| `r` | R |  |
| `reasonml` | ReasonML | `re` |
| `rib` | RenderMan RIB |  |
| `roboconf` | Roboconf | `graph`, `instances` |
| `routeros` | MikroTik RouterOS script | `mikrotik` |
| `rsl` | RenderMan RSL |  |
| `ruby` | Ruby | `rb`, `gemspec`, `podspec`, `thor`, `irb` |
| `ruleslanguage` | Oracle Rules Language |  |
| `rust` | Rust | `rs` |
| `sas` | SAS |  |
| `scala` | Scala |  |
| `scheme` | Scheme | `scm` |
| `scilab` | Scilab | `sci` |
| `scss` | SCSS |  |
| `shell` | Shell Session | `console`, `shellsession` |
| `smali` | Smali |  |
| `smalltalk` | Smalltalk | `st` |
| `sml` | SML (Standard ML) | `ml` |
| `sqf` | SQF |  |
| `sql` | SQL |  |
| `stan` | Stan | `stanfuncs` |
| `stata` | Stata | `do`, `ado` |
| `step21` | STEP Part 21 | `p21`, `step`, `stp` |
| `stylus` | Stylus | `styl` |
| `subunit` | SubUnit |  |
| `swift` | Swift |  |
| `taggerscript` | Tagger Script |  |
| `tap` | Test Anything Protocol |  |
| `tcl` | Tcl | `tk` |
| `thrift` | Thrift |  |
| `tp` | TP |  |
| `twig` | Twig | `craftcms` |
| `typescript` | TypeScript | `ts`, `tsx`, `mts`, `cts` |
| `vala` | Vala |  |
| `vbnet` | Visual Basic .NET | `vb` |
| `vbscript-html` | VBScript in HTML |  |
| `vbscript` | VBScript | `vbs` |
| `verilog` | Verilog | `v`, `sv`, `svh` |
| `vhdl` | VHDL |  |
| `vim` | Vim Script |  |
| `wasm` | WebAssembly |  |
| `wren` | Wren |  |
| `x86asm` | Intel x86 Assembly |  |
| `xl` | XL | `tao` |
| `xml` | HTML, XML | `html`, `xhtml`, `rss`, `atom`, `xjb`, `xsd`, `xsl`, `plist`, `wsf`, `svg` |
| `xquery` | XQuery | `xpath`, `xq`, `xqm` |
| `yaml` | YAML | `yml` |
| `zephir` | Zephir | `zep` |
