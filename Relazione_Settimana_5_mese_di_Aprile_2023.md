RELAZIONE MESE DI APRILE 01/04 – 25/04
-	TERMINE IMPLEMENTAZIONE WEBAPP (NO CSS) -> cartella /settimana_3/
Rispetto alla precedente versione sono state aggiunte le seguenti funzionalità (breve elenco):
o	Aggiunta tabella NER (e relativo seriali) per gestire le varie entità da ricercare nel testo e tabella Config per gestire le configurazioni create dagli utenti
o	Creazione file JSON per memorizzare la configurazione di base (sia per lingua italiana che inglese) -> configurazione composta dalle entità predefinite della libreria Spacy e utilizzo di quest’ultima per ricercarle nel testo estratto
o	Funzione per gestire la richiesta POST all’ API per caricare la configurazione (l’ultima utilizzata per analizzare il testo o quella di base se primo upload del documento)
o	Funzione per poter cambiare la configurazione utilizzata per evidenziare il testo
o	Aggiunta funzione Filter -> ricerca nel testo le entità che si vogliono evidenziare e restituisce il risultato ottenuto
o	Inserita text-area per poter fare una domanda sul testo e ricevere la risposta evidenziata in quest’ultimo (qui utilizzo libreria Transformers)
o	Possibilità di salvare la domanda e il risultato all’interno di una configurazione scelta dall’utente (possibilità di crearne anche una nuova)
o	Possibilità di cancellare una domanda precedentemente salvata da una configurazione scelta
Di seguito una descrizione della componente Vue per la parte di front-end (template e funzioni impiegate):
Questa componente consente all'utente di caricare un file ed estrarne il testo. La componente comprende un modulo per caricare il file, un elemento di selezione per scegliere la lingua e una sezione per visualizzare il testo estratto. L'utente può modificare il testo estratto, evidenziare entità e associare domande alle entità con inclusa la possibilità di salvarle o cancellarle.
Template:
-	Un modulo per il caricamento del file, comprendente un elemento di input per la selezione del file, un elemento select per la scelta della lingua e un pulsante per il caricamento del file.
-	Una sezione per la visualizzazione del testo estratto, comprendente una textarea per la visualizzazione in sola lettura del testo, una textarea per la visualizzazione modificabile del testo, un div per la visualizzazione del testo evidenziato con i colori delle entità, un pulsante per ripristinare il testo evidenziato e una serie di caselle di colore che rappresentano ciascuna entità con il relativo testo associato
-	Una sezione per la modifica del testo estratto, comprendente un pulsante per l'abilitazione della modifica e una coppia di pulsanti per il salvataggio o l'annullamento della modifica.
-	una sezione per la modifica della configurazione, comprendente un elemento di selezione per scegliere la configurazione e un pulsante per modificarla
-	una sezione per la visualizzazione delle entità e delle domande ad esse associate, comprendente una tabella con le entità e le loro domande e i pulsanti per la selezione, la cancellazione e l'associazione delle domande alle entità
-	un modale per l'aggiunta di domande, che include un input di testo per la domanda e pulsanti per aggiungere o cancellare la domanda.

Metodi:
-	UploadFile: una funzione JavaScript che carica un file ed esegue alcune operazioni aggiuntive in base al tipo di file e alla lingua selezionati.
La funzione crea innanzitutto un nuovo oggetto FormData e vi aggiunge l'oggetto file e la proprietà language. Quindi controlla il tipo di file per determinare l'endpoint API da chiamare ed effettua una richiesta POST all'endpoint appropriato utilizzando la libreria Axios.
Se la lingua è l'italiano, la funzione imposta il testo e il file TXT nella versione italiana restituita dall'API, altrimenti li imposta nella versione inglese. Inoltre, imposta la proprietà file_uploaded sul titolo del file caricato.
In caso di errore, registra l'errore nella console e mostra un avviso con il messaggio di errore.
La funzione effettua quindi un'altra richiesta POST all'endpoint API get-config per recuperare le configurazioni disponibili in base alla lingua selezionata e imposta l'elenco corrispondente di configurazioni disponibili.

