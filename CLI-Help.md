    polygen v1.0.6

# Guida all'Uso Tramite Riga di Comando

Segue il testo di aiuto prodotto invocando `polygen` riga di comando (tramite Windows [CMD]):

```
C:\>polygen

Polygen (type 2) v1.0.6 built 20051011 - http://www.polygen.org
Manta/Spinning Kids alias Alvise Spano' anno MMII ac insequenti fecit.

usage: polygen [OPTION]... SOURCES...

 SOURCE     source file(s) providing grammar definition

 OPTION
  -eof STR  use string STR as end-of-file (default: STR = "\n")
  -help     display this help message
  -info     alias for '-S I'
  -l LABEL  add LABEL to initial active label environment
  -o DEST   output to DEST file
  -pedantic set warning level to maximum
  -pre      output preprocessed source grammar
  -seed N   pass unsigned integer N as random seed
  -S SYM    use SYM as starting non-terminal symbol (default: SYM = S)
  -t        check source grammar and output inferred global label groups
  -v        be verbose
  -X N      iterate generation for N times (default: N = 1)
  -W N      set warning pedantry at level N (default: N = 1)
  --help  Display this list of options
```



[CMD]: https://it.wikipedia.org/wiki/Cmd.exe "Visita la pagina'Cmd.exe' di Wikipedia"