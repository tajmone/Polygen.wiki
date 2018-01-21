    polygen v1.0.6

Lista dei caratteri impiegabili nelle grammatiche Polygen.

-----

**Indice**

<!-- MarkdownTOC autolink="true" bracket="round" autoanchor="false" lowercase="true" lowercase_only_ascii="true" uri_encoding="true" depth="3" -->

- [Introduzione](#introduzione)
- [Ascii Escapes](#ascii-escapes)
- [Link](#link)
    - [Pagine Correlate](#pagine-correlate)
    - [Link di Approfondimento](#link-di-approfondimento)

<!-- /MarkdownTOC -->

-----

# Introduzione

Nella scrittura di grammatiche del PolyGen possiamo fuire di un set di caratteri limitato ad un sottoinsieme dell'Ascii. Nello specifico:

__Al di fuori delle stringhe__, i caratteri consentiti sono:

- `a`–`z` e `A`–`Z`  — tutte le lettere dell'alfabeto (senza accenti o altri modificatori, come diacritici, ecc.) sia minuscole che maiuscole
- `0`–`9` — qualsiasi numero

__All'interno di stringhe__, i caratteri consentiti sono:

- `a`–`z` e `A`–`Z`  — tutte le lettere dell'alfabeto (senza accenti o altri modificatori, come diacritici, ecc.) sia minuscole che maiuscole
- `0`–`9` — qualsiasi numero
- i seguenti caratteri di punteggiatura:

    ```
    , ; . : ! ? ( ) [ ] { }
    ```

- i seguenti simboli:
    ```
    + - * / ^ = ~ < > % # $ £ & @ ' ` _ |
    ```

- ulteriori caratteri tramite escape sequences:
    - `"` virgolette doppie (tramite `\"`)
    - `\` backslash (tramite `\\`)
    - tabulatore (tramite `\t`)
    - backspace (tramite `\b`)
    - line feed (`LF`, tramite `\n`)
    - carriage return (`CR`, tramite `\r`)
- qualsiasi carattere Ascii tramite `\nnn` (dove _nnn_ è un codice Ascii decimale a tre cifre)

# Ascii Escapes

La sequenza escape `\nnn`, menzionata sopra, è in grado di produrre qualsiasi carattere nel range 0–255. Benché nel manuale di Polygen essa sia menzionata come "codice ASCII decimale", in realtà questa sequenza escape produrrà nell'output finale il byte rappresentato dal valore _nnn_ — se questi verrà interpretato come Ascii o meno, dipenderà dal contesto in cui l'output verrà maneggiato.

La codifica Ascii originale (a 7 bit) riguarda solo i caratteri compresi tra 0–127. I caratteri da 128 a 255 possono essere interpretati diversamente a seconda del contesto. In passato era comune utilizzare diversi sistemi di codifica per interpretare i caratteri da 128–255 (le _code page_, ma anche set di caratteri proprietari) a seconda del contesto linguistico, o per altre ragioni, comunque al fine di ottimizzare quello che un tempo era un set di caratteri assai limitato.

Oggi, con l'avvento dell'Unicode, è molto più comune trovare applicazioni che interpreteranno l'input testuale secondo la codifica UTF-8. In tali contesti, è più utile pensare alla sequenza di escape di Polygen come una "Char escape", o più semplicemente una "Byte escape" — ossia una sequenza escape in grado di produrre qualsiasi carattere/byte nel range 0–255.

In quest'ottica, `\nnn` può essere usata per produrre qualsiasi carattere Unicode tramite la sequenza di byte che lo rappresenta in UTF-8.




# Link

## Pagine Correlate

- [Unicode][Unicode]


## Link di Approfondimento

- [Wikipedia: ASCII][ASCII]
- [Wikipedia: Unicode][Unicode]
- [Wikipedia: UTF-8][UTF-8]

[ASCII]: https://it.wikipedia.org/wiki/ASCII "Visita la pagina 'ASCII' su Wikipedia"
[Unicode]: https://it.wikipedia.org/wiki/Unicode "Visita la pagina 'Unicode' su Wikipedia"
[UTF-8]: https://it.wikipedia.org/wiki/UTF-8 "Visita la pagina 'UTF-8' su Wikipedia"


[Unicode]: ./Unicode  "Vedi la pagina 'Unicode` di questo Wiki"