-	UpdateText (): Si tratta di una funzione JavaScript che utilizza la libreria Axios per effettuare una richiesta POST a un endpoint API situato a "http://localhost:8000/api/update-text/" con i seguenti dati:

o	"text_toEdit": il testo da modificare.
o	"file_da_modificare": il nome del file che contiene il testo da modificare.
o	"file_source": il nome del file di origine da cui è stato ottenuto il testo originale.
o	"lingua": la lingua del testo.
Se la richiesta ha esito positivo, la funzione aggiorna le variabili del testo e del file e disattiva la modalità di modifica. In caso di errore, la funzione registra l'errore nella console e visualizza un avviso con il messaggio di errore.

-	loadCnf (): È una funzione JavaScript che carica un file di configurazione per un modello NER utilizzando la libreria Axios per inviare una richiesta POST a un endpoint API specificato. 
La richiesta POST include diversi parametri che vengono passati come oggetto:
o	`file_txt_path`: Il percorso del file di testo che verrà analizzato.
o	`lingua`: La lingua del testo da analizzare.
o	 `testo`: Il testo effettivo da analizzare.
o	 `f_up`: Il file sorgente da cui è stato ottenuto il testo originale.

Se la richiesta POST ha successo, la funzione aggiorna alcune variabili con i dati della risposta. In particolare, analizza le stringhe JSON restituite in `jsonner_str`, `jsonNER` e `entity_model_current` e le memorizza rispettivamente nelle proprietà `dictionaryObj`, `file_config` e `model_entity` di `this`. Inoltre, imposta la proprietà `loaded` di `this` a `true`.
Se la richiesta POST fallisce, la funzione registra l'errore nella console e mostra un avviso con il messaggio di errore.

-	Filter(): Questa funzione utilizza la libreria Axios per inviare una richiesta POST a un endpoint API all'indirizzo "http://localhost:8000/api/filter/" con i seguenti dati:
o	file_txt_path: Una stringa che rappresenta il percorso del file di testo da analizzare.
o	lingua: Una stringa che rappresenta la lingua del testo.
o	testo: Una stringa che rappresenta il testo da analizzare.
o	selectedEn: Un array di stringhe che rappresenta l'insieme di entità da filtrare.
Se la richiesta ha successo, la funzione aggiorna le variabili high_text, colors e high_entities con i dati della risposta e imposta la variabile question su null. In caso di errore, la funzione registra l'errore nella console e mostra un avviso con il messaggio di errore.

-	Question_answering (): Questo codice definisce una funzione chiamata question_answering() che esegue la risposta a una domanda su un testo dato. La funzione utilizza la libreria Axios per inviare una richiesta POST a un endpoint API specificato con i dati necessari per la risposta alle domande.
Se la lingua è l'italiano e non è stato scelto alcun modello, la funzione utilizza per default il modello "anakin87/electra-italian-xxl-cased-squad-it". Altrimenti, se non è stato scelto alcun modello, viene utilizzato il modello "deepset/roberta-base-squad2".
Se la richiesta all'endpoint API ha esito positivo, la funzione aggiorna alcune variabili con i dati della risposta, come la risposta alla domanda, il testo evidenziato e le entità rilevate nel testo. Se c'è un errore, la funzione lo registra nella console e visualizza un avviso con il messaggio di errore.

