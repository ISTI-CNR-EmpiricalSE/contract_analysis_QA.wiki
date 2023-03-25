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
b) Mappare ogni token in un numero intero
c)Aggiunta di ulteriori input che possono essere utili per il modello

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
b) Calcolo del passaggio in avanti del modello sui tensori di ingresso.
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


Riferimenti-> esempi pratici

- https://huggingface.co/docs/transformers/quicktour




