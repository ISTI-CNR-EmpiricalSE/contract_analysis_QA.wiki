Introduzione:
Hugging Face è una società che crea software open source per l'elaborazione del linguaggio naturale (NLP).
Ha sviluppato una serie di strumenti e librerie NLP popolari, tra cui la libreria Transformers, che è costruita su PyTorch e fornisce una vasta gamma di modelli linguistici pre-trained per una varietà di attività NLP.
L'idea alla base di Hugging Face è quella di rendere più facile per gli sviluppatori utilizzare modelli di apprendimento automatico all'avanguardia nelle proprie applicazioni, senza richiedere una profonda comprensione della matematica e degli algoritmi sottostanti.
Hugging Face raggiunge questo obiettivo fornendo modelli pre-trained per una varietà di attività NLP, insieme ad API facili da usare che consentono agli sviluppatori di perfezionare questi modelli sui propri set di dati, o anche addestrare i propri modelli da zero utilizzando la stessa architettura sottostante.
Oltre alla libreria Transformers, Hugging Face fornisce anche una serie di altri strumenti e librerie utili per le attività NLP, tra cui datasets per attività comuni come sentiment analysis e Question Answering, nonché strumenti pre la pre-elaborazione e la visualizzazione dei dati.
Hugging Face fornisce anche una gamma di altri strumenti e librerie per NLP, tra cui datasets, tokenizzatori e pipeline che semplificano l'elaborazione dei dati di testo e la creazione di applicazioni che utilizzano modelli NLP e ottimizzatori per la formazione e metriche di valutazione per la misurazione delle prestazioni del modello. Hanno una grande e attiva comunità di sviluppatori che contribuiscono ai loro progetti open-source e forniscono supporto ad altri che utilizzano il loro software.

Libreria Transformer:
Transformer è una architettura deep learning per l’elaborazione del linguaggio naturale (NLP), è basato su un’architettura encoder-decoder, dove l'encoder elabora la sequenza di input e il decoder genera la sequenza di output. A differenza dei precedenti modelli NLP, come le reti neurali ricorrenti (RNN) e le reti neurali convoluzionali (CNN), il Transformer non utilizza l'elaborazione sequenziale e può elaborare l'intera sequenza di input in parallelo.
L'architettura del Transformer utilizza meccanismi di self-attention, che consentono al modello di pesare l'importanza di diverse parti della sequenza di ingresso durante la generazione della sequenza di uscita. Ciò consente al modello di acquisire dipendenze a lungo raggio tra diverse parti della sequenza di input, il che è particolarmente utile per attività come la traduzione automatica e il language modeling.
La libreria Transformers di Hugging Face fornisce una serie di modelli pre-trained basati sull'architettura Transformer, inclusi modelli come BERT, GPT-2 e Roberta. Questi modelli pre-trained possono essere perfezionati per specifici compiti NLP, come sentiment analysis, Question Answering e Named Entity Recognition. Questi modelli sono stati pre-trained su grandi quantità di dati di testo e possono essere ottimizzati per specifiche attività di NLP utilizzando tecniche di apprendimento supervisionate.

Ogni architettura di Transformers è definita in un modulo Python indipendente così da poter essere personalizzata in modo semplice per la ricerca e gli esperimenti.

Modelli pre-trained: l’utilizzo di modelli pre-trained può ridurre i costi computazionali, l’impatto ambientale, e far risparmiare il tempo che sarebbe stato impiegato per allenare un modello da zero. 

Riferimenti:
- https://huggingface.co/docs/transformers/v4.27.2/it/index





