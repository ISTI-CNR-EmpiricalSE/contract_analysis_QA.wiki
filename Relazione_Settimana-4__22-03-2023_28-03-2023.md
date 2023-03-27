Introduzione:
Hugging Face è una società che crea software open source per l'elaborazione del linguaggio naturale (NLP).
Ha sviluppato una serie di strumenti e librerie NLP, tra cui la libreria Transformers, che è costruita su PyTorch.
L'idea alla base di Hugging Face è quella di facilitare gli sviluppatori nell'utilizzare modelli di machine learning nelle proprie applicazioni, senza richiedere una profonda comprensione della matematica e degli algoritmi sottostanti.
Hugging Face raggiunge questo obiettivo fornendo modelli pre-allenati per una varietà di attività NLP, insieme ad API facili da usare (datasets, tokenizzatori e pipeline) che consentono agli sviluppatori di perfezionare questi modelli sui propri set di dati, o anche addestrare i propri modelli da zero utilizzando la stessa architettura sottostante.

Libreria Transformer:
Il Transformer è una architettura deep learning per l’elaborazione del linguaggio naturale (NLP), è basato su un’architettura encoder-decoder, dove l'encoder elabora la sequenza di input e il decoder genera la sequenza di output. A differenza dei precedenti modelli NLP, come le reti neurali ricorrenti (RNN) e le reti neurali convoluzionali (CNN), il Transformer non utilizza l'elaborazione sequenziale e può elaborare l'intera sequenza di input in parallelo.
L'architettura del Transformer utilizza meccanismi di self-attention, che consentono al modello di pesare l'importanza di diverse parti della sequenza di ingresso durante la generazione della sequenza di uscita. Ciò consente al modello di acquisire dipendenze a lungo raggio tra diverse parti della sequenza di input, il che è particolarmente utile per attività come la traduzione automatica e il language modeling.
Questi modelli pre-allenati, inclusi modelli come BERT, GPT-2 e Roberta, possono essere perfezionati per specifici compiti NLP, come sentiment analysis, Question Answering e Named Entity Recognition. Questi modelli sono stati pre-allenati su grandi quantità di dati di testo e possono essere ottimizzati per specifiche attività di NLP utilizzando tecniche di apprendimento supervisionate.

Infatti, tutti i modelli Transformer (GPT, BERT, BART, T5, ecc.) sono stati addestrati come modelli linguistici (language models). Ciò significa che sono stati addestrati su grandi quantità di testo grezzo in stile auto-supervisionato (self-supervising). L’apprendimento auto-supervisionato è un tipo di apprendimento il cui target viene computato direttamente dagli input del modello. Ciò significa che non è richiesto alcun intervento umano per etichettare i dati.

Un modello di questo tipo sviluppa una comprensione statistica della lingua alla quale è stato addestrato, ma non è molto utile in compiti pratici e precisi. Per questa ragione, il modello pre-addestrato generale viene in seguito sottoposto a un processo detto transfer learning. Durante questo processo, il modello viene affinato per un determinato compito in maniera supervisionata (ossia utilizzando etichette generate da umani).

Funzione pipeline ():

API di alto livello nella Transformer Library che combina tokenizzazione e modellazione in un singolo oggetto che può essere utilizzato per una specifica attività NLP. Le pipeline sono progettate per rendere facile l'uso di modelli pre-allenati per attività comuni di NLP. Quando una pipeline viene inizializzata, carica il tokenizer e il modello appropriati, quindi li applica al testo di input per generare l'output desiderato.

In dettaglio:

La funzione raggruppa i seguenti steps:

1) Pre-processing: il testo di input viene preprocessato utilizzando il tokenizzatore associato al modello specificato. Ciò comporta tipicamente la tokenizzazione, l'aggiunta di token speciali e il troncamento o il riempimento della sequenza di input su una lunghezza fissa, possibile selezionare il proprio tokenizzatore. 

Siccome i modelli Transformer non possono elaborare direttamente il testo, la prima fase della nostra pipeline consiste nel convertire gli input testuali in numeri che il modello possa interpretare. Per fare ciò, utilizziamo un tokenizer, che sarà responsabile di:

a) Suddivisione dell’input in parole, sotto-parole o simboli (come la punteggiatura) che vengono chiamati token.

b) Mappare ogni token in un numero intero.

c)Aggiunta di ulteriori input che possono essere utili per il modello.


