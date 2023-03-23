Introduzione
Lo scopo della seconda settimana di tirocinio è stato quello di individuare le librerie
Python da utilizzare per estrarre il testo dai possibili documenti (formati scelti: .pdf,
.docx, .xlsx) e per successivamente tradurlo in lingua inglese.

Metodo
Per poter procedere alla selezione delle possibili librerie sono state sviluppate funzioni
base per l’estrazione del testo e la traduzione provando librerie diverse.

Risultati
Di seguito le librerie scelte:
PDF/OCR PDF: PyPDF2
.docx: docxtotxt
.xlsx: openpyxl
Traduzione: deep_translator

Analisi
La scelta delle librerie è data dal fatto che la facilità di utilizzo di quest’ultime si deve
alle loro documentazioni molto espansive e dettagliate, con esempi pratici riguardo il
loro uso.
Inoltre, le librerie in questione permettevano lo sviluppo di funzioni in grado di
soddisfare un’estrazione del testo coerente e tradurre il testo in modo corretto

N.B per poter tradurre il testo è necessario disporre di una connessione Internet, perché
purtroppo non è stata trovata una libreria in Python che permetta la traduzione di testi
offline. Tutte le librerie per la traduzione di testi attualmente disponibili si appoggiano
ad API esterne per fornire la traduzione.

Riferimenti
Documentazioni:
_ https://pypdf2.readthedocs.io/en/3.0.0/
_ https://github.com/ankushshah89/python-docx2txt
_ https://openpyxl.readthedocs.io/en/stable/
_ https://deep-translator.readthedocs.io/en/latest/

