Ogni utente iscritto a iGruppi può essere abilitato per uno o più dei seguenti ruoli:

* Amministratore di gruppo
* Gestore Produttore
* Referente Produttore
* Incaricato Ordine
* Supervisore Ordine
* Tesoriere

Ogni ruolo, a seconda dell'area che visualizza, è abilitato o meno a determinate operazioni. In alcune aree, ad esempio nella Gestione Ordini, subentrano anche altre variabili, ad esempio lo Stato dell'Ordine.
Per meglio comprendere le dinamiche che vi sono dietro abbiamo creato **griglia** in cui vengono elencati i Permessi per le varie funzionalità, i vari Stati dell'ordine e i ruoli (la X identifica TRUE, consentito). [Consulta la Griglia per i Permessi Ordine per Stato](https://docs.google.com/spreadsheets/d/1psYVCnZGtZDeiSYOVWzYhifJKZ_Gq8MrfSHYVu2D4eU/)

#### Amministratore di gruppo
Gli Amministratori si occupano della **gestione degli utenti** di un determinato gruppo. A livello di database l'amministratore viene gestito tramite il campo _fondatore_ della tabella _users_group_. Nella relazione tra users e groups è possibile impostare tale campo a "S" per ogni utente. Le funzionalità personalizzate per gli amministratori sono gestite direttamente nel codice. La classe specifica per la gestione di tale ruolo è _Model_AclUser_.

#### Gestore Produttore
Si occupa a livello "globale" della **gestione del Produttore** e della relativa **Anagrafica prodotti**.
In iGruppi esiste 1 solo Gestore Produttore per ogni Produttore.
Nel database tale relazione è gestita nella tabella _users_produttori_.
La classe che ne gestisce i permessi è _Model_Produttori_Referente_ (nello specifico tramite il metodo _is_GlobalReferente_ che richiede _idproduttore_ come parametro).


#### Referente Produttore
I Referenti si occupano della gestione dei **Listini** (per Produttore) e degli **Ordini**.
In ogni GAS ci possono essere più Referenti per lo stesso Produttore.
Le relazioni tra produttore, gruppo e utenti per identificare un Referente sono gestite tramite la tabella _referenti_ e il campo di riferimento (PK della tabella _users_) è _iduser_ref_. La classe "Model_Produttori_Referente" verifica se l'utente che sta eseguendo le operazioni è un referente o meno di un determinato gruppo e ne gestisce i vari permessi.

#### Incaricato Ordine
Si occupa della **gestione di un Ordine** internamente al proprio GAS. Quando un Referente Produttore apre un nuovo ordine ne diventa automaticamente anche Incaricato Ordine. L'Amministratore di gruppo può cambiare l'Incaricato Ordine in qualsiasi momento.
Nel database è identificato dal campo _iduser_ref_ della tabella _ordini_groups_.
Le verifiche e i relativi permessi sono gestiti nella classe _Model_Ordini_Ordine_ (pattern Abstract Factory).

#### Supervisore Ordine
Si occupa della gestione di un Ordine ad un livello più alto dell'Incaricato Ordine. Il Referente Produttore che apre un Ordine è sempre Supervisore Ordine.
Nel database è identificato dal campo _iduser_ref_ della tabella _ordini_.
Le verifiche e i relativi permessi sono gestiti nella classe _Model_Ordini_Ordine_ (pattern Abstract Factory).

#### Tesoriere
I Tesorieri dei vari Gruppi (uno o più) sono le persone che svolgono **operazioni relative alla Cassa**.
La gestione a livello di database è identica a quella degli Amministratori di gruppo e il campo della tabella _users_group_ è _contabile_. Le funzionalità personalizzate per i Tesorieri sono gestite direttamente nel codice. La classe specifica per la gestione di tale ruolo è _Model_AclUser_.
