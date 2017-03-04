Nei siti con SSL e HTTPS abilitati, il popup delle modifiche non viene mostrato come dovrebbe, cliccando sull'apposito pulsante (vedi bug #6). Come risolverlo? Basta modificare il codice inserendo un altro script.
## Da cosa è causato?
Attivazione SSL e HTTPS nel dominio. Il feed a cui ssi fa riferimento non ha HTTPS abilitato e di conseguenza non viene stampato nulla.
## Come può essere risolto?
Cambiando questo pezzo di codice nel file popup.php: (righe 103-105)

`<script language="JavaScript" src="http://feedroll.com/rssviewer/feed2js.php?src=https%3A%2F%2Fgithub.com%2Fmaicol07%2Ftabellainterrogati%2Freleases.atom&chan=y&utf=y&pc=y&html=a"  charset="UTF-8" type="text/javascript"></script>`

`<noscript>`

`<a href="http://feedroll.com/rssviewer/feed2js.php?src=https%3A%2F%2Fgithub.com%2Fmaicol07%2Ftabellainterrogati%2Freleases.atom&chan=y&utf=y&pc=y&html=y">Visualizza Changelog</a>`

`</noscript>`

con questo:

` <!-- start feedwind code --> <script type="text/javascript" src="https://feed.mikle.com/js/fw-loader.js" data-fw-param="15377/"></script> <!-- end feedwind code --> `

La soluzione è diversa graficamente e un pò più lenta ma funziona.
Alternativamente, è possibile anche sostituire il codice con un iframe (utile per chi non ha JavaScript abilitato nel browser):

` <iframe src="https://feed.mikle.com/widget/v2/15377/"></iframe> `