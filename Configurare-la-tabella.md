**Premessa: Si consiglia di avere conoscenze base dei linguaggi di programmazione HTML, PHP e SQL.**

Versione dello script utilizzata per questa guida: v. 2.5

***
## Preparazione del database

Prima di tutto, accedere al CPanel del web server, creare un database con l'apposita funzione ed entrarci con PHPMyAdmin.
Quindi, scaricare il file `tabellainterrogati.sql` dal codice di GitHub e cliccare su importa nel database. Dopodichè esegui.
![PHPMyAdmin: funzioni database](http://www.hostingtalk.it/wp-content/uploads/2013/03/phpmyadmin_dati_tabella.png)
Si consiglia di aggiungere le righe degli studenti manualmente utilizzando un client MySQL come [HeidiSQL](http://www.heidisql.com/) oppure tramite codice SQL (solo per i più esperti in questo linguaggio).
Ora siamo pronti per collegare il database alla tabella.
## Collegamento del database alla tabella

Per fare ciò basta rimpiazzare le scritte `HOST`, `USERNAME`, `PASSWORD`, `DBNAME` e `Interrogati` alle righe 56,57,58 del file principale `tabella.php` con i dati del proprio host MySQL (solitamente localhost, ma potrebbe variare in base al proprio fornitore), il nome utente del database, la password, il nome attribuito al database e la tabella (che cambia se si ha cambiato nome alla tabella dopo l'importazione).

### Modifica dei dati facoltativi

I dati facoltativi sono: le materie che non sono già aggiunte, ....
Per ora, si possono aggiugere andando a fare copia incolla delle righe 49 e 66 e incollarle sotto ogni relativo spazio, per poi modificare le stringhe tra i tag `<tr>` (Quello della prima riga è il nome della colonna visibile, mentre la seconda riga prende i dati dal database per creare e mostrare le righe della tabella).


Prossimamente ci sarà un setup di installazione che renderà questo processo più semplice.