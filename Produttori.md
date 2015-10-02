Al momento non esiste una procedura di inserimento nuovo Produttore pertanto è necessario aggiungerli direttamente sul database. Un nuovo produttore, una volta inserito, risulta automaticamente **visibile a tutti i gruppi** iscritti i quali potranno consultare la scheda del Produttore e l'[Anagrafica Prodotti](https://github.com/iGruppi/iGruppi/wiki/Anagrafica-Prodotti).

### Inserimento nuovo Produttore
Ogni nuovo Produttore deve necessariamente avere un [Gestore Produttore](https://github.com/iGruppi/iGruppi/wiki/Ruoli) assegnato.
Le operazioni da svolgere sono 2:
* inserire un nuovo record nella tabella _produttori_
* inserire un nuovo record nella tabella _users_produttori_

### Acquisizione di un Produttore
Una volta inserito il Produttore risulta visibile a tutti nell'area _Produttori_. 
Ogni gruppo, in totale autonomia, può acquisire o meno il produttore. L'operazione viene effettuata assegnando un [Referente interno](https://github.com/iGruppi/iGruppi/wiki/Ruoli) nell'area Utenti (operazione consentita solo al Fondatore del Gruppo). Fino a quando non verrà assegnato un Referente il gruppo non potrà creare un Listino (o vedere quelli condivisi) e di conseguenza aprire un ordine.