Tutta questa preelaborazione deve essere fatta esattamente nello stesso modo in cui è stato pre-addestrato il modello, quindi dobbiamo prima scaricare queste informazioni dal [Model Hub](https://huggingface.co/models). 
Per farlo, si usa la classe AutoTokenizer e il suo metodo from_pretrained(). Utilizzando il nome del checkpoint del nostro modello, recupererà automaticamente i dati associati al tokenizer del modello e li metterà in cache (in modo che vengano scaricati solo la prima volta che si esegue il codice sottostante).

2) Model Inference: l'input pre-elaborato viene passato attraverso il modello pre-addestrato specificato, che genera una previsione o un output basato sul task.
L'output può assumere forme diverse a seconda del task, come una sequenza di etichette, una distribuzione di probabilità su classi o un testo. 
Possiamo scaricare il nostro modello pre-addestrato nello stesso modo in cui abbiamo fatto con il nostro tokenizer. 
Transformers fornisce una classe AutoModel che ha anche un metodo from_pretrained(), utile quando si vuole istanziare qualsiasi modello da un checkpoint.
La classe AutoModel e tutti i suoi derivati sono in realtà semplici involucri dell’ampia varietà di modelli disponibili nella libreria. Si tratta di un involucro intelligente, in quanto è in grado di indovinare automaticamente l’architettura del modello appropriata per il checkpoint e successivamente di istanziare un modello con questa architettura.

Tuttavia, se si conosce il tipo di modello che si vuole utilizzare, si può usare direttamente la classe che ne definisce l’architettura.

3) Post-processing: l'output del modello viene post-elaborato utilizzando una funzione di post-elaborazione specifica per l'attività. Ciò può includere attività come filtrare e classificare i risultati, generare una risposta finale o decodificare il testo generato in un linguaggio leggibile dall'uomo.


Se non è stato possibile trovare un modello o un tokenizzatore pre-allenato adatto nella libreria Transformer, potrebbe essere necessario considerare il fine - tuning di un modello pre-addestrato, l'allenamento personalizzato di un modello, la creazione di un tokenizzatore personalizzato o l'esplorazione di altre librerie NLP (e.g. SpaCy, NLTK).

Fine - Tuning:
L’affinamento (fine-tuning), è un addestramento che ha luogo dopo che il modello è stato pre-addestrato. Per poter effettuare un fine-tuning, è necessario acquisire un modello linguistico pre-addestrato e addestrarlo ulteriormente con una base dati adatta al compito in questione.

Ma perché non addestrare direttamente il task finale? Esistono alcune ragioni:

1) Il modello pre-addestrato è già addestrato su basi dati che contengono similarità con la base dati usata per il fine-tuning. Il processo di fine-tuning riesce quindi a beneficiare della conoscenza acquisita dal modello iniziale durante il pre-addestramento (ad esempio, nei problemi di NLP, il modello pre-addestrato avrà già conoscenze statistiche della lingua utilizzata nel compito).

2) Siccome il modello pre-addestrato è stato addestrato usando moltissimi dati, il fine-tuning richiede molti meno dati per ottenere buoni risultati.
Per la stessa ragione, occorrono molto meno tempo e risorse per ottenere buoni risultati.

3) L’affinamento non richiederà che una quantità limitata di dati: le conoscenze acquisite dal modello pre-addestrato sono “trasferite”.

Il fine-tuning di un modello ha quindi costi ridotti in termini di dati, finanze e impatto ambientale. Iterare su diversi schemi di fine-tuning è anche più rapido e semplice, in quanto l’addestramento è meno restrittivo di un pre-addestramento completo.

Questo processo permette anche di ottenere risultati migliori di un addestramento da zero (a meno di non essere in possesso di moltissimi dati), motivo per cui bisognerebbe sempre partire da un modello pre-addestrato (quanto possibile compatibile con il compito da eseguire) e affinarlo.

Questo è possibile grazie alla classe 'Trainer', interfaccia ad alto livello, messa a disposizione della libreria Transformer -> struttura:

- Inizializzazione:
Quando si crea un oggetto Trainer, in genere vengono forniti i seguenti argomenti:

modello: Il modello pre-addestrato che si desidera perfezionare.

args: un oggetto TrainingArguments che specifica gli iperparametri per il fine-tuning.

train_dataset: un oggetto Dataset che contiene i dati di allenamento.

data_collator: un oggetto DataCollator che raggruppa insieme i tensori di input e le etichette.

tokenizer: un oggetto Tokenizer che converte il testo in input tensor.


- Training:
Una volta inizializzato l'oggetto Trainer, chiamare il metodo train() per iniziare il processo di fine - tuning. Questo metodo si occupa dei seguenti passaggi:

a) Caricamento dei dati di allenamento e dosaggio con il data_collator.

