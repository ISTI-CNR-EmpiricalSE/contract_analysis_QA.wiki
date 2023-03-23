Introduzione
Lo scopo di questa settimana di tirocinio era la creazione di un’interfaccia minima che
carica e visualizza il file .txt, tradotto in inglese, con la possibilità di essere editato.

Metodo
BACKEND:
Inizialmente, dopo aver inizializzato il progetto Django e creato l’applicazione che
supporterà le funzionalità descritte nell’introduzione (da terminale), è stato necessario aggiungere all’interno del file settings.py (file di configurazione all’interno della cartella del progetto), nella lista denominata “INSTALLED_APPS”, le varie applicazioni necessarie (‘myapp’, ‘corsheaders’, ‘rest_framework’); all’interno della lista “MIDDLEWARE” (sempre all’interno del file settings.py) invece, è stata inserita la voce 'corsheaders.middleware.CorsMiddleware' e, in una nuova riga:
CORS_ORIGIN_ALLOW_ALL = True, per poter permettere all’applicazione di ricevere richieste da qualunque dominio e quindi permettere il cross-origin resource sharing. Per impostazione predefinita, Django consente solo richieste dalla stessa origine dell'applicazione web, questo può causare problemi quando si tenta di effettuare
richieste ad API esterne o servizi web, come nel nostro caso.

Successivamente, siamo passati a definire i modelli (file myapp/models.py), classi
Python volte a rappresentare le tabelle del database, per mantenere quindi i dati persistenti. I modelli forniscono un API ad alto livello per interagire con i database,
semplificando la creazione, lettura, aggiornamento e cancellazione dei dati.

Le classi descritte rappresentano ognuna un tipo di file diverso per poter gestire le
richieste di upload da parte dell’applicazione web e per poter gestire la richiesta di
modifica del contenuto del file precedentemente caricato. Dopo averle salvate è stato
necessario definire per ognuna di esse un serializzatore JSON per poter “impacchettare”
i vari record istanziati durante il processo e inviare i suoi campi come risposta alla
richiesta di upload o di modifica (cartella myapp/serializers.py).

Definizione delle “viste”: in un progetto Django, le viste sono responsabili della
gestione delle richieste HTTP e della restituzione delle risposte HTTP. Le viste
ricevono richieste dal browser dell'utente o da un altro client, elaborano i dati della
richiesta e restituiscono una risposta.

Le viste descritte all’interno di myapp/upload_file/ si occupano di gestire una richiesta di upload_file. Esiste una vista per ogni formato diverso di file. Ognuna di queste viste si occupa, sovrascrivendo il metodo ‘post’, di recuperare il file inviato nella richiesta, estrarne il testo, “pulirlo” da eventuali errori di formattazione durante l’estrazione, tradurlo e salvarlo in un file .txt (utilizzando le librerie descritte nella relazione della seconda settimana); si crea un nuovo record del modello (la classe sarà quella relativa al tipo di file che si vuole caricare) e si serializza. Queste viste ritornano una risposta JSON al client che ha inviato la richiesta con all’interno il titolo, il file caricato, il testo estratto e tradotto e il file .txt creato durante il processo.

All’interno della vista myapp/edit_file/edit_file.py, sempre sovrascrivendo il metodo
‘post’ si gestisce la richiesta di modifica di un file precedentemente caricato.

All’interno della richiesta è presente il file .txt contenente il testo, il testo stesso
modificato e un flag che permette di capire se il file era già stato modificato o meno.

Recuperato i dati della richiesta si crea un nuovo record della tabella contenente le
modifiche ai vari file caricati e si serializza.

Il metodo termina inviando la risposta JSON al client contenente il titolo e il nuovo file .txt con le modifiche apportate al testo.

L’ultimo passo nella fase di backend è stato caratterizzare il file urls.py all’interno della
cartella del progetto: il file urls.py in un progetto Django è responsabile della
definizione degli URL patterns per l'applicazione web. Esso associa gli URL richiesti
dal browser dell'utente a viste specifiche che gestiscono la richiesta e generano una
risposta. Definendo URL patterns e mappandoli alle viste, gli sviluppatori possono
creare un'esperienza utente dinamica e interattiva che risponde alle richieste degli utenti in tempo reale.

