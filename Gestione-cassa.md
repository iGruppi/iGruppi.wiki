### Nozioni generali
La gestione della Cassa sarà accessibile esclusivamente agli utenti abilitati come **Contabile** (vedi [Ruoli](http://www.igruppi.com/manuali-gasista-gas/documentazione-generale/#ruoli-gruppo) di iGruppi).

Le operazioni che il Contabile potrà gestire sono:
* Movimenti (entrate/uscite) sul conto dell'utente
* Correzione dei movimenti precedentemente inseriti

Per ora non prevediamo la cancellazione di un movimento (troppo pericoloso).


Altre operazioni dovranno essere gestite automaticamente allo scatenarsi di un evento:
* Archiviazione ordine: il sistema distribuisce gli importi (negativi) relativi all'ordine effettuato da ogni singolo utente

### Database
Serve una nuova tabella che potrebbe essere denominata *cassa* con i seguenti campi:
* idoperazione (INT unsigned)
* iduser (INT unsigned) -> FK tabella user
* importo (DECIMAL 10,2 signed)
* data (DATETIME)
* descrizione (VARCHAR 255)
* idordine (INT unsigned) -> FK tabella ordini

Il campo *idordine* potrà essere **valorizzato a 0** nel caso in cui si tratti di un movimento inserito manualmente dal Contabile (Saldo iniziale, Prestiti ad altri utenti, Altre spese non da ordini, ecc.).

