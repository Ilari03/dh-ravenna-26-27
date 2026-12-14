---
marp: true
theme: ravenna
transition: pivot
paginate: true
---

<!-- _paginate: false -->
<!-- _footer: Image: Unsplash. <a href="https://unsplash.com/photos/abstract-flowing-shapes-with-spheres-on-blue-background-ZdJSbwXKYBs" target="_blank">Source</a>. -->

![bg right](img/photo-1776872946544-af4bd09ce21a.jpg)

# DH & Data Management per i Beni Culturali (2026/2027)

## 14. Open Science

➡️ Mail: [laurent.fintoni2@unibo.it](mailto:laurent.fintoni2@unibo.it)
➡️ ORCID: [0000-0002-8656-4602](https://orcid.org/0000-0002-8656-4602)
➡️ Sito: [laurent.fintoni2](https://www.unibo.it/sitoweb/laurent.fintoni2)

---

<!-- _footer: Image: Final Fantasy VIII logo / Square Enix. -->

![bg left contain](img/0401.png)

### C'era una volta...

I giochi di ruolo per PlayStation 1 _Final Fantasy VII_, _VIII_ e _IX_, sviluppati da _Square Enix_ (all’epoca ancora _Squaresoft_), sono considerati i capitoli della seconda epoca d'oro della storia di Final Fantasy (1997-2000).

Tuttavia, Square Enix è rimasta in silenzio per molto tempo sul motivo per cui l’ottavo capitolo della serie non sia mai stato adeguatamente adattato per PC o per le console di attuale generazione, cosa che invece è stata fatta per quasi tutti gli altri episodi della saga.

---

<!-- _footer: Image: Squall Leonheart / Yoshitaka Amano. -->

![bg right](img/0402.png)

### C'era una volta...

La risposta era semplice: i dati grezzi (immagini di sfondo, musiche, modelli 3D, ecc.) e il codice sorgente completo del gioco _non erano stati archiviati_.

Il settore dei videogiochi negli anni '90 era molto diverso da quello di oggi e i giochi venivano prodotti a intervalli più brevi e serrati.

Come accadeva spesso a quei tempi (ma anche adesso), bisognava liberare spazio continuamente per i nuovi progetti, e si prestava poca attenzione ai dati dei progetti precedenti.

---

<!-- _footer: Image: Seifer Almasy / Yoshitaka Amano. -->

![bg left](img/0403.png)

### C'era una volta...

Di conseguenza, tutti i dati del progetto di *Final Fantasy VIII* sono andati perduti.

Una nuova versione del gioco ha potuto essere pubblicata solo nel 2019, in collaborazione con altre aziende.

Sebbene oggi esistano molte versioni rimasterizzate dei giochi di _Final Fantasy_ di quell’epoca, la mancanza dei dati grezzi per vecchi videogiochi rappresenta ancora un problema per gli sviluppatori e per la comunità videoludica e anche per molte altre comunità di patrimonio culturale.

---

<!-- _class: impact -->

###### Part 1
# Open **science**
## (or why academia cares so much about sharing results)

---

<!-- _footer: UNESCO. (2021). *UNESCO Recommendation on Open Science*. https://doi.org/10.54677/MNMH8546 -->

![bg right contain](img/UNESCO-Open_science-pillars-en.png)

### Science done well

L'_Open Science_ è un insieme di movimenti e pratiche che mirano a rendere la conoscenza scientifica più trasparente, accessibile e riutilizzabile per tutti.

Tra i vari motivi a supporto abbiamo:

- Garanzia di maggiore scientificità;
- Appartenenza a tutti della conoscenza scientifica e dei suoi risultati;
- Massimizzazione della possibilità per le singole persone per citazioni, collaborazioni e finanziamenti.

---

<!-- _footer: Wuttke, U. (2018, November 19). *Introduction to Humanities Research Data Management*. Zenodo. https://doi.org/10.5281/zenodo.1491250 Image: Open Data infographic / OPUS. <a href="https://opusproject.eu/openscience-news/understanding-the-distinction-open-data-vs-available-data/" target="_blank">Source</a>. -->

![bg left contain](img/1302.png)

### Open science needs open data

Fare Open Science vuol dire creare, usare e condividere dati aperti, cioé dati liberamente disponibili per l’accesso e il (ri)utilizzo (<a href="https://laurentfintoni.github.io/dh-ravenna-26-27/lessons/07/20261126-lod.html" target="_blank">lezione 07</a>).

Idealmente, i dati non dovrebbero avere restrizioni da copyright, brevetti o altri meccanismi di controllo.

Come abbiamo visto, in realta bisogna puntare ad avere _dati aperti quanto più possibile, chiusi secondo necessità_ (<a href="https://laurentfintoni.github.io/dh-ravenna-26-27/lessons/09/20261130-planning.html" target="_blank">lezione 09</a>).

---

<!-- _footer: Wuttke, U. (2018, November 19). *Introduction to Humanities Research Data Management*. Zenodo. https://doi.org/10.5281/zenodo.1491250 Image: Open Access infographic / Wikimedia. <a href="https://commons.wikimedia.org/wiki/File:Benefitsofopenaccess_cc-by_logo.pd_eng.jpg" target="_blank">Source</a>. -->

![bg right contain](img/1303.png)

### Sharing models

Esistono diversi modelli per la condivisione dei dati in Open Science, tra cui:

* Accesso completamente aperto (tramite sistemi accessibili a tutti);
* Accesso controllato (alle persone autorizzate dopo un processo di valutazione);
* Accesso esclusivo (solo al team di ricerca coinvolto nel processo di gestione dei dati).

---

<!-- _class: impact -->

###### Part 2
# **FAIR** and **CARE**
## (or why you need data to be open but also responsible)

---

<!-- _footer: Wuttke, U. (2018, November 19). *Introduction to Humanities Research Data Management*. Zenodo. https://doi.org/10.5281/zenodo.1491250 Image: FAIR principles illustration / Scriberia. -->

![bg left contain](img/1304.png)

### The FAIR principles (in detail)

* **Reperibilità**: I (meta)dati dovrebbero essere facili da trovare sia per gli esseri umani che per i computer;
* **Accessibilità**: Un utente deve capire come è possibile accedere a dati richiesti/trovati;
* **Interoperabilità**: I dati devono poter interagire con altri dati, applicazioni o flussi di lavoro (macchine);
* **Riusabilità**: I dati dovrebbero essere ben descritti per poter essere replicati e/o combinati in contesti diversi.

---

<!-- _footer: Rocca-Serra, P., Sansone, S.-A., Gu, W., Welter, D., Abbassi Daloii, T., & Portell-Silva, L. (2022). *D2.1 FAIR Cookbook*. Zenodo. https://doi.org/10.5281/zenodo.6783564 Image: FAIR principles illustration / Scriberia. -->

![bg right contain](img/1304.png)

### Findable

Il primo passo per (ri)utilizzare i dati è trovarli.

Per essere reperibili, i dati dovrebbero essere identificati in maniera univoca e persistente (lezione 07).

I dati sono reperibili tramite i metadati e identificabili e localizzabili in maniera univoca tramite meccanismi di identificazione standard (un URI!).

Esempio: <a href="https://doi.org/10.5281/zenodo.15037686" target="_blank">10.5281/zenodo.15037686</a>

---

<!-- _footer: Rocca-Serra, P., Sansone, S.-A., Gu, W., Welter, D., Abbassi Daloii, T., & Portell-Silva, L. (2022). *D2.1 FAIR Cookbook*. Zenodo. https://doi.org/10.5281/zenodo.6783564 Image: FAIR principles illustration / Scriberia. -->

![bg left contain](img/1304.png)

### Accessible

Se il primo passo per (ri)utilizzare i dati è trovarli, il secondo è sapere come e a quali condizioni possono essere accessibili. I dati sono accessibili quando possono essere sempre recuperati online sia dalle macchine che dagli esseri umani:

- Dietro appropriata autorizzazione (se necessaria);
- Tramite un protocollo ben definito (es. HTTPS, RESTful API, ecc.).

⚠️ Se i dati non sono aperti, lo devono essere almeno i metadati.

---

<!-- _footer: Rocca-Serra, P., Sansone, S.-A., Gu, W., Welter, D., Abbassi Daloii, T., & Portell-Silva, L. (2022). *D2.1 FAIR Cookbook*. Zenodo. https://doi.org/10.5281/zenodo.6783564 Image: FAIR principles illustration / Scriberia. -->

![bg right contain](img/1304.png)

### Interoperable

I dati di solito devono essere integrati con altri dati e devono essere interoperabili con applicazioni o flussi di lavoro, e questo è possibile se:

- I (meta)dati sono azionabili dalle macchine;
- I (meta)dati utilizzano standard condivisi per formati e contenuti;

I (meta)dati devono quindi essere sintatticamente analizzabili e semanticamente comprensibili dalle macchine (lezioni 05-07).

---

<!-- _footer: Rocca-Serra, P., Sansone, S.-A., Gu, W., Welter, D., Abbassi Daloii, T., & Portell-Silva, L. (2022). *D2.1 FAIR Cookbook*. Zenodo. https://doi.org/10.5281/zenodo.6783564 Image: FAIR principles illustration / Scriberia. -->

![bg left contain](img/1304.png)

### Reusable

Ottimizzare il riutilizzo dei dati è l’obiettivo finale. I (meta)dati dovrebbero:

* Essere conformi agli altri principi FAIR;
* Essere sufficientemente descritti per poter essere compresi e (semi-)automaticamente integrati con altri dati e processi;
* Avere licenze il meno restrittive possibile;
* Fare riferimento alle loro fonti in modo da permetterne una corretta citazione.

---

<!-- _footer: Carroll, S. R., Garba, I., Figueroa-Rodríguez, O. L., Holbrook, J., Lovett, R., Materechera, S., Parsons, M., Raseroka, K., Rodriguez-Lonebear, D., Rowe, R., Sara, R., Walker, J. D., Anderson, J., & Hudson, M. (2020). The CARE Principles for Indigenous Data Governance. *Data Science Journal*, *19*(1), Article 43. https://doi.org/10.5334/dsj-2020-043 -->

### CARE

I principi FAIR traggono origine dalla ricerca accademica tradizionale e dalla scienza, e provengono dal Global North. Rappresentano (principalmente) ideali e concetti occidentali.

Ma una cosa che non fanno è discutere di cosa succede se i dati vengono condivisi contro la volontà delle persone o se vengono utilizzati in modi non previsti da chi li ha creati (o da chi sono stati presi).

Nel 2020 sono stati pubblicati i principi CARE per la governance dei dati indigeni, con l’obiettivo di offrire un equilibrio nella gestione dei dati che metta al centro **le persone e lo scopo** (non solo i dati).

I principi CARE sono stati sviluppati sulla base del lavoro già svolto dalle comunità indigene di tutto il mondo, tra cui Stati Uniti, Nuova Zelanda, Australia e il Pacifico.

L’obiettivo è essere FAIR e CARE. I principi dovrebbero funzionare insieme.

---

<!-- _footer: Carroll, S. R., Garba, I., Figueroa-Rodríguez, O. L., Holbrook, J., Lovett, R., Materechera, S., Parsons, M., Raseroka, K., Rodriguez-Lonebear, D., Rowe, R., Sara, R., Walker, J. D., Anderson, J., & Hudson, M. (2020). The CARE Principles for Indigenous Data Governance. *Data Science Journal*, *19*(1), Article 43. https://doi.org/10.5334/dsj-2020-043 Image: CARE principles. -->

![bg right contain](img/1158-10-8531-1-17-20201104.png)

### CARE Principles

* _**C**ollective benefit_:  i dati dovrebbero andare a vantaggio delle comunità da cui provengono;
* _**A**uthority to control_: le comunità decidono come vengono gestiti i dati che le riguardano;
* _**R**esponsibility_: lavorare con i dati significa coltivare rapporti rispettosi con la loro fonte (comunità);
* _**E**thics_: ridurre al minimo i danni, massimizzare i benefici, con il coinvolgimento della comunità.

---

<!-- _footer: Carroll, S. R., Garba, I., Figueroa-Rodríguez, O. L., Holbrook, J., Lovett, R., Materechera, S., Parsons, M., Raseroka, K., Rodriguez-Lonebear, D., Rowe, R., Sara, R., Walker, J. D., Anderson, J., & Hudson, M. (2020). The CARE Principles for Indigenous Data Governance. *Data Science Journal*, *19*(1), Article 43. https://doi.org/10.5334/dsj-2020-043 Image: Indigenous and Mainstream Data Principles. -->

![bg left contain](img/1158-10-8530-1-17-20201104.png)

### CARE beyond Indigenous data

Sebbene CARE sia stato creato per le popolazioni indigene, le questioni che solleva si applicano a qualsiasi tipo di dato, in particolare a quelli provenienti da persone e comunità che le riguardano.

Se mai decideste di lavorare con questo tipo di dati, vi consiglio di tenere in considerazione i principi CARE sin dall’inizio del progetto.

Ricordatevi: trattate i dati altrui come vorreste che fossero trattati i vostri!

---

![bg right](img/IMG_1644.jpg)

### FAIR and CARE in practice

Il progetto su cui sto lavorando attualmente ha ricevuto un finanziamento dall’UE per creare un flusso di lavoro volto a rendere le collezioni analogiche di storia orale (cassette) conformi ai principi FAIR.

Il problema? La privacy e il diritto d’autore. È molto difficile, se non impossibile, rendere questo tipo di collezioni veramente conformi ai principi FAIR nell’UE e in Italia.

I principi CARE ci aiutano ad affrontare il problema in modo diverso, trovando il modo di collaborare con la comunità (i discendenti) per rendere disponibili alcuni dei dati e restituirli alla comunità.

---

<!-- _class: impact -->

###### Part 3
# **Identifiers** that last
## (or why you need a DOI)

---

<!-- _footer: Image: Unsplash. <a href="https://unsplash.com/photos/abstract-flowing-shapes-with-spheres-on-blue-background-ZdJSbwXKYBs" target="_blank">Source</a>. -->

![bg left](img/photo-1682589835488-ee23d69183b0.jpg)

### What we've seen so far

Presentato nelle lezioni 05-07:

* Un identificatore deve essere unico, persistente e risolvibile (ad es. un URI);
* Le chiavi (primarie, esterne) in un database;
* Il campo `objectid` in CollectionBuilder;
* Un QID di Wikidata (`Q114775095`);
* Un numero di inventario in una collezione;
* Il mio ID ORCID sulle slides.

---

<!-- _footer: Alma Mater Studiorum – Università di Bologna. (2024). *Linee guida di Ateneo per la gestione dei dati della ricerca*. https://www.unibo.it/it/allegati/Lineeguidaricerca_v4_HR.pdf -->

![bg right contain](img/1409.png)

### What's ORCID

Persistent Identifer per l'individuo che lavora nella ricerca.

Fornisce un'identità unica a cui associare il proprio lavoro, indipendentemente dal nome.

Inoltre, è molto utile per accedere o registrarsi a servizi che lo utilizzano come sistema di autenticazione o applicativo di supporto per ulteriori funzionalità (es. Zenodo).

Consigliato se volete lavorare nel campo della ricerca.

---

<!-- _footer: Alma Mater Studiorum – Università di Bologna. (2024). *Linee guida di Ateneo per la gestione dei dati della ricerca*. https://www.unibo.it/it/allegati/Lineeguidaricerca_v4_HR.pdf -->

![bg left contain](img/1410.png)

### Digital Object Identifier

Persistent identifier per un oggetto digitale (spesso di ricerca) disponibile online.

Rende molto più facile per gli altri citare i dati, riduce il rischio di _link rot_ e consente di tracciare come la ricerca venga utilizzata e citata.

Esistono diversi servizi che consentono di generare DOI, sia manualmente che automaticamente, come ad esempio Zenodo, che utilizzerete per il progetto.

---

<!-- _footer: McMurry, J. A., et al. (2017). Identifiers for the 21st century: How to design, provision, and reuse persistent identifiers to maximize utility and impact of life science data. *PLOS Biology*, *15*(6), Article e2001414. https://doi.org/10.1371/journal.pbio.2001414 -->

![bg right contain](img/1410.png)

### Some simple rules for identifiers

- Scegliete un servizio con risoluzione web semplice e stabile: l’identificatore dovrebbe continuare a rimandare a qualcosa.
- Evitate di incorporare significati in un identificatore: nomi, date e luoghi cambiano.
- Non riassegnate né cancellate gli identificatori già creati.
- Documentate gli identificatori che emettete e utilizzate.

---

<!-- _class: impact -->

###### Part 4
# The **afterlife** of a project
## (or what happens after you're done)

---

<!-- _footer: Buddenbohm, S., De Jong, M., Minel, J. L., & Moranville, Y. (2021). Find research data repositories for the humanities: The data deposit recommendation service. *International Journal of Digital Humanities*, *1*(3), 343–362. https://doi.org/10.1007/s42803-021-00030-7 Image: DARIAH-DE repository page. -->

![bg left contain](img/1401.png)

### Archive your data

Possiamo farlo in momenti diversi: quando pubblichiamo, quando finiamo un progetto, oppure ad intervalli regolari.

Spesso dovremo selezionare i dati da archiviare, sulla base della loro utilità e di eventuali ostacoli (legali, tecnici, etici) alla loro archiviazione.

Se i dati vanno a popolare un sito istituzionale o di progetto, è comunque utile archiviarli a lungo termine in una _repository_.

---

<!-- _footer: Alma Mater Studiorum – Università di Bologna. (2024). *Linee guida di Ateneo per la gestione dei dati della ricerca*. https://www.unibo.it/it/allegati/Lineeguidaricerca_v4_HR.pdf Image: Data repositories / Scriberia. -->

![bg right contain](img/1402.png)

### What's a repository?

Una repository è un'infrastruttura in cui oggetti digitali sono archiviati per la loro preservazione e condivisione a lungo termine. Spesso usato nella ricerca.

Le repository sono progettate per essere affidabili e stabili, tramite l'utilizzo di identificatori persistenti, meccanismi di assegnazione di metadati (secondo standard internazionali) e di licenze ai dati, e la presenza di policy di preservazione stringenti (es. formati permessi).

---

<!-- _footer: Alma Mater Studiorum – Università di Bologna. (2024). *Linee guida di Ateneo per la gestione dei dati della ricerca*. https://www.unibo.it/it/allegati/Lineeguidaricerca_v4_HR.pdf -->

![bg left contain](img/1403.png)

### How to choose a repository?

Ci sono servizi di aggregazione (come <a href="https://www.re3data.org/" target="_blank">re3data</a>) per trovare i repository adatte alle necessità. Esistono repository:
* **Disciplinari**: per descrivere i dati usando metadati specifici e parlando a precise comunità (es. <a href="https://www.morphosource.org/" target="_blank">Morphosource</a>);
* **Istituzionali**: hanno servizi di supporto, validazione e curatela (es. Unibo <a href="http://amsacta.unibo.it/" target="_blank">AMS Acta</a> e <a href="https://historica.unibo.it/home" target="_blank">AMS Historica</a>);
* **Generaliste**: permettono la descrizione e l'archiviazione di dati eterogenei (es. <a href="https://zenodo.org/" target="_blank">Zenodo</a>, <a href="http://figshare.com/" target="_blank">figshare</a>).

---

<!-- _footer: Alma Mater Studiorum – Università di Bologna. (2024). *Linee guida di Ateneo per la gestione dei dati della ricerca*. https://www.unibo.it/it/allegati/Lineeguidaricerca_v4_HR.pdf -->

![bg right contain](img/1404.png)

### Choosing access levels

Quando si utilizza un repository, è necessario scegliere un livello di accesso per i propri dati:

* **Aperto**: i dati sono apertamente accessibile a chiunque le vuole utilizzare;
* **Ristretto**: i dati sono disponibile previa autorizzazione o criteria da parte di chi le ha depositato;
* **Embargo**: i dati sono non disponibile per un tempo limitato, al termine del quale diventano aperti.

---

<!-- _footer: Alma Mater Studiorum – Università di Bologna. (2024). *Linee guida di Ateneo per la gestione dei dati della ricerca*. https://www.unibo.it/it/allegati/Lineeguidaricerca_v4_HR.pdf -->

![bg left contain](img/1408.png)

### Repositories and FAIRness

Usare una repository è un elemento fondamentale del concetto di _FAIRness_.

Ogni dataset depositato è accompagnato da metadati, tra cui un identificativo persistente e una licenza (**reperibilità**, **accessibilità**, e **riusabilità**).

I dataset devono essere in formati standard e aperti (**accessibilità**, e **riusabilità**) e sono descritti, dove possibile, usando vocabolari e schemi di metadati standard (**interoperabilità**).

---

<!-- _footer: 1/ The Endings Project. (2023). *Endings Principles for Digital Longevity* (Version 2.2.1). https://endings.uvic.ca/principles.html 2/ Wikle, O. M., & Williamson, E. P. (2025). Static Web Methodology as a Sustainable Approach to Digital Humanities Projects. *Code4Lib Journal*, (60). https://journal.code4lib.org/articles/18372 Image: Unsplash. <a href="https://unsplash.com/photos/abstract-flowing-shapes-with-spheres-on-blue-background-ZdJSbwXKYBs" target="_blank">Source</a>. -->

![bg right](img/photo-1774888441452-2535ef647981.jpg)

### Static objects last longer

La ricerca è legata ai finanziamenti. Per prepararsi alla fine di questi è necessario disporre di una buona documentazione (come un DMP) e di un oggetto (come un sito web o un’app) in grado di sopravvivere autonomamente, senza dipendere da altri elementi (software, database, ecc.).

Come abbiamo visto nella <a href="https://laurentfintoni.github.io/dh-ravenna-26-27/lessons/12/20261210-collections.html" target="_blank">lezione 12</a>, i siti statici si prestano bene a questo scopo, poiché utilizzano database semplice e non fanno eccessivo affidamento su dipendenze esterne.

---

<!-- _footer: Image: Unsplash. <a href="https://unsplash.com/photos/abstract-flowing-shapes-with-spheres-on-blue-background-ZdJSbwXKYBs" target="_blank">Source</a>. -->

![bg left](img/photo-1753024678503-681c1259c71e.jpg)

### Dependencies

È difficile eliminare ogni forma di dipendenza da un oggetto digitale. Nel caso del vostro progetto:

- Voyant per l’analisi del testo;
- OpenStreetMap per la mappa;
- Software open source per CollectionBuilder;
- GitHub per l’hosting.

Quando lavorate a un progetto digitale o basato sui dati, riflettete su quali dipendenze vi servono davvero. Ove possibile, utilizzate soluzioni open source.

---

<!-- _footer: GitHub. (n.d.). *Referencing and citing content*. GitHub Docs. https://docs.github.com/en/repositories/archiving-a-github-repository/referencing-and-citing-content Image: Unsplash. <a href="https://unsplash.com/photos/abstract-flowing-shapes-with-spheres-on-blue-background-ZdJSbwXKYBs" target="_blank">Source</a>. -->

![bg right](img/photo-1753024678653-e9dd0452eb14.jpg)

### A website is not an archive

GitHub Pages mantiene il vostro sito online finché il servizio è attivo. Ma questa non è conservazione.

Un repository può conservare una **copia del oggetto**.

Ogni copia conserva tutti gli elementi del oggetto (dati, metadati, file, codice) in modo che possa essere riutilizzato. Non conserva il sistema che fa funzionare l’oggetto pero. I siti web, o i software, hanno sempre bisogno di un’infrastruttura su cui funzionare.

---

<!-- _class: impact -->

###### Part 5
# **Prototype** deposit & documentation
## (or what does this all mean for you)

---

![bg left contain](img/readme.jpg)

### The README file

Come già visto, un file README spiega un progetto, fornendo informazioni necessarie a contestualizzare e comprendere i contenuti e i risultati.

Si tratta di uno strumento molto semplice ed efficace per comunicare il proprio progetto (o i dati) ad altre persone.

Solitamente, è il primo file che viene creato su GitHub, ed è uno dei file da aggiornare nel corso del tempo man mano che il progetto si evolve.

💡 È la forma più semplice di documentazione.

---

![bg right contain](img/readme.jpg)

### Your README file

Il vostro repository GitHub include di default un file README, che funge dal template scelto. È necessario modificarlo e sostituire il contenuto per quello del progetto.

Dovrebbe includere quanto segue:
- Descrizione del progetto;
- Fonti dei dati del progetto;
- Strumenti e metodi utilizzati;
- Persone coinvolte (il team);
- Panoramica delle licenze e dei diritti relativi a tutti gli elementi del progetto (dati, metadati, software, fonti).

---

### Here's a simple Markdown template

```
# Nome del progetto
## Descrizione
Il cosa, perché e come del progetto. Qual'è la domanda di ricerca? 
Per qual motivo è stato scelto il template? 
## Fonti
Citazione e link alle fonti dei dati utilizzati.
## Metodi e strumenti
Metodologie e/o strumenti utilizzati. Cosa abbiamo imparato?
## Credits
Contatti di tutte le persone coinvolte con relativi ruoli.
## Licenza e Diritti
Riepilogo delle licenze e diritti per dati, metadati, 
software, e fonti.
```

---

### Your README file again

In addition you also need to include the following in your README:

```
## DOI
Il DOI del vostro Zenodo record.
## GenAI Disclosure
Riepilogo del uso o non uso della GenAI nel progetto con link 
alla documentazione se necessario (per uso). 
```

💡 Ricordatevi che il vostro README è un file Markdown che si trova nel repository GitHub e non sul sito web. È destinato a chi consulta i dati o il software. Potete riutilizzare il contenuto, ad esempio, per un deposito su Zenodo, in modo che le informazioni siano le stesse ovunque.

---

### GenAI documentation

Come già indicato nella <a href="https://laurentfintoni.github.io/dh-ravenna-26-27/lessons/03/20261113-workshop01.html" target="_blank">lezione 03</a>, se utilizzate GenAI / LLM per generare parte del progetto, dovete documentarlo. Cosa comprende questo requisito? **La generazione di un output (testo, immagine, documento, codice, analisi, ecc.) e/o la generazione, l’analisi o la trasformazione di codice, dati o metadati**.

La documentazione dovrebbe essere un semplice file Markdown su GitHub che includa:
- quale modello è stato utilizzato? (es. Claude Opus 5.5)
- a quale scopo? (ad es. modificare il codice del template)
- qual era il prompt? (idealmente riportato alla lettera)
- come è stato valutato e utilizzato il risultato? Questo è molto importante per la generazione di output creativi come immagini o testi.

⚠️ Se non utilizzate GenAI in questo modo, è sufficiente indicarlo nella sezione GenAI Disclosure del file README. Uso non sostanziale (aiuto didattico) non deve essere documentato. Tutto spiegato nelle linee guida per l'esame.

---

### GenAI documentation example

```
# GenAI documentation
## Code extension 
- Model used was Claude Opus 5.
- Used to change the default design of the prototype.
- "Add code to the CollectionBuilder template to make the design 
similar to this other website". 
- I checked the results and made some more changes with the LLM
until I was happy with it. I checked that everything still works
after it and added it to the code in the repository. 
```

Questo è un esempio semplice di come fare la documentazione per uso GenAI. 

---

![bg left contain](img/1419.png)

###  Zenodo

[Zenodo](https://zenodo.org/) è una _repository_ generalista per l'archiviazione e condivisione a lungo termine dei dati di ricerca.

✅ Sicuro, affidabile, rende i dati citabili, permette caricamenti immediati, permette più tipi di condivisione e accesso, permette il versionamento, ed è integrato con GitHub.

❌ Non viene moderato, non si specializza su nessun tipo di dato in particolare.

Per il vostro progetto è una soluzione più che valida.

---

<!-- _footer: 1/ GitHub. (n.d.). *Referencing and citing content*. GitHub Docs. https://docs.github.com/en/repositories/archiving-a-github-repository/referencing-and-citing-content 2/ Zenodo. (n.d.). *Zenodo Help: GitHub/GitLab and Software; Manage records; Manage versions*. https://help.zenodo.org/docs/ -->

![bg right contain](img/1419.png)

### From GitHub to Zenodo

Per ottenere un DOI per il vostro progetto basta collegare GitHub a Zenodo!

✅ Il processo è automatizzato.

⚠️ Il repository deve essere pubblico.

⚠️ Gruppi: è il proprietario a occuparsene, gli altri membri vengono inclusi come autori.

🤔 Oggi facciamo pratica con la <a href="https://sandbox.zenodo.org" target="_blank">Zenodo Sandbox</a> (spazio demo).

---

### How does it all fit together?

Tutto ciò che avete visto per il progetto:

- **domanda di ricerca** (Lezione 02) ➡️ nella pagina About;
- **fonti dei dati** (Lezione 04) ➡️ vostri oggetti;
- **metadati, modello, autorità, pulizia** (Lezioni 05–08) ➡️ la tabella di metadati (schema), diagramma E/R, tabella dei dati (pulita, con collegamento a almeno un autorità);
- **DMP e diritti** (Lezione 09) ➡️ mini DMP, una panoramica delle licenze e dei diritti relativi ai dati nel README;
- **documentazione** (Lezioni 03, 04, 14): un worklog, un file README e una dichiarazione GenAI (opzionale);
- **prototipo** (Lezioni 10–13) ➡️ il vostro sito usando template, con la vostra storia;
- **condivisione** (Lezione 14) ➡️ README, DOI.

---

<!-- _paginate: false -->

![bg left](img/photo-1776872946544-af4bd09ce21a.jpg)

# DH & Data Management per i Beni Culturali (2026/2027)

## 14. Open Science ✅

### Thank you 🙏🏻