-	saveQuestion (): Si tratta di una funzione JavaScript che salva una coppia di domande e risposte in un endpoint API di backend. La funzione utilizza la libreria axios per effettuare richieste HTTP. Accoglie diversi parametri, tra cui il nome dell'entità, il modello utilizzato per la risposta alle domande, la domanda, la risposta, il percorso del file di testo da analizzare, la lingua del file di testo, il nome della configurazione da modificare, un booleano che indica se si sta creando una nuova configurazione, il nome della nuova configurazione da creare e il file di configurazione utilizzato.
La funzione invia prima una richiesta POST all'endpoint dell'API per salvare la domanda e la risposta. Se la risposta indica un errore, viene visualizzato un avviso. Altrimenti, la funzione aggiorna diverse variabili di stato e recupera la configurazione aggiornata e le configurazioni disponibili inviando richieste POST ad altri endpoint API. La configurazione recuperata viene analizzata come oggetto JSON e memorizzata nella variabile dictionaryObj. La funzione memorizza anche il file di configurazione e imposta il flag loaded su true. Le configurazioni disponibili sono memorizzate nelle variabili available_configs_it e available_configs_en, a seconda del parametro della lingua. Se si verifica un errore in una di queste richieste, viene visualizzato un avviso con il messaggio di errore.

-	changeConfig (): Si tratta di una funzione JavaScript che invia una serie di richieste HTTP POST a un endpoint API per modificare e caricare le impostazioni di configurazione. 
o	Invia una richiesta POST all'endpoint API "http://localhost:8000/api/change-cnf/" per modificare le impostazioni di configurazione. Il payload della richiesta include quattro parametri: config_name, txt, language e context.
o	Se la risposta API contiene un codice di errore (-1), la funzione visualizza un avviso con il messaggio di errore.
o	 Se non ci sono errori, la funzione procede al caricamento del file di configurazione aggiornato e all'aggiornamento delle opzioni di configurazione disponibili.
o	Invia una richiesta POST all'endpoint API "http://localhost:8000/api/load-config/" per caricare il file di configurazione aggiornato. Il payload della richiesta include quattro parametri: file_txt_path, language, text e f_up.
o	Se la risposta dell'endpoint API ha esito positivo, la funzione analizza i dati JSON caricati in un oggetto e li imposta in una variabile (dictionaryObj). Inoltre, imposta il file di configurazione caricato in una variabile (file_config), imposta il flag loaded su true e analizza il modello di entità corrente in un oggetto e lo imposta in una variabile (model_entity).
o	Invia una richiesta POST all'endpoint API "http://localhost:8000/api/get-config/" per ottenere le opzioni di configurazione disponibili. Il payload della richiesta include un parametro: language.
o	Se la lingua è l'italiano (it), la funzione aggiorna le opzioni di configurazione disponibili in italiano. Altrimenti, aggiorna le opzioni di configurazione disponibili in inglese.
o	 Se si verifica un errore in una delle richieste HTTP POST, la funzione visualizza un avviso con il messaggio di errore.

-	deleteEn (): Questo codice definisce una funzione chiamata deleteEn() che cancella le entità da un file di configurazione usando Axios, una libreria JavaScript per fare richieste HTTP.
La funzione invia una richiesta POST a un endpoint API situato all'indirizzo http://localhost:8000/api/delete-entities/ con due parametri: file_config ed entità. file_config è una variabile che contiene il file di configurazione corrente ed entità è un array di entità da eliminare dal file di configurazione.
Se la risposta dell'API contiene un codice di errore, viene visualizzato un avviso con il messaggio di errore. Altrimenti, la funzione cancella l'array todelete_entities, invia due ulteriori richieste POST all'endpoint dell'API per caricare il file di configurazione aggiornato e ottenere le opzioni di configurazione disponibili e aggiorna di conseguenza le variabili corrispondenti.

Ogni funzione sopra menzionata effettua una richiesta POST a un determinato endpoint dell’aAPI, ad ogni url appunto è associata una view del framework Django che esegue la funzionalità richiesta.

Breve descrizione delle ultime aggiunte:
-	filterNER.py: Questo script definisce una funzione per convertire un file JSON in un dizionario, un'altra funzione per evidenziare le entità in un dato testo con colori diversi e una vista basata su classi per filtrare il testo ed evidenziare le entità. 

La funzione `JSONToDict()` legge un file JSON e ne restituisce il contenuto come dizionario.

