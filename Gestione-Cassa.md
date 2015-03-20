La gestione della cassa sarà accessibile esclusivamente agli utenti abilitati come Tesoriere (vedi [[Ruoli]]).
Le operazioni che il Tesoriere potrà gestire sono:

* **Inserimento movimenti** (entrate/uscite) sui conti degli utenti
* Correzione dei movimenti precedentemente inseriti (per ora non prevediamo la cancellazione di un movimento)
* **Archiviazione ordine** (il sistema distribuisce gli importi negativi relativi all'ordine effettuato da ogni singolo utente)


### Struttura Database

La tabella che archivia i movimenti della cassa è così composta:

* _idoperazione_ (INT unsigned)
* _iduser_ (INT unsigned) -> FK tabella _users_
* _importo_ (DECIMAL 10,2 signed)
* _data_ (DATETIME)
* _descrizione_ (VARCHAR 255)
* _idordine_ (INT unsigned) -> FK tabella _ordini_

N.B.: Il campo _idordine_ potrà essere valorizzato _NULL_ nel caso in cui si tratti di un movimento inserito manualmente dal Tesoriere (Saldo iniziale, Prestiti ad altri utenti, Altre spese non da ordini, ecc.).