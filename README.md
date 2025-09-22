# U4-W3-D1

SELECT \* FROM clienti WHERE clienti.nome = 'mario'

SELECT clienti.nome, clienti.cognome FROM clienti WHERE clienti.anno_di_nascita = 1982

SELECT COUNT (fatture) FROM fatture WHERE fatture.iva = 20

SELECT \* FROM prodotti WHERE EXTRACT(YEAR FROM prodotti.data_attivazione)=2017 AND prodotti.in_produzione OR prodotti.in_commercio = true

SELECT \* FROM fatture JOIN clienti ON fatture.id_cliente = clienti.numero_cliente WHERE fatture.importo < 1000

SELECT fatture.numero_fatture, fatture.importo, fatture.data_fattura,fornitori.denominazione FROM fatture JOIN fornitori ON fatture.numero_fornitore = fornitori.numero_fornitore

SELECT COUNT (fatture) FROM fatture WHERE fatture.iva = 20 GROUP BY EXTRACT( YEAR FROM fatture.data_fattura)

SELECT COUNT (fatture), SUM( fatture.importo) FROM fatture GROUP BY EXTRACT( YEAR FROM fatture.data_fattura)