La funzione `highlight_entities()` prende in input un testo e un dizionario contenente le entità e le parole corrispondenti e restituisce una tupla contenente il testo evidenziato, i codici colore per ogni entità e un elenco delle entità. Genera uno stile in linea unico per ogni entità, crea un tag span con lo stile in linea per ogni parola dell'elenco delle entità e restituisce la stringa HTML.

La classe `FilterView` eredita dalla classe `generics.CreateAPIView` e definisce un metodo `post()` per gestire le richieste HTTP POST per filtrare il testo ed evidenziare le entità. Il metodo recupera il percorso del file del documento di testo e le entità selezionate dai dati della richiesta. Quindi recupera il file JSON corrispondente dal modello NER, filtra le entità selezionate dal dizionario JSON e passa il dizionario e il testo filtrato alla funzione `highlight_entities()` per evidenziare le entità nel testo. Infine, restituisce il testo evidenziato, i codici colore per ogni entità e un elenco delle entità come risposta JSON.
-	question_answering.py: questo script definisce una vista basata su classi Django per eseguire risposte a domande utilizzando la libreria Hugging Face Transformers. Utilizza il framework REST per gestire le richieste HTTP e restituisce una risposta JSON contenente il testo evidenziato e la risposta. 

Lo script inizia definendo due funzioni helper: `JSONToDict` e `highlight_entities`. `JSONToDict` è una funzione che legge un file JSON e ne restituisce il contenuto come dizionario. `highlight_entities` è una funzione che prende in input un testo e un dizionario di entità e restituisce una tupla contenente il testo evidenziato, i codici colore per ogni entità e un elenco delle entità. La funzione esegue un ciclo su ogni entità del dizionario, genera uno stile in linea unico per l'entità e crea un tag span con lo stile in linea per ogni parola dell'elenco delle entità. La stringa HTML risultante viene restituita come testo evidenziato.

La vista basata sulla classe `QA` è una sottoclasse di `generics.CreateAPIView` che sovrascrive il metodo `post`. Il metodo `post` legge la domanda, il nome del modello e il contesto dai dati della richiesta, crea una pipeline di risposte alle domande usando il modello specificato, usa la pipeline per rispondere alla domanda, evidenzia tutte le entità nel contesto che corrispondono alla risposta usando la funzione `highlight_entities` e restituisce una risposta JSON contenente il testo evidenziato e la risposta.

La pipeline `qa` è creata usando la funzione `pipeline` della libreria Hugging Face Transformers, che crea una pipeline di risposte alle domande usando il modello specificato. La variabile `risultato` è un dizionario contenente la risposta, gli indici di inizio e fine della risposta nel contesto e un punteggio che rappresenta la fiducia della risposta. La risposta viene estratta dal dizionario `result` e restituita nella risposta JSON insieme al testo evidenziato.

-	getConfig.py: È una vista Django che recupera o crea oggetti `Config` in base alla lingua specificata. La vista riceve una richiesta POST contenente dati sulla lingua e utilizza questi dati per recuperare o creare oggetti `Config` nel database. 
La vista recupera innanzitutto la lingua dai dati della richiesta HTTP e inizializza un elenco vuoto per memorizzare i percorsi degli oggetti `Config`. Quindi definisce la directory in cui sono memorizzati i file JSON di configurazione e carica i modelli di entità di base inglesi e italiani dai file JSON, aggiornandoli con il tipo di modello "Spacy". 
Successivamente, la vista esegue un loop di tutti i file presenti nella directory e recupera i percorsi degli oggetti `Config` che corrispondono alla lingua specificata. Se l'oggetto `Config` non esiste già nel database, lo crea con il modello di entità appropriato. Infine, restituisce una risposta JSON contenente i percorsi degli oggetti `Config`.
La funzione `DictToJSON` è usata per convertire un dizionario in un file JSON, la funzione `JSONToDict` è usata per convertire un file JSON in un dizionario e la funzione `json_to_string` è usata per convertire un file JSON in una stringa. Queste funzioni sono usate nel metodo `post` per caricare e manipolare i modelli di entità. 