b) Calcolo del forward pass del modello sui tensori di ingresso.

c) Calcolo della perdita tra le etichette previste e vere.

d) Calcolo dei gradienti della perdita rispetto ai parametri del modello.

e) Aggiornamento dei parametri del modello utilizzando l'ottimizzatore.

f) Salvataggio dei migliori checkpoint del modello in base alle metriche di valutazione.

Il metodo train() ripeterà questo processo per il numero specificato di epoche, e valuterà anche il modello a intervalli regolari usando il metodo evaluate().

- Valutazione:
Il metodo evaluate() calcola le prestazioni del modello su un validation set utilizzando i seguenti passaggi:
 
a) Caricamento dei dati di validazione e batching utilizzando il data_collator.

b) Calcolo del forward pass del modello sui tensori di ingresso.

c) Calcolo delle etichette predette mediante la funzione post-elaborazione.

d) Calcolo delle metriche di valutazione basate sulle etichette previste e vere.


Il metodo evaluate() restituisce un dizionario che contiene le metriche di valutazione, come l'accuratezza e il F1-score.


Modelli pre-trained per Question Answering task:

- BERT (Bidirectional Encoder Representations from Transformers): BERT è un modello linguistico pre-allenato basato su Transformers che è stato fine-tuned su varie attività di elaborazione del linguaggio naturale, tra cui il Question Answering. È noto per la sua elevata precisione ed è stato utilizzato per ottenere risultati all'avanguardia su diversi set di dati di riferimento.

https://huggingface.co/bert-large-uncased-whole-word-masking-finetuned-squad

- RoBERTa (A Robustly Optimized BERT Pretraining Approach): Roberta è un'estensione del BERT che utilizza un tempo di allenamento più lungo e più dati di allenamento per migliorare le sue prestazioni. È stato dimostrato che supera BERT in diversi compiti, tra cui il Question Answering.

https://huggingface.co/deepset/roberta-base-squad2

- ALBERT (A Lite BERT): ALBERT è una versione più piccola ed efficiente del BERT che utilizza la condivisione di parametri per ridurre l'ingombro di memoria. Nonostante le sue dimensioni ridotte, è stato dimostrato che BERT ha ottenuto risultati comparabili a diversi compiti, tra cui il Question Answering

https://huggingface.co/squirro/albert-base-v2-squad_v2

- DistilBERT (Distilled BERT): DistilBERT è una versione più piccola e veloce del BERT che utilizza un processo di distillazione per trasferire le conoscenze dal modello BERT più grande. È stato dimostrato che è in grado di ottenere prestazioni comparabili al BERT in diversi compiti, tra cui il Question Answering, pur essendo molto più veloce e più efficiente in termini di memoria.

https://huggingface.co/distilbert-base-cased-distilled-squad

La scelta del miglior modello per il Question Answering dipende da diversi fattori, tra cui la dimensione del set di dati, la complessità delle domande e le risorse computazionali disponibili. 

1) Dimensioni dataset: Se si dispone di un piccolo dataset, può essere meglio utilizzare un modello più piccolo come DistilBERT o ALBERT, in quanto sono più efficienti in memoria e richiedono meno risorse computazionali per allenarsi. Se si dispone di un set di dati più grande, si può essere in grado di utilizzare un modello più grande come BERT o Roberta, che hanno dimostrato ottenere una maggiore precisione su set di dati più grandi.

2) Se le tue domande sono relativamente semplici e dirette, un modello più piccolo come DistilBERT o ALBERT può essere sufficiente. Se le domande sono più complesse e richiedono più ragionamento e comprensione, potrebbe essere necessario un modello più ampio come BERT o Roberta.

3) Risorse computazionali: modelli più grandi come BERT e Roberta richiedono più risorse computazionali per allenarsi ed essere eseguiti rispetto a modelli più piccoli come DistilBERT e ALBERT. Se si hanno risorse computazionali limitate, potrebbe essere meglio usare un modello più piccolo.

Alcune prove con i documenti a disposizione:

Domande -> Risposta + punteggio

file caricato: ./settimana3/samples/ATLANTE_NICOLA_58188.pdf

1 - what kind of contract is this?

BERT: "a sale of a building or portion of a building" 0.114

RoBERTa: "Limited liability" 0.173

ALBERT: "lease agreement" 0.294

DistilBERT: "lease" 0.002


2 - who are the subjects of the contract?

BERT: "CORRIERE DELLO SPORT" 0.452

RoBERTa: "cadastral holders" 0.098

ALBERT: "plan and cadastral data" 0.038

DistilBERT:"appearing parties" 0.062


