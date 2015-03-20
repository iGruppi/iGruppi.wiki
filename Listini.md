Il Referente Produttore (vedi [[Ruoli]]) può generare un nuovo Listino **solo per i Produttori di cui è referente**. Tale Listino viene generato partendo dai prodotti attivi (flag _attivo_=S della tabella _prodotti_) della [[Anagrafica Prodotti]].

Per ogni Listino è possibile gestire i seguenti parametri:
* Descrizione
* Visibilità
* Validità
* Prodotti (per ogni prodotto si può gestire solo la visibilità e il prezzo)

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