La classe `GetConfig` è una generica `CreateAPIView` che gestisce le richieste POST. Il metodo `post` recupera o crea oggetti `Config` in base alla lingua specificata e restituisce una risposta JSON contenente i percorsi degli oggetti `Config`.

-	loadConfig.py: Questa è una vista del framework REST di Django che definisce un endpoint per caricare la configurazione del Named Entity Recognition (NER) in un testo. L'endpoint riceve una richiesta POST con i seguenti parametri: `file_txt_path`, `language`, `text` e `f_up` (un file caricato). La vista esegue i seguenti passaggi:

o	Controlla se esiste già un oggetto NER per il dato `file_txt_path`. In caso affermativo, l'oggetto viene serializzato e restituito come risposta JSON.
o	Se l'oggetto NER non esiste, la vista esegue il NER sul `testo` dato usando il `linguaggio` specificato. Le entità nominate risultanti vengono memorizzate in un dizionario.
o	La vista crea un file JSON dal dizionario e lo salva in una directory denominata `JSONDicts`.
o	La vista recupera un file JSON di configurazione di base da una cartella denominata `json_configs`.
o	La vista converte entrambi i file JSON in stringhe.
o	La vista aggiorna l'oggetto NER con i percorsi dei file JSON creati e del file di configurazione di base, il testo in ingresso e la lingua specificata.
o	L'oggetto NER aggiornato viene serializzato e restituito come risposta JSON.

-	changeConfig.py: Si tratta di uno script Python che include alcune funzioni di utilità e una vista basata su una classe, chiamata configChange, che gestisce le richieste POST per le modifiche alla configurazione.

Le funzioni di utilità sono:

o	DictToJSON: una funzione che accetta un dizionario e un nome di file e scrive il contenuto del dizionario in un file JSON con il nome di file indicato.
o	JSONToDict: funzione che accetta un nome di file e restituisce un dizionario contenente il contenuto del file JSON con il nome di file dato.
o	json_to_string: funzione che prende il percorso di un file e restituisce una rappresentazione in stringa dei dati JSON contenuti nel file.

La vista basata sulla classe configChange contiene un metodo post che gestisce una richiesta POST, recupera i dati necessari dalla richiesta e aggiorna i modelli pertinenti nel database.

La vista configChange recupera i parametri txt_file_path, context, name_config e language dalla richiesta. Quindi recupera i modelli Config e NER associati rispettivamente al nome_config e al percorso_txt_file indicati. Se la lingua associata ai modelli Config e NER non corrisponde, la vista restituisce una risposta JSON che indica che la lingua è incompatibile. Se il file JSON associato al modello Config è già il file JSON corrente associato al modello NER, la vista restituisce una risposta JSON che indica che la configurazione è già corrente.

Altrimenti, la vista aggiorna il file JSON associato al modello NER. Se il file esiste già, la vista aggiunge le entità mancanti al file JSON utilizzando un modello di risposta alle domande per estrarre le informazioni pertinenti dal contesto. Se il file non esiste, la vista crea un nuovo file JSON basato su un dizionario di base e aggiorna l'oggetto NER con il nuovo file JSON.

-	deleteEn (): Questa è una vista Django per cancellare entità da un modello di entità e dal relativo file di configurazione. La vista accetta una richiesta POST contenente un elenco di entità da eliminare e il percorso del file di configurazione da modificare. 
La vista controlla innanzitutto se il file di configurazione specificato è un file di configurazione di base per la lingua italiana o inglese. In caso affermativo, restituisce una risposta di errore, indicando che le entità non possono essere eliminate dalla configurazione di base. 
Se il file di configurazione specificato non è un file di configurazione di base, la vista carica il modello di entità e il file JSON di configurazione in dizionari. Quindi itera sulle entità da eliminare e rimuove le entità specificate sia dal modello di entità che dal dizionario di configurazione. 
Il dizionario di configurazione modificato viene riscritto nel file JSON e il modello di entità e il dizionario di configurazione modificati vengono salvati nell'oggetto Config corrispondente. La vista itera quindi su tutti gli oggetti NER e rimuove le entità specificate dal dizionario, se i file appartengono alla stessa configurazione modificata.
La vista restituisce infine una risposta JSON che indica il risultato dell'eliminazione.


