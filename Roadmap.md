Obiettivo: Creare una WebApp per identificare informazioni rilevanti in contratti scritti in linguaggio naturale

Step:
1) Selezione piattaforma WebApp (Vue.js o React) e BackEnd (Django) (Tempo previsto: 1 settimana)
2) Selezione librerie per lettura input (Python) (Tempo previsto: 1 settimana)
   IDE: PyCharm 
   - Lettura PDF (con e senza OCR)
   - Lettura MSWord
   - [XML]
3) Creazione interfaccia minima che carica e visualizza il file .txt (Tempo previsto: 1 settimana)
4) Selezione libreria Q&A (HuggingFace) (Tempo previsto: 1 settimana)
5) Interfaccia base con estensione per Q&A e tagging (una sola entità con pulsante) (Tempo previsto: 3 settimane)
6) Creazione architettura completa (Tempo previsto: 1 settimana)
7) Implementazione app finale (Tempo previsto: 4 settimane)

GUI:
Funzionalità:
- Caricamento del documento sulla WebApp (editabile o meno da decidere)
- Q&A: 
  Alternativa 1: bottoni predefiniti per entità predefinite (che dovranno poi essere ricercate nel testo)
  Alternativa 2: possibilità di scrivere liberamente la domanda attraverso una casella di testo

n.b le due alternative possono essere combinate insieme

- Esportazione del documento "taggato" in formato XML

Nella fase di BackEnd:
1) Tradurre il formato di input (PDF con e senza OCR, documenti MSWord, XML) in .txt
2) Tradurre il documento testuale dall'italiano alla lingua inglese
3) Appoggiarsi alle librerie Python per la fase di Question Answering e quindi evidenziare nel testo le entità rilevanti dalla risposta (utilizzare colori diversi per entità diverse)
4) Creare il file XML per l'esportazione di quest'ultimo.