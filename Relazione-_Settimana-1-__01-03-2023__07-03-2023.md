Riassunto:
Introduzione del progetto di lavoro dal titolo: "Analisi di contratti tramite tecniche di Natural Language Processing e Question Answering".
L’obiettivo del tirocinio è quello di creare una WebApp per identificare informazioni rilevanti in contratti scritti in linguaggio naturale.

Introduzione
Lo scopo di questa prima settimana di tirocinio è stato scegliere la piattaforme da
utilizzare, sia nella fase di backend che in quella di frontend, per creare la WebApp.

Metodo
Nello scegliere le diverse piattaforme è stato necessario definire il quadro generale per individuare le caratteristiche salienti ed essenziali della WebApp in questione.
A tal proposito abbiamo definito quali devono essere le funzionalità offerte
dall’applicazione e quali quindi dovranno essere le operazioni da eseguire.

Procedure

Funzionalità:
_Upload del documento sulla WebApp (editabile)
_Q&A: presenza di bottoni predefiniti per domande predefinite (la risposta
dovrà poi essere cercata nel testo ed evidenziata)
-Esportazione del documento “taggato” in formato XML

Backend:
_Tradurre il formato di input (PDF/OCR PDF, documenti MSWord, XML,
Excel) in formato .txt -> estrarne quindi il testo e formattarlo per poterlo
elaborare al meglio
_Tradurre il testo del documento dall’italiano alla lingua inglese
_Appoggiarsi alle librerie Python per la fase di Question Answering e quindi
evidenziare nel testo le entità rilevanti della risposta (utilizzare colori diversi
per entità diverse)
_Creare il file XML per il download di quest’ultimo

Successivamente per poter effettivamente scegliere quali piattaforme utilizzare sono
stati sviluppati dei piccoli progetti elementari utilizzando quest’ultime per testare in
pratica le varie funzionalità e caratteristiche offerte tenendo di conto anche delle varie documentazioni tecniche esistenti.

Risultati
Per la parte di backend è stato preferito Django REST Framework, per creare l’API
REST e offrire le funzionalità descritte in precedenza. Django è un web framework con licenza open source per lo sviluppo di applicazioni web, scritto in linguaggio Python, seguendo il paradigma "Model-Template-View".
Per la parte di frontend è stato preferito il framework Vue.js, un framework JavaScript
open-source in configurazione Model–view–viewmodel per la creazione di interfacce
utente e single-page applications.

Analisi
Le scelte per la parte di backend sono state prese perché Django, in particolare Django
REST Framework:
_ Fornisce un certo numero di funzionalità che facilitano lo sviluppo rapido di
applicazioni per la gestione di contenuti Web.
_ Astrazione del database relazionale ad oggetti.
_ Sistema di "view generiche" che evitano la stesura di codice ripetitivo per determinati casi comuni.
_ Gestore di URL basate su espressioni regolari.
_ Sistema "middleware" per lo sviluppo di funzionalità aggiuntive (CORS)
_ Sistema per la creazione e la validazione di form HTML.

Un'API REST è un sistema per esporre funzioni e dati utili. REST, che sta per
trasferimento di stato rappresentativo, può essere costituito da una o più risorse
accessibili a un determinato URL e restituite in vari formati, come JSON, HTML.
Django REST framework (DRF) è un toolkit potente e flessibile per la creazione di API
Web. Il suo vantaggio principale è che rende la serializzazione molto più facile. Il
framework REST di Django è basato sulle viste di classe di Django.

Vue.js, dal lato della fase di frontend, presenta un'architettura adottabile in modo
incrementale che si concentra sul rendering dichiarativo e sulla composizione delle
componenti.

Le componenti Vue estendono gli elementi HTML di base per incapsulare il codice
riutilizzabile. A livello generale, le componenti sono elementi personalizzati a cui il
compilatore di Vue associa una funzionalità. In Vue, una componente è essenzialmente
un'istanza di Vue con opzioni predefinite.
Vue utilizza una sintassi di modello basata su HTML che consente di associare il DOM
renderizzato ai dati dell'istanza di Vue sottostante. Tutti i modelli Vue sono HTML
validi che possono essere analizzati da browser e parser HTML conformi alle
specifiche. Vue compila i modelli in funzioni di rendering DOM virtuali.
In combinazione con il sistema di reattività, Vue è in grado di calcolare il numero
minimo di componenti per eseguire nuovamente il rendering e applicare la quantità
minima di manipolazioni DOM quando cambia lo stato dell'app.

Infine, Vue.js è stato preferito a ReactJs perché:
_Vue è più leggero e più veloce
_ I modelli facilitano il processo di sviluppo
_Ha una sintassi Javascript più semplice senza dover imparare JSX

Riferimenti
Documentazioni:
_ https://docs.djangoproject.com/en/4.1/
_ https://www.django-rest-framework.org/#
_ https://vuejs.org/guide/introduction.html