-	IMPLEMENTAZIONE FINE-TUNING MODELLI HUGGINGFACE PRE-ADDESTRATI SU DOCUMENTI LEGALI PER TASK DI QUESTION - ANSWERING
Versione per lingua italiana -> file in /fine_tuning/prova_it.py
Sono state definite le funzioni per il preprocessing del dataset (diviso in training set e validation set) e per valutare il processo di training. 
Di seguito una breve sintesi.
-	I dati di addestramento vengono pre-elaborati in input features, che includono input_ids, token_type_ids, attention_mask, start_positions e end_positions dell'intervallo di risposte all'interno del contesto. La funzione preprocess_training_examples prende in input gli esempi di training grezzi, li tokenizza e prepara le features di input per il training.
-	I dati di validazione vengono pre-processati in input features, che includono input_ids, token_type_ids, attention_mask e offset_mapping. La funzione preprocess_validation_examples prende in input gli esempi grezzi di validazione, li tokenizza e prepara le caratteristiche di input per la validazione.
-	La funzione compute_metrics prende in input i logit di inizio e fine previsti dal modello, le input features e gli esempi di validazione grezzi. La funzione mappa innanzitutto le feature agli esempi grezzi corrispondenti utilizzando il campo example_id. Quindi, per ogni esempio, predice l'intervallo di risposta selezionando i primi nove migliori indici di inizio e fine in base ai loro punteggi logit, dove n è un iperparametro. L'intervallo di risposta previsto è la sottostringa del contesto tra gli indici di inizio e fine selezionati. Infine, la funzione restituisce gli intervalli di risposta previsti e gli esempi di validazione grezzi, che possono essere utilizzati per calcolare le metriche di valutazione.

Successivamente è stato implementato lo script per il training:
Questo codice esegue l'addestramento di un modello di Question Answering sul dataset italiano SQuAD. Per prima cosa scarica il dataset utilizzando la funzione load_dataset() dalla libreria di dataset di Hugging Face e lo divide in set di addestramento e di validazione.
Successivamente, lo script carica un tokenizer Legal BERT pre-addestrato in lingua italiana utilizzando la classe AutoTokenizer e imposta alcuni iperparametri per il processo di addestramento, come la lunghezza massima dell'input e la sovrapposizione tra gli esempi.
Lo script applica quindi una funzione di pre-elaborazione ai dataset di addestramento e di validazione utilizzando il metodo map() della classe Dataset. Questa funzione tokenizza le sequenze di input, crea le etichette per le posizioni iniziali e finali della risposta nel contesto e restituisce un dizionario contenente gli ID degli input, le maschere di attenzione e i tensori delle etichette.
Dopo la pre-elaborazione, lo script crea un'istanza della classe Trainer dalla libreria transformers, passandole il modello pre-addestrato, i dataset di addestramento e di validazione e il tokenizer. Imposta alcuni iperparametri aggiuntivi per il processo di addestramento, come il numero di epoche, il tasso di apprendimento, il decadimento del peso e la strategia di valutazione.
Infine, lo script addestra il modello usando il metodo train() della classe Trainer e valuta il modello sul set di validazione usando il metodo predict() e la funzione compute_metrics(). Le metriche vengono poi stampate nella console.

Versione per lingua inglese -> /fine_tuning/prova_en.py
Stesso procedimento per la versione italiana, sono stati solo cambiati il dataset (SQuAD inglese) e il modello pre-addestrato (nlpaueb/legal-bert-base-uncased)

Per implementare il codice è stato seguito il tutorial relativo nella documentazione di HuggingFace:
https://huggingface.co/learn/nlp-course/chapter7/7?fw=pt#question-answering

DA FARE:
-	CSS per l’applicazione
-	Effettuare il fine – tuning sopra descritto
-	Eventuali nuove funzionalità
