L'Anagrafica Prodotti è l'elenco dei prodotti di ogni Produttore presente in iGruppi. Tale elenco è univoco per l'intero sistema installato, vale a dire che non è possibile avere più di una anagrafica prodotti per ogni produttore. La **flessibilità** sulla gestione di tale anagrafica per i GAS avviene tramite i [[Listini]].

I gruppi infatti possono gestire in totale autonomia i prodotti dei listini creati e aggiungere un nuovo prodotto ad un listino esistente. Una volta aggiunto un prodotto ad un listino questo può essere **acquisito** dagli altri gruppi nei propri listini.

### Prodotto in produzione
Si definisce in produzione un prodotto che è stato acquisito (e quindi utilizzato) **da tutti i listini esistenti**. Nella tabella prodotti il campo _production_ determina se un prodotto è in produzione o meno.
Quando un prodotto viene aggiunto da un gruppo in un listino questo entra nella tabella _prodotti_ con il flag _production_ impostato a _N_ (provvisorio), diventa poi **definitivo** (in produzione) quando viene incluso in tutti i listini che fanno capo alla stessa Anagrafica prodotti.
In pratica tramite questo flag andiamo a codificare i prodotti "in produzione" (disponibili e visibili a tutti) e non (visibili solo a chi li crea tramite l'associazione al proprio listino).


### Acquisizione Prodotto e passaggio in produzione
Un prodotto inserito da un gruppo in autonomia (vedi sopra) può essere preso in carico anche dagli altri gruppi. Una procedura apposita verifica, ed eventualmente segnala, che un nuovo prodotto è stato inserito da un altro GAS. Ogni gruppo **in modo autonomo** può aggiungere il prodotto al suo listino (o ai suoi listini nel caso ne abbia creati diversi). Tale aggregazione non fa altro che aggiungere il record del prodotto corrispondente nella tabella _prodotti_listini_. Ad ogni acquisizione di un prodotto in un listino un'altra procedura verifica se tutti i listini esistenti hanno acquisito il prodotto e, in caso positivo, **passa il prodotto in produzione** (spostando il flag _production_ della tabella _prodotti_ su _S_).

### Scheda prodotto

Ogni prodotto (record della tabella _prodotti_) è composto dai seguenti campi:

* _idprodotto_ int(10) UNSIGNED (PK)
* _idproduttore_ int(10) UNSIGNED (FK)
* _idsubcat_ int(11) (FK)
* _codice_ varchar(50)
* _descrizione_ varchar(255)
* _udm_ varchar(30)
* _moltiplicatore_ float(10,2)
* _attivo_ enum('S','N')
* _costo_ decimal(8,2)
* _aliquota_iva_ tinyint(4)
* _note_ varchar (1024)

#### Unità di misura
Il campo _udm_ può essere valorizzato con uno dei seguenti valori:
* Confezione
* Pezzo
* Kg
* Litro


#### Pezzatura/Taglio
....


#### Aliquota IVA
....


#### Attivo
...