3 - which are the obligations of the seller?

BERT: "Updating date of mortgage certificates and dispensation from reading attachments" 0.411
RoBERTa: "obligation to integrate the invoice with the indication of the aforementioned data" 0.064
ALBERT: "obligation to integrate the invoice with the indication of the aforementioned data." 0.239
DistilBERT: "full and exclusive property and availability" 0.439

4 - which are the obligations of the buyer?

BERT: "Updating date of mortgage certificates and dispensation from reading attachments" 0.305

RoBERTa: "obligation to integrate the invoice with the indication of the aforementioned data" 0.098

ALBERT: "The buyer is hereby placed in the legal possession of what was purchased." 0.253

DistilBERT: "full and exclusive property and availability" 0.352


5 - at what cost is the property sold?

BERT: "€300,000 00" 0.349

RoBERTa: "euro 8,500,000 00" 0.159

ALBERT: "euro 8,500," 0.645

DistilBERT: "VAT; - that the property sold here has an instrumental use" 0.000


6 - where the contract is been written?

BERT: "typewritten by a trusted person and completed in my hand" 0.172

RoBERTa: "Milan 2" 0.008

ALBERT: "in my hand on ten pages" 0.127

DistilBERT: "Notary Erba" 0.952


7 - where the mortgage inspection is been written?

BERT: "Provincial Office of MILAN" 0.475

RoBERTa:"Provincial Office of MILAN" 0.005

ALBERT: "real estate registers" 0.009 

DistilBERT: "Milan II" 0.376 


8 - who is the notary?

BERT: "dr. Nicholas ATLAS" 0.929

RoBERTa: "dr. Nicholas ATLAS" 0.464

ALBERT: "dr. Nicholas ATLAS" 0.902

DistilBERT: "dr. Nicholas ATLAS" 0.743




file caricato: ./settimana3/samples/BARASSI_LUCA_17475.pdf

1 - what kind of contract is this?

BERT: "deed" 0.138

RoBERTa: "CONSENT AND PROPERTY" 0.089

ALBERT: "CONSENT AND PROPERTY" 0.237

DistilBERT: "IT medium" 0.068


2 - who are the subjects of the contract?

BERT: "the undersigned" 0.488

RoBERTa: "CONSENT AND PROPERTY" 0.023

ALBERT: "REAL ESTATE HISTORY" 0.006

DistilBERT: "Dr. LUCA BARASSI notary resident" 0.020


3 - which are the obligations of the seller?

BERT: "CONSENT AND PROPERTY" 0.298 

RoBERTa: "pay without interest" 0.059

ALBERT: "CONSENT AND PROPERTY" 0.454

DistilBERT: "subject to registration tax" 0.112


4 - which are the obligations of the buyer?

BERT: "CONSENT AND PROPERTY" 0.514

RoBERTa: "pay without interest" 0.083

ALBERT: "CONSENT AND PROPERTY" 0.224

DistilBERT: "subject to registration tax" 0.213


5 - at what cost is the property sold?

BERT: "35,000 euros 00" 0.649

RoBERTa: "35,000 euros 00" 0.564

ALBERT: "35,000 euros 00" 0.624

DistilBERT: "35,000 euros 00" 0.374


6 - where the contract is been written?

BERT: "."  0.219

RoBERTa: "a sheet written for three pages and for part of the fourth" 0.015 

ALBERT: "cadastral maps 54 and 19 of sheet 104)" 0.000

DistilBERT: "Monza cadastre" 0.052


7 - where the mortgage inspection is been written?

BERT: "art. 22 paragraphs 1 and 3" 0.656

RoBERTa:"Provincial Office of MILAN" 0.005

ALBERT: "note no. 128148/81340." 0.016

DistilBERT: "Monza cadastre" 0.109


8 - who is the notary?

BERT: "Giuseppe Bellucci" 0.993

RoBERTa: "Lodovico Barassi" 0.857

ALBERT: "Monza Giusepp e Bellucci" 0.957

DistilBERT: "Lodovico Barassi" 0.983 



file caricato: ./settimana3/samples/ALTIERI_ALESSANDRA_10244.pdf

1 - what kind of contract is this?

BERT: "contract of the work of real estate brokers" 0.164

RoBERTa: "real estate brokers" 0.148

ALBERT: "real estate brokers."" 0.079

DistilBERT: "The deed" 0.008



2 - who are the subjects of the contract?

BERT: "Mrs. Grazia Mele" 0.090

RoBERTa: "real estate brokers" 0.010

ALBERT: "real estate brokers."" 0.173

DistilBERT: "Real Estate Registrar" 0.663


