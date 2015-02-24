Riassumo quanto discusso a parole con Marco.

* occorre ripopolare Virtuoso visto che i gDay, gMonth etc funzionano
  nello SPARQL endpoint di virtuoso ma non in isql-vt e in JDBC (e
  quindi nel KS)

* occorre caricare anche i seguenti files con le annotazioni:

    /data/newsreader/datasets/back-knowl/dbpedia-2014-ext.dctsource.tql.gz
    /data/newsreader/datasets/back-knowl/dbpedia-2014-ext.definedby.tql.gz
    /data/newsreader/datasets/eso.definedby.tql.gz
    /data/newsreader/datasets/eso.rdfsclosure.tql.gz
    /data/newsreader/datasets/wikinews/wikinews_definedby.tql.gz
    /data/newsreader/datasets/wikinews/wikinews-timelabels.tql.gz

Nota: i primi 4 files sono costanti e dipendono da BK e ESO ontolgoy.
Gli ultimi 2 sono stati ottenuti con i seguenti comandi RDFpro
(dentro directory /data/newsreader/datasets/wikinews):

    rdfpro @read all-unique.tql.gz all-unique-onlyinferred.tql.gz \
           @groovy -p ../../groovy/gen_definedBy.groovy \
           @unique \
           @write wikinews-definedby.tql.gz

    rdfpro @read all-unique.tql.gz all-unique-onlyinferred.tql.gz \
           @groovy -p ../../groovy/gen_time_label.groovy \
           @unique \
           @write wikinews-timelabels.tql.gz

Segnalo che già che c'ero ho aggiornato gli esempi di lookup come
suggerito da Roldano (testati, funzionano). Resta da verificare che gli
esempi SPARQL siano corretti.
