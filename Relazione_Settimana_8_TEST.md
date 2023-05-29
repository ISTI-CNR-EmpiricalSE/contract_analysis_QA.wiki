SVOLGIMENTO DEI TEST:
Abbiamo condotto i seguenti test per valutare la precisione (Precision) e la sensibilità (Recall) dei modelli
utilizzati nel task di Question Answering:
1. Ricerca di documenti legali sui quali sottoporre le domande ai vari modelli. Abbiamo selezionato 6
documenti riguardanti ispezioni ipotecarie, tutti in formato PDF.
2. Creazione di 10 gruppi di domande, ciascuno composto da 4 domande, da sottoporre ai modelli per
ogni documento. Le domande sono state suddivise nelle seguenti categorie:
WHEN (QUANDO):
• Quando è stata redatta l'ispezione ipotecaria?
• Quando è stata documentata l'ispezione ipotecaria?
• A che ora è stata scritta l'ispezione ipotecaria?
• Qual è la data di scrittura dell'ispezione ipotecaria?
WHERE (DOVE):
• Dove si trovava l'ufficio quando è stata redatta l'ispezione ipotecaria?
• In quale luogo si trovava l'ufficio durante la scrittura dell'ispezione ipotecaria?
• In quale posizione era situato l'ufficio quando è stata documentata l'ispezione ipotecaria?
• Durante la scrittura dell'ispezione ipotecaria, dove si trovava l'ufficio?
SUBJECT (ARGOMENTO):
• Qual è l'argomento del documento?
• A cosa si riferisce il documento?
• Di che argomento tratta il documento?
• Qual è il tema centrale del documento?
SIGNATORY DEADLINE (SCADENZA FIRMA):
• Qual è la data di scadenza o di scaduta per la firma del notaio?
• Qual è la data di scadenza per la firma del notaio?
• Qual è la data limite per la firma del notaio?
• Quando scade il termine per la firma del notaio?
NOTARY (NOTAIO):
• Chi è il notaio responsabile dell'ispezione ipotecaria?
• Chi è responsabile della gestione dell'ispezione ipotecaria in qualità di notaio?
• Chi è il notaio designato responsabile dell'ispezione ipotecaria?
• Quale notaio si occupa dell'amministrazione dell'ispezione ipotecaria?
SELLER (VENDETORE):
• Chi è il venditore dell'acquisto?
• Chi è il venditore nella transazione di acquisto?
• Chi è l'entità o l'individuo che sta vendendo l'acquisto?
• Chi è il venditore coinvolto nell'acquisto?
ACQUIRING PARTY (PARTE ACQUIRENTE):
• Chi è la parte acquirente dell'acquisto?
• Chi è la parte che sta acquisendo l'acquisto?
• Chi è l'entità o l'individuo che sta ottenendo l'acquisto?
• Chi è la parte acquirente nella transazione di acquisto?
PROPERTY (PROPRIETÀ):
• Qual è la proprietà in vendita?
• Qual è la specifica proprietà offerta in vendita?
• Qual è la proprietà oggetto di vendita?
• Di quale proprietà si tratta nella vendita?
PAYMENT (PAGAMENTO):
• Come dovrebbe essere effettuato il pagamento per la proprietà?
• Qual è il metodo di pagamento preferito per la proprietà?
• Quali sono le opzioni di pagamento accettabili per la proprietà?
• Qual è la procedura di pagamento prescritta per la proprietà?
PRICE (PREZZO):
• Qual è il prezzo della proprietà in vendita?
• Qual è il prezzo indicato per la proprietà?
• Qual è il prezzo richiesto per la proprietà?
• Qual è il costo o il valore della proprietà in vendita?
3. Selezione dei modelli utilizzati per l'analisi dal Model Hub di HuggingFace. I modelli selezionati
sono:
• BERT
• RoBERTa
• ELECTRA
• LegalBert (il modello fine-tuned descritto nelle relazioni precedenti)
4. Sottoposizione di ogni gruppo di domande a ciascun modello elencato sopra e registrazione dei
risultati.
5. Individuazione delle seguenti entità all'interno dei documenti per ogni domanda sottoposta:
• True Positive (Veri Positivi)
• False Positive (Falsi Positivi)
• False Negative (Falsi Negativi)
Questo ci ha permesso di calcolare Precision, Recall e F1-Score per ogni gruppo di domande.
6. Per ogni documento, calcolo della media di Precision, Recall e F1-Score per ogni modello.
7. Calcolo della media delle metriche calcolate in precedenza (punto 6) su ogni documento per ogni
modello.
Risultati ottenuti:
PRECISIONE
• Electra: 0.77
• RoBerta: 0.68
• LegalBert: 0.59
• Bert: 0.51
RECALL
• Electra: 0.68
• RoBerta: 0.60
• LegalBert: 0.49
• Bert: 0.45
F1-SCORE
• Electra: 0.55
• RoBerta: 0.50
• LegalBert: 0.43
• Bert: 0.35
NOTE SULLO SVOLGIMENTO DEI TEST:
• Una risposta predetta dai modelli viene considerata corretta anche se parzialmente contenuta nella
risposta effettiva.
• È stato fornito al modello l'intero testo del documento per estrarre la risposta.
• I test sono stati condotti solo sui modelli in grado di riconoscere la lingua inglese; quindi, i
documenti sono stati tradotti in precedenza.
CONSIDERAZIONI:
I risultati dei test possono essere considerati soddisfacenti, ma evidenziano alcuni limiti dello strumento:
• Poiché i modelli sono progettati per fornire una sola risposta, se una domanda può avere più
risposte, ci saranno molti Falsi Negativi, che influiscono sulla Recall (e quindi sull'F1-Score),
portandoli a un livello piuttosto basso.
• Potrebbero esserci domande in cui la risposta non è presente nel testo, quindi il modello fornirà
inevitabilmente una risposta errata, aumentando il numero di Falsi Positivi e Falsi Negativi. Questo
ha portato a una riflessione sull'utilizzo dello strumento:
• Più specifica è la domanda, maggiore sarà la Precisione. Inoltre, formulando domande con una sola
risposta possibile, si riducono anche i Falsi Negativi.
• Ridurre la lunghezza del testo da sottoporre al modello può aiutare a ottenere previsioni più precise
sulla risposta.
• Poiché i modelli sono addestrati per un compito di Question Answering estrattivo, si è ottenuta una
precisione maggiore quando la domanda conteneva le stesse parole presenti nella risposta effettiva.
• Dato che il task di QA è estrattivo e i documenti sono stati tradotti in inglese prima di essere
sottoposti ai modelli, è probabile che alcune parole siano state tradotte in modo errato o che
abbiano assunto una forma diversa rispetto alle parole originali durante l'estrazione del testo dai
documenti caricati sulla WebApp. Ciò ha ridotto le capacità predittive dei modelli.