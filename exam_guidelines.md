# Linee guida per l'esame di Digital Humanities & Data Management per i Beni Culturali (86145, B5079, 48693) 

La presente guida fornisce tutte le informazioni relative all'esame del corso. Alcune di queste informazioni potrebbero subire modifiche o potrebbero essere aggiunte nuove informazioni durante il corso; in tal caso, sarete avvisati tramite Virtuale.

**Da 17/12/2026 in poì questa guida è finale.** 

Per qualsiasi domanda, dubbio, ecc., scrivetemi all'indirizzo laurent.fintoni2@unibo.it 🤝🏻

## Quick links
[What is the exam & requirements](#1)</br>
[Oral exam details](#2)</br>
[Prototype requirements](#3)</br>
[What are the three tracks for the prototype?](#4)</br>
[What are the data sources for the prototype?](#5)</br>
[GenAI/LLM Guidelines](#6)</br>
[Presentation and grading](#7)</br>

## <a id="1"></a>What is the exam? 

Dovreste (in gruppo o individualmente) realizzare un prototipo che illustri la gestione dei dati relativi al patrimonio culturale, scegliendo uno dei tre ambiti/percorsi seguenti: mappe (visualizzazione), collezioni (documentazione) o testi (analisi). 

Questo prototipo vera presentato in un esame orale di circa 15 mins.

### Exam requirements 

1. Il prototipo deve includere quanto segue: 
    - un repository GitHub con sito pubblico (Lezioni [03](https://laurentfintoni.github.io/dh-ravenna-26-27/lessons/03/20261113-workshop01.html), [09](https://laurentfintoni.github.io/dh-ravenna-26-27/lessons/09/20261130-planning.html)); 
    - dati, metadati e varie file requisiti per tutti (vedere [prototype requirements](#3)); 
    - la documentazione relativa alle varie parti del progetto (Lezione [03](https://laurentfintoni.github.io/dh-ravenna-26-27/lessons/03/20261113-workshop01.html), [prototype requirements](#3)); 
    - un Identificatore di Oggetto Digitale (o DOI) fornito da Zenodo (Lezione [14](https://laurentfintoni.github.io/dh-ravenna-26-27/lessons/14/20261214-open-science.html)).
2. Il prototipo può avere una portata limitata, per quanto riguarda il numero di elementi incluse (il minimo richiesto), funzionalità o il livello di rifinitura complessivo (default dei templates). Può anche essere più esteso, se lo desiderate (questo ovviamente se fatto bene può darvi punti extra).

Oltre a quanto sopra, si applicano anche le seguenti disposizioni:
- Il progetto è concepito per essere realizzato in gruppo, ma è possibile farlo individualmente (non frequentanti, o altri casi). 
- Il numero minimo di oggetti da includere nel prototipo è quello indicato nelle raccomandazioni delle lezioni 10-12 (in cui ogni percorso è spiegato in dettaglio).
- La scelta dei dati per il prototipo è libera; durante la [lezione 4](https://laurentfintoni.github.io/dh-ravenna-26-27/lessons/04/20261116-search-lit.html) è stato presentato un elenco di possibili fonti. Se avete accesso a dati tramite lavoro o altri corsi e volete usarli siete benvenuti farlo. L'unica limitazione è che i dati debbano presentare un qualche elemento legato al patrimonio culturale. Non devono necessariamente riguardare oggetti antichi, ma possono anche riguardare il patrimonio moderno o contemporaneo (arte, oggetti, ecc.).
- L’uso o il non uso dell’IA generativa (GenAI) e dei modelli di linguaggio di grandi dimensioni (LLM) viene deciso a livello di gruppo (se si lavora in gruppo). Il non utilizzo della GenAI può farvi guadagnare fino a 2 extra punti  sul voto finale, mentre l’uso della GenAI fino a 1 punto extra. Per tutti i dettagli, consultare [la sezione dedicata alle linee guida sulla GenAI](#6).
- Il prototipo può essere redatto in italiano e/o in inglese, a vostra scelta. Il corso è ufficialmente in italiano, pertanto questa è l'impostazione predefinita. Se desiderete scrivere in inglese, non saranno applicate penalità per eventuali errori.

### <a id="2"></a>Oral exam details

L’esame orale è concepito come una semplice sessione in cui presenterete il vostro prototipo e discuteremo alcune delle vostre scelte e decisioni.

Non è necessario memorizzare i termini o la teoria illustrati nelle slides, ma se siete in grado di utilizzare i termini o i concetti corretti nel spiegare le vostre scelte e decisioni, tanto meglio. L’importante è che mi sia chiaro che comprendete il motivo per cui avete agito in un certo modo.

Se lo desiderete, potete preparare una semplice presentazione con slides (circa 5). È del tutto facoltativo.

Come per la lingua del prototipo, l’esame orale si svolge di default in italiano, ma se volete si può sostenere anche in inglese. Non ci sono penalità per la scelta di una delle due lingue (il vostro italiano è comunque migliore del mio, quindi la penalità dovrebbe ricadere su di me! 🥲).

⚠️  È necessario inviarmi via e-mail il repository del proprio progetto **almeno 24h** prima della data dell’esame.

#### Exam dates

Le date degli esami saranno pubblicate su Virtuale fine Dicembre 2026. Ci saranno almeno 6 appelli a intervali dove possibile non avete impegni di altri corsi. 

## <a id="3"></a>Prototype requirements

I seguenti requisiti si applicano a tutti i prototipi, indipendentemente dal percorso/ambito scelto. Tutti questi aspetti saranno illustrati durante il corso.

- Domanda di ricerca ([Lezione 2](https://laurentfintoni.github.io/dh-ravenna-26-27/lessons/02/20261112-anatomyproject.html));
- Dati (in base al percorso scelto); nel caso usate dati vostri o non disponibili online le dovrette includere nel GitHub repository ([Lezione 6](https://laurentfintoni.github.io/dh-ravenna-26-27/lessons/06/20261123-modelling.html));
- Modello di dati in formatto diagramma E/R, immagina in formato .jpg o .png ([Lezione 6](https://laurentfintoni.github.io/dh-ravenna-26-27/lessons/06/20261123-modelling.html));
- Tabella dei metadati; questa tabella è il vostro schema, spiega come funziona la vostra tabella di dati, le relative regole e, dove possibile, corrispondenza tra i vostri campi di metadata con gli schemi esistenti (Lezioni [5](https://laurentfintoni.github.io/dh-ravenna-26-27/lessons/05/20261119-metadata.html), [7](https://laurentfintoni.github.io/dh-ravenna-26-27/lessons/07/20261126-lod.html), [8](https://laurentfintoni.github.io/dh-ravenna-26-27/lessons/08/20261127-workshop02.html))
- Tabella di dati; questa tabella è il vostro database per il percorso scelto, viene creata secondo il vostro modello, e quindi include i metadati che avete creato; viene puoi combinata con la tabella/requisiti del template scelto per la sua versione finale (Lezioni [6](https://laurentfintoni.github.io/dh-ravenna-26-27/lessons/06/20261123-modelling.html), [8](https://laurentfintoni.github.io/dh-ravenna-26-27/lessons/08/20261127-workshop02.html));
- Collegamento ad almeno una authority source come Wikidata, VIAF, AAT ecc. (Lezioni [7](https://laurentfintoni.github.io/dh-ravenna-26-27/lessons/07/20261126-lod.html), [8](https://laurentfintoni.github.io/dh-ravenna-26-27/lessons/08/20261127-workshop02.html))
- Licenza, panoramica dei diritti e mini piano di gestione dei dati ([Lezione 09](https://laurentfintoni.github.io/dh-ravenna-26-27/lessons/09/20261130-planning.html))
- File README, documentazione (worklog), GenAI doc (Lezioni [3](https://laurentfintoni.github.io/dh-ravenna-26-27/lessons/03/20261113-workshop01.html), [4](https://laurentfintoni.github.io/dh-ravenna-26-27/lessons/04/20261116-search-lit.html), [14]((https://laurentfintoni.github.io/dh-ravenna-26-27/lessons/14/20261214-open-science.html)))
- DOI Zenodo (Lezione [14]((https://laurentfintoni.github.io/dh-ravenna-26-27/lessons/14/20261214-open-science.html)))

Tutti saranno valutati in base a questi requisiti, che costituiscono il 35% del punteggio massimo ottenibile (vedete [valutazione](#7)).

## <a id="4"></a>What are the three tracks for the prototype? 

Ogni prototipo può avvalersi di uno dei tre percorsi disponibili, che rappresentano diversi approcci alla gestione e alla presentazione digitale dei dati relativi al patrimonio culturale. 

### Map (visualisation)

Ciò comporta la presentazione di dati dal punto di vista spaziale, rivelando informazioni contenute nei dati visivamente tramite una storia (immagini, location data) e utilizzando un sistema cartografico basato su Leaflet (Allmaps opzionale per mappe storiche). 

➡️ [Mapping template](https://github.com/laurentfintoni/dh-ravenna-map-template)

### Collection (documenting)

Ciò comporta la creazione di una raccolta di oggeti (libri, lettere, opera d'arte, ecc.) organizzati secondo una logica specifica (domanda di ricerca) e la loro presentazione tramite un sistema di raccolta digitale usando CollectionBuilder (mostra digitale).

➡️ [Collection template (CollectionBuilder)](https://github.com/CollectionBuilder/collectionbuilder-gh)

### Text (analysis)

Ciò comporta la creazione di un piccolo corpus di testi su cui effettuare alcune analisi di base, utilizzando Voyant per creare visualizzazioni che evidenziano i pattern presenti nel testo, e presentare i risultati in un breve saggio o tramite visualizzazione narrativa.

➡️ [Text analysis template](https://github.com/laurentfintoni/dh-ravenna-text-template)

Ogni percorso prevede una serie di strumenti comuni. Tutti gli strumenti e le competenze necessari per ciascun percorso saranno illustrati durante il corso e ci sarà una sessione dedicata a ciascun percorso nelle lezioni [10](https://laurentfintoni.github.io/dh-ravenna-26-27/lessons/10/20261203-text.html) (text), [11](https://laurentfintoni.github.io/dh-ravenna-26-27/lessons/11/20261204-maps.html) (map) e [12](https://laurentfintoni.github.io/dh-ravenna-26-27/lessons/12/20261210-collections.html) (collection).

## <a id="5"></a>What are the data sources for the prototype? 

Siete voi a scegliere i dati da usare. Per aiutarvi, ecco un elenco di fonti che potete consultare o da cui potete partire; tutte offrono diversi tipi di oggetti digitalizzati, tra cui mappe, testi e immagini.

| Fonte | Paese |
| --- | --- |
| [Europeana](https://www.europeana.eu/it) | EU |
| [Library of Congress](https://www.loc.gov/free-to-use/) | US |
| [Leiden University](https://www.library.universiteitleiden.nl/special-collections/collections) | NL |
| [AMS Historica](https://historica.unibo.it/home) | IT |
| [National Gallery of Art](https://www.nga.gov/artworks/free-images-and-open-access) | US |
| [Internet Culturale](https://www.internetculturale.it/) | IT |
| [Catalogo Generale dei Beni Culturali](https://catalogo.beniculturali.it/) | IT |
| [Alphabetica](https://alphabetica.it/web/alphabetica) | IT |
| [Imago](https://imago.regione.emilia-romagna.it/opac/.do) | IT |
| [Wikimedia Commons](https://commons.wikimedia.org/wiki/Main_Page) | – |
| [Internet Archive](https://archive.org) | – |

## <a id="6"></a>GenAI/LLM guidelines 

L’uso dell’IA generativa e dei modelli di linguaggio di grandi dimensioni (LLM) – con cui si intendono agenti, chatbot e altre interfacce in cui è possibile utilizzare prompt testuali per generare un output – è consentito durante il corso a scopo di supporto didattico, in base alle [Linee guida Unibo](https://www.unibo.it/en/university/statute-standards-strategies-and-reports/artificial-intelligence) (qua il [PDF](https://www.unibo.it/it/allegati/policy-per-un-uso-etico-e-responsabile-dell2019intelligenza-artificiale-generativa-nelle-attivita-di-didattica-e-ricerca/@@download/file/Policy-Generative-AI.pdf)) ad es. supporto alla ricerca, sintesi di informazioni, ecc..

L’utilizzo della GenAI/LLM per la creazione del progetto è consentito, ma è soggetto ad alcune specifiche. 

Non è consentito l'utilizzo di GenAI/LLM durante l'esame orale!

### Tipi di uso

La norma di Unibo opera una chiara distinzione tra uso sostanziale e non sostanziale.  

Il progetto segue una logica simile. 

💡 Uso non sostanziale è quello didattico più generico (traduzione, sintesi di informazioni, assistenza nella ricerca di informazione), ed è consentito e non richiede niente da parte vostra. Può anche essere parte del lavoro per qualcuno che dichiara di non aver utilizzato GenAI per il progetto.  

💡 Uso sostanzile include la **creazione di parte del progetto**, quindi generare un output (testo, immagine, documento, codice, analisi, ecc.). Include anche la generazione, l’analisi o la trasformazione di codice, dati, o metadati usando un LLM (quindi uso di OpenRefine per trasformare dati non è incluso!).  

**In caso di dubbi, non esitate a chiedermi.**

### Non uso 

Al contrario, è incoraggiato il non utilizzo di GenAI/LLM per il progetto, e i pro e i contro di entrambi gli approcci sono stati illustrati durante le lezioni [3](https://laurentfintoni.github.io/dh-ravenna-26-27/lessons/03/20261113-workshop01.html) e [4](https://laurentfintoni.github.io/dh-ravenna-26-27/lessons/04/20261116-search-lit.html). 

Il non uso può includere uso non sostanziale come descritto sopra. 

### Gruppi 

Se lavorate in gruppo, qualunque opzione scegliate dovrà essere adottata da tutto il gruppo.

### Conseguenze di uso o non uso

L’utilizzo sostanziale di GenAI/LLM può farvi guadagnare fino a un punto in più nel voto finale (ad esempio, un 25 diventa un 26). Il non utilizzo invece fino a due punti in più nel voto finale. Entrambe le opzioni devono seguire le linee guida riportate in questo documento. I bonus points non sono garantiti, dipende comunque dell'approcio e riflessione critica su uso/non-uso. 

La prova del non utilizzo si baserà su un sistema di fiducia: non userò alcun strumento o simili per determinare se non avete utilizzato l’IA, né esaminerò troppo a fondo il lavoro alla ricerca di “prove”. Se volete mentire per ottenere due potenziali punti in più, la scelta spetta interamente a voi e alla vostra coscienza. Lo scopo di tutto ciò è che non voglio che vi sentiate costretti a utilizzare strumenti di GenAI e quindi desidero offrirvi un’opzione semplice, basata sulla fiducia, che possa aiutarvi a ottenere più punti, poiché il non utilizzo richiederà più impegno.

Qualsiasi la vostra scelta deve essere inclusa in breve nel README (lezione [14](https://laurentfintoni.github.io/dh-ravenna-26-27/lessons/14/20261214-open-science.html)).

### Requisiti per uso sostanziale

Se decidete di utilizzare GenAI / LLM per il progetto, quindi soto uso sostanziale, dovete:
- Documentarne l’utilizzo e includere tale documentazione in un file Markdown come parte della consegna finale. Questo file dovrebbe includere le seguenti informazioni:
    - quale modello è stato utilizzato; 
    - a quale scopo;
    - cos'era il prompt; 
    - come è stato valutato e utilizzato il risultato (questo è molto importante per generazione di output creativi come immagine o testo). 

Esempio di questa documentazione in lezione [14](https://laurentfintoni.github.io/dh-ravenna-26-27/lessons/14/20261214-open-science.html). 

## Presentation and grading

L'esame sara fatto in modo orale e consisterà in presentare il prototipo e in una discussione sulla sua realizzazione, sul suo funzionamento, sulle scelte effettuate, ecc... (vedete [Oral exam details](#2)).

Durante l'esame orale verranno valutati sia il contributo del gruppo che quello individuale di ciascun membro, nonché la comprensione del lavoro, secondo la seguente ripartizione:

- [Requisiti del prototipo](#3) (comuni a tutti i percorsi): 35% (gruppo)
- Scelta del percorso e risultato finale: 25% (gruppo)
- Contributo individuale: 40% (individuale)

Per coloro che presentano da soli, le percentuali rimangono invariate ma, ovviamente, la valutazione avverrà a livello individuale.

Sulla base del punteggio, verranno erogate le seguenti valutazioni:

<=50% (voto insufficiente): notevoli lacune nella metodologia, nell’approccio, negli strumenti utilizzati e nella documentazione, oppure una mancanza di comprensione dei contenuti teorici e pratici trattati durante il corso.

51–70% (sufficiente): alcune lacune nella metodologia, nell’approccio e negli strumenti utilizzati, un certo impegno nel pensiero critico, insieme a una preparazione accettabile in almeno un aspetto del progetto (punteggio compreso tra 18 e 22/30);

71–90% (buono): buona comprensione della metodologia, dell’approccio e degli strumenti utilizzati, impegno nel pensiero critico, insieme a una preparazione adeguata in più di un aspetto del progetto e all’uso di base delle capacità di pensiero critico (punteggio compreso tra 23 e 27/30);

91–100% (eccellente): ottima comprensione della metodologia, dell’approccio e degli strumenti utilizzati, notevole impegno nel pensiero critico, insieme a un’eccellente preparazione in più di un aspetto del progetto (punteggio compreso tra 28 e 30/30).