FRONTEND:
Il primo passo è stato creare l’applicazione Vue da terminale, successivamente
all’interno di frontend/src/components/ è stata creata la componente UploadEdit.vue: le
componenti Vue sono pezzi di codice indipendenti e riutilizzabili che definiscono il
comportamento e l'aspetto di una parte di una pagina web in un'applicazione Vue.js.

Il template definisce la struttura HTML e le associazioni fra i dati elaborati dalle
richieste/risposte all’API REST (applicazione Django descritta sopra); è presente un bottone per scegliere il file da caricare e un altro per caricarlo (inviare quindi la
richiesta di upload).

Se la richiesta ha avuto successo verrà visualizzata un’area di testo dove sarà presente il testo estratto e tradotto e un bottone per la sua modifica.

Cliccando sul bottone ‘edit’ l’area di testo diventerà modificabile e saranno presenti due nuovi bottoni: ‘save’ e ‘cancel’; il primo per inviare la richiesta di modifica del testo all’API, il secondo per annullare le modifiche passando alla visualizzazione precedente (area di testo con testo + bottone ‘edit’).

Se la richiesta di ‘edit’ va a buon fine verrà visualizzato in un’area di testo il testo
modificato e nuovamente il bottone ‘edit’.

Lo script definisce la logica e i dati della componente scritto in JavaScript:
_Importazione della libreria ‘axios’, utilizzata per effettuare richieste HTTP da browser web e applicazioni Node.js. Fornisce un'interfaccia semplice e coerente per eseguire operazioni HTTP comuni come GET, POST, PUT, DELETE e altro.
Axios può essere utilizzata per interagire con qualsiasi server che utilizza il protocollo HTTP e come nel nostro caso, con le API RESTful.
Consente agli sviluppatori di inviare e ricevere facilmente dati in una varietà di formati, tra cui JSON, XML e testo normale.

_Definizione delle variabili d'istanza, dichiarazione dei dati necessari a svolgere le
funzionalità richieste dalla WebApp.

_Definizione dei metodi per gestire le richieste/risposte HTTP:

    1) uploadFile(): per caricare il documento. Si invia tramite axios una richiesta
HTTP.post all’API secondo un URL diversa a seconda del tipo di file che si intende
caricare (lo schema delle URLS viene definito all’interno della cartella del progetto
Django).
La risposta alla richiesta consiste in un oggetto JSON che verrà analizzato e gestito di
conseguenza. Se la richiesta va a buon fine allora la risposta conterrà il file .txt
risultante dall’elaborazione e il testo estratto e tradotto che verrà quindi visualizzato nell’area di testo definita nel template.

    2) updateFile(): per inviare la richiesta di modifica del testo all’API. Sempre tramite axios si invia una richiesta HTTP.post alla relativa URL (definita nello schema delle URLS nel file urls.py all’interno della cartella del progetto Django).
La richiesta consiste nell’invio del testo da editare, il file .txt contenente il testo e un flag booleano per determinare se è la prima modifica o no.
Se la richiesta va a buon fine allora nell’area di testo verrà visualizzato il testo
modificato e nuovamente il bottone ‘edit’ per modificare nuovamente quest’ultimo.

Infine, come passaggio finale è stato necessario importare e dichiarare nel file App.vue
la componente sopra definita.
In Vue.js, `App.vue` è la componente principale di un'applicazione Vue. È tipicamente
la componente root che contiene tutte le altre componenti e fornisce la struttura
complessiva dell'applicazione.

Riferimenti
Documentazioni:
_ https://docs.djangoproject.com/en/4.1/
_ https://www.django-rest-framework.org/#
_ https://vuejs.org/guide/introduction.html
_ https://pypdf2.readthedocs.io/en/3.0.0/
_ https://github.com/ankushshah89/python-docx2txt
_ https://openpyxl.readthedocs.io/en/stable/
_ https://deep-translator.readthedocs.io/en/latest/

Materiale su cui è stata testata l’applicazione:

_Cartella ‘samples’ all’interno della cartella del progetto



    







