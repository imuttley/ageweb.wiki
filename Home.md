Welcome to the ageweb wiki!

install webcomponent library:

`<script defer="defer" src="https://cdn.jsdelivr.net/gh/imuttley/ageweb@latest/build/static/js/main.{version}.js"></script>`

use componet `<enea-table-gest/>`  where ever you need.

> ...

> < section >

> < enea-table-gest showLogo="yes"  name="avvisi" />

> < /section >

> ...

attributes:

* name
valid values are: avvisi, gare, esiti, allegati

* listnums
only for allegati. valid: 
1. Procedura di gara
2. Affidamenti diretti
3. Provvedimenti Finali con Aggiudicazione
4. Provvedimenti Finali senza Aggiudicazione

* showlogo 
for show ENEA logo in upper left.

## direct call by hash

hash value => attrib assignment 

* `#gare` => name='gare'
* `#avvisi` => name='avvisi'
* `#esiti` => name='esiti'
* `#allegatiX` => name='allegati' listnum=X