3 - which are the obligations of the seller?

BERT: "all legal obligations" 0.550

RoBERTa: "all legal obligations" 0.456

ALBERT: "all legal" 0.245

DistilBERT: "there have been no changes to the urban planning instruments"  0.090


4 - which are the obligations of the buyer?

BERT: "all legal obligations" 0.476

RoBERTa: "Expenses and taxes" 0.384

ALBERT: "all legal obligations to Mrs. Grazia Mele" 0.256

DistilBERT: "their will" 0.034


5 - at what cost is the property sold?

BERT: "12,000 euros 00" 0.905

RoBERTa: "12,000 euros 00" 0.525

ALBERT: "12,000 euros 00" 0.715

DistilBERT: "12,000 euros 00" 0.650


6 - where the contract is been written?

BERT: "Presentation date 05/31/2017" 0.063

RoBERTa: "two sheets, partly written by me, Notary" 0.000

ALBERT: "at the end and in the margin of the other sheet at 4 pm 20" 0.000

DistilBERT: "in the margin of the other sheet" 0.032


7 - where the mortgage inspection is been written?

BERT: "Provincial Directorate of ORISTANO" 0.440

RoBERTa:"Provincial Office - Territory Real Estate Advertising Service" 0.002

ALBERT: "sheet 20 cadastral map number 3856" 0.001

DistilBERT: "in the margin of the other sheet" 0.141


8 - who is the notary?

BERT: "Dr. Luigi Ianni" 0.959

RoBERTa: "Alessandra Altieri" 0.254

ALBERT: "Alessandra Altieri" 0.418

DistilBERT: "Dr. Luigi Ianni" 0.817


---------------------------------------------------------------------------------------------------------------------------------------------------------

Modelli Specifici per legal text:
- Legal-RoBERTa è considerato il modello linguistico più avanzato e accurato. È stato formato su un corpus legale ampio e diversificato e ha mostrato prestazioni impressionanti in vari compiti legali della NLP, tra cui il Question Answering.

https://huggingface.co/saibo/legal-roberta-base

Tuttavia, Legal-Roberta è un modello di grandi dimensioni che richiede una significativa potenza di calcolo per funzionare, e potrebbe non essere l'opzione migliore se si hanno risorse computazionali limitate.

- Legal-BERT è un modello più piccolo di Legal-Roberta, ma svolge ancora bene su vari compiti legali NLP, tra cui il Question Answering. Potrebbe essere un'opzione migliore se si hanno risorse limitate ma si desiderano comunque buone prestazioni.

https://huggingface.co/nlpaueb/legal-bert-base-uncased

- Legal-DistilBERT è una versione altamente compressa di Legal-BERT ed è noto per la sua velocità di inferenza veloce e bassi requisiti di memoria. Potrebbe essere l'opzione migliore se hai risorse computazionali limitate e hai bisogno di un modello veloce.

https://huggingface.co/SpectaclesLLC/distilbert-legal-chunk

Si noti che questo modello è addestrato per identificare concetti e idee legali piuttosto che risposte specifiche alle domande. Pertanto, l'output può non essere sempre una risposta diretta alla domanda, ma piuttosto un segmento rilevante di testo giuridico che contiene informazioni relative alla domanda.

In sintesi, Legal-Roberta è il modello più avanzato e accurato, ma richiede una notevole potenza di calcolo, Legal-BERT è una buona opzione se hai risorse limitate e Legal-DistilBERT è l'opzione migliore se hai bisogno di un modello veloce.

Modelli per legal text in italiano:
- https://huggingface.co/dlicari/Italian-Legal-BERT


Riferimenti ed esempi pratici:

- https://huggingface.co/docs/transformers/philosophy
- https://huggingface.co/docs/transformers/quicktour
- https://huggingface.co/docs/transformers/pipeline_tutorial
- https://huggingface.co/docs/transformers/autoclass_tutorial
- https://huggingface.co/docs/transformers/preprocessing
- https://huggingface.co/docs/transformers/training
- https://huggingface.co/course/chapter3/1?fw=pt
- https://huggingface.co/docs/transformers/fast_tokenizers
- https://huggingface.co/docs/transformers/tasks_explained
- https://huggingface.co/docs/transformers/tasks/question_answering
- https://huggingface.co/course/chapter7/7?fw=pt
- https://huggingface.co/docs/transformers/main_classes/model
- https://huggingface.co/docs/transformers/main_classes/pipelines
- https://huggingface.co/docs/transformers/main_classes/tokenizer
- https://huggingface.co/docs/transformers/main_classes/trainer



