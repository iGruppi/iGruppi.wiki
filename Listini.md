Il Listino è un elenco di prodotti appartenenti alla [[Anagrafica Prodotti]] di un produttore. Tale anagrafica è univoca su iGruppi e tutti i listini esistenti fanno riferimento ad essa.
Ogni gruppo può creare e gestire i propri listini in totale autonomia e, successivamente, condividerli con altri gruppi.

Il Referente Produttore (vedi [[Ruoli]]) può generare un nuovo Listino **solo per i Produttori di cui è referente**. Tale Listino viene generato partendo dai prodotti attivi (flag _attivo_=S della tabella _prodotti_) della [[Anagrafica Prodotti]].

Per ogni Listino è possibile gestire:
* Descrizione
* Visibilità
* Validità
* Prodotti

## Condivisione
Per ogni Listino inoltre è possibile gestire la **Condivisione** attraverso il campo _condivisione_ della tabella _listini_groups_. 
Tale campo viene impostato secondo i seguenti criteri:
* PRI (**Privato**)
* SHA (**Condiviso**)
* PUB (**Pubblico**)

Quando un listino viene creato è di default **Privato** (visibile al solo gruppo che lo ha creato).
Successivamente può essere condiviso ad altri gruppi.

#### Listino Condiviso
E' possibile selezionare uno o più gruppi tra quelli esistenti.
In questo caso la condivisione avviene tramite l'aggiunta di 1 record per ogni gruppo a cui viene condiviso il listino nella tabella _listini_groups_ secondo la seguente logica:
* _idlistino_ con la stessa chiave del listino che si sta condividendo
* _idgroup_master_ con idgroup del gruppo che sta condividendo il listino
* _idgroup_slave_ con idgroup del gruppo per cui si vuole condividere il listino


#### Listino Pubblico
Il Listino è visibile a tutti i gruppi esistenti.
In questo caso l'unica operazione effettuata a livello di database è quella di spostare il flag _pubblico_ della tabella _listini_ su _S_.

## Prodotti
In un Listino si possono inserire i vari prodotti dell'anagrafica e per ognuno di essi è possibile modificare alcuni dati a seconda delle esigenze di ogni gruppo.
I campi modificabili per ogni prodotto sono:

* prezzo
* attivo (flag che stabilisce se il prodotto è disponibile o meno)
* note

## Creazione listini

Partendo dall'Anagrafica prodotti esistente di un produttore (tabella _prodotti_) ogni GAS può creare il proprio listino.
Il processo di creazione di un nuovo listino si compone delle seguenti operazioni:

**1)** inserisce 1 record nella tabella _listini_ (questa operazione genera una chiave primaria idlistino, valore autoincrement)

**2)** inserisce 1 record nella tabella _listini_groups_ dove:
* idlistino = FK (Foreign Key) idlistino della tabella listini)
* idgroup_master = FK idgroup del GAS che crea il listino
* idgroup_slave = idgroup_master, quindi stessa FK inserita in idgroup_master
* idproduttore = FK idproduttore della tabella produttori

**3)** inserisce N records, uno per ogni prodotto esistente in [[Anagrafica Prodotti]] su _prodotti_listini_ (con chiave idlistino ottenuto dall'inserimento precedente).
N.B.: per questo ultimo punto, dalla tabella _prodotti_ il sistema preleva solo i prodotti con _production_ = _S_, vedi [[Anagrafica Prodotti]] per maggiori dettagli.

#### Modifica campi di un prodotto
I campi che realmente un referente modifica sono quelli della tabella _prodotti_listini_.

#### Inserimento nuovo prodotto
Un Referente può aggiungere 1 nuovo prodotto solo per un determinato listino da lui precedentemente creato. Dopo aver selezionato il listino a cui aggiungere il prodotto vengono eseguite le seguenti operazioni:

**1)** inserisce 1 record nella tabella _prodotti_ con flag _production_ = _N_ e _iduser_creator_ = _iduser_ di colui che sta effettuando l'operazione

**2)** inserisce 1 record nella tabella _listino_prodotti_ con chiave _idprodotto_ ottenuto dalla query al punto precedente

In questo modo il nuovo prodotto creato sarà presente solo nel listino a cui esso è stato aggiunto. Il prodotto potrà poi essere acquisito dai vari gruppi secondo la procedura descritta in [[Anagrafica-Prodotti#acquisizione-prodotto-e-passaggio-in-produzione]].

#### Cancellazione di un prodotto
Quando un referente cancella un prodotto dal suo listino elimina solo il record presente nella tabella _listino_prodotti_ a meno che non si tratti di un prodotto con flag _production = N_. La cancellazione in questo senso dovrebbe essere vista solo in caso di errori perché per eventuali prodotti "non disponibili" esiste il flag _attivo_.