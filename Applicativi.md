Una lista (probabilmente non esaustiva) di vari applicativi terze parti per il Polygen.


-----

**Indice**

<!-- MarkdownTOC autolink="true" bracket="round" autoanchor="false" lowercase="true" lowercase_only_ascii="true" uri_encoding="true" depth="3" -->

- [Interfacce Grafiche](#interfacce-grafiche)
    - [PolyGUI](#polygui)
- [Classi PHP](#classi-php)
- [Wrappers in C](#wrappers-in-c)
    - [Maciste MUVE](#maciste-muve)

<!-- /MarkdownTOC -->

-----

# Interfacce Grafiche

## PolyGUI

L'unica interfaccia grafica nota per il Polygen è la PolyGUI, un'applicativo per Windows creato da __^anakin^__ e disponibile gratuitamente dalla [pagina di download] del sito www.polygen.org:

- http://www.polygen.org/dist/PolyGUI-1.3.1-win32.zip (link per il download diretto)

È altresi disponibile all'interno dello zippato con i binari di Polygen precompilati per Windows, nel repository di Polygen (testati su Windows 10):

- [`Polygen1.6.0-PolyGUI_Win10.zip`][Polygen Win Zip] (link per il download diretto)


PolyGUI consente di aprire grammatiche sorgenti Polygen, di editarle (dispone di un editor con colorazione di sintassi), e di testarne l'output in formato testo o in HTML.

![PolyGUI Screenshot][PolyGUI]


# Classi PHP

Sono disponibili almeno due classi PHP per interfacciarsi al Polygen.

- [PHPPolygen] — di InuYaksa (PHP5), LGPL 2.1
- [PHP FusaroBot] — di Alessandro Longo (aka AVL), usata per il [FusaroBot]

# Wrappers in C

## Maciste MUVE

Ho trovato in rete un wrapper Polygen in C, risalente al 2005, utilizzato per il Maciste (credo fosse un MUD di qualche tipo): 

- [`polygen.c`][polygen.c]
- [`polygen.h`][polygen.h]

```
/****************************************************************************
 *                                                                          *
 *      .-')          _           /\\,/\\,                                  *
 *    (`_^ (    .----`/          /| || ||                                   *
 *     ` )  \_/`   __/     __,   || || ||           o     |                 *
 *       {   |`  __/      /_/    ||=|= || ,---.,---..,---.|--- ,---.        *
 *       {    \__/ '--.  //     %|| || || ,---||    |`---.|    |---'        *
 *        \_\  >__/    \((       |, \\,\\,`---^`---'``---'`---'`---'        *
 *       _/_/ /` _\_   |))      _-                                          *
 *  jgs /_/__(  /______/`              Maciste MUVE copyright 2005          *
 *                                  by Alessandra Muccinelli (Marhis)       *
 *                                                                          *
 ****************************************************************************
 * Original AFKMud Copyright 1997-2005 by Roger Libiez (Samson), Levi       *
 * Beckerson (Whir), Michael Ward (Tarl), Erik Wolfe (Dwip), Cameron        *
 * Carroll (Cam), Cyberfox, Karangi, Rathian, Raine, and Adjani.            *
 *                                                                          *
 * Original SMAUG 1.4a written by Thoric (Derek Snider) with Altrag,        *
 * Blodkai, Haus, Narn, Scryn, Swordbearer, Tricops, Gorog, Rennard,        *
 * Grishnakh, Fireblade, and Nivek.                                         *
 *                                                                          *
 * Original MERC 2.1 code by Hatchet, Furey, and Kahn.                      *
 *                                                                          *
 * Original DikuMUD code by: Hans Staerfeldt, Katja Nyboe, Tom Madsen,      *
 * Michael Seifert, and Sebastian Hammer.                                   *
 ****************************************************************************
 *     Modulo delle chiamate all'eseguibile polygen e funzioni relative     *
 ****************************************************************************/
```



[PolyGUI]: ./screenshot_PolyGUI.png "Screenshot di PolyGUI in azione"

[pagina di download]: http://www.polygen.org/it/download "Visita la pagina di download di www.polygen.org"

[Polygen Win Zip]: https://github.com/alvisespano/Polygen/raw/master/Polygen1.6.0-PolyGUI_Win10.zip "Scarica gli eseguibili precompilati di Polygen e PolyGUI per Windows (include la DLL compatibile con Win 10)"


[PHPPolygen]: https://www.phpclasses.org/package/4656-PHP-Generate-phrases-based-on-a-grammar-using-Polygen.html "PHPPolygen: Generate phrases based on a grammar using Polygen"
[PHP FusaroBot]: https://pastebin.com/9wcTw5Rf "Visualizza la classe PHP usata da FusaroBot"

[FusaroBot]: http://www.eschaton.it/fusarobot/ "Scopri Diego Fusaro, un PolyBot sempre live ad elargire chicche di saggezza"

[polygen.c]: ftp://fantasiadomain.com/lod/sorgenti_maciste/old/src/polygen.c "Visualizza il sorgente di 'polygen.c' dai sorgenti di maciste"
[polygen.h]: ftp://fantasiadomain.com/lod/sorgenti_maciste/old/src/polygen.h "Visualizza il sorgente di 'polygen.c' dai sorgenti di maciste"
