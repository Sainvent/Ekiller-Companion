# Manuale Utente - Ekiller Companion v1.0

Benvenuto in **Ekiller Companion**, il software progettato per centralizzare e ottimizzare l'intero ciclo di vita dei casi (verbali, infrazioni, accertamenti) acquisiti tramite dispositivi di videosorveglianza.

Ekiller Companion offre un'architettura robusta basata su database crittografati, un motore di esportazione avanzata con sicurezza integrata, e un sistema di locking multi-utente per il lavoro collaborativo in rete locale.

---

## Indice

1. [Introduzione e Architettura](#1-introduzione-e-architettura)
2. [Sicurezza e Protezione Dati](#2-sicurezza-e-protezione-dati)
3. [Configurazione Iniziale (Setup Wizard)](#3-configurazione-iniziale-setup-wizard)
4. [Lavoro Collaborativo e Gestione Lock](#4-lavoro-collaborativo-e-gestione-lock)
5. [Importazione dei Casi (CSV & RAW)](#5-importazione-dei-casi-csv--raw)
6. [Gestione e Dettaglio del Caso](#6-gestione-e-dettaglio-del-caso)
7. [Documenti, PDF/A e NDR](#7-documenti-pdfa-e-ndr)
8. [Esportazione Avanzata e Rollback](#8-esportazione-avanzata-e-rollback)
9. [Filtri, Ricerca e Recidiva](#9-filtri-ricerca-e-recidiva)
10. [Consultazione Documentazione e Verbali Cumulativi](#10-consultazione-documentazione-e-verbali-cumulativi)
11. [Automazione e Bilanciamento](#11-automazione-e-bilanciamento)

---

## 1. Introduzione e Architettura

Ekiller Companion permette di gestire l'intero flusso operativo:
- **Importazione Ibrida:** Supporta file CSV strutturati e cartelle RAW con estrazione automatica dei metadati.
- **Visualizzazione Integrata:** Player video integrato e Player Standalone dedicato per analisi frame-by-frame.
- **Automazione Documentale:** Compilazione dinamica di modelli Word e conversione automatica in PDF/A tramite LibreOffice.
- **Persistenza Sicura:** Utilizzo di database crittografati con standard di sicurezza avanzati.

---

## 2. Sicurezza e Protezione Dati

### Crittografia Database
Ogni installazione utilizza un database protetto da algoritmi di crittografia avanzata. La chiave di protezione viene derivata dinamicamente dalla licenza e dall'hardware dell'host, rendendo l'archivio dati illeggibile se copiato su altri sistemi.

### Hardware Binding & Licenza
Il software è protetto da un sistema di licenza basato su identificativi hardware univoci.
1. **Attivazione Univoca:** Al primo avvio, la licenza viene legata in modo permanente e sicuro all'hardware del PC.
2. **Validazione:** Ad ogni avvio, il sistema verifica l'integrità della licenza e la corrispondenza dell'hardware.

### Procedura di Sblocco
In caso di smarrimento della password amministratore, è possibile richiedere al supporto tecnico una chiave di sblocco digitale per ripristinare le credenziali di accesso senza perdere i dati.

---

## 3. Interfaccia e Flusso di Lavoro

L'interfaccia è organizzata in tre sezioni principali (Tab) che rappresentano lo stato di avanzamento dei casi:

1. 📝 **Da Lavorare:** Contiene i nuovi casi importati e quelli in corso di elaborazione. Qui si effettua la correzione dei dati e la generazione dei verbali.
2. ✅ **Lavorati:** Casi per i quali è già stata completata la redazione del verbale e la conversione in PDF/A.
3. 🔨 **Penale:** Sezione dedicata ai casi archiviati che presentano rilevanza penale.

### Lavoro Collaborativo e Lock
Ekiller Companion è progettato per il lavoro multi-utente in rete locale:
- **Lock Esclusivo:** Quando un operatore apre un caso, il sistema impedisce ad altri di modificarlo contemporaneamente.
- **Badge di Stato:** Gli altri utenti vedranno un badge rosso `IN USO: [Nome Operatore]` e non potranno modificare o esportare il caso fino al rilascio del lock.
- **Sincronizzazione:** Le notifiche e gli stati dei casi vengono aggiornati automaticamente tra tutti i PC connessi.

### Stati e Badge Visivi
- **Badge Verde (NUOVO):** Casi appena importati e mai aperti.
- **Badge Arancio (DA COMPILARE):** Casi a cui mancano dati obbligatori (es. targa o indirizzo).

### Code Virtuali
Se abilitate nelle impostazioni, le **Code Virtuali** permettono di suddividere automaticamente il carico di lavoro tra più operatori. Ogni operatore può filtrare la visualizzazione per vedere solo i casi assegnati alla propria coda, evitando sovrapposizioni.

### Preferenze Locali
Dalla finestra impostazioni è possibile personalizzare l'esperienza d'uso su ogni singola postazione:
- **Auto-Play:** Se attivato, avvia automaticamente la riproduzione video all'apertura del dettaglio di un caso.
- **Nascondi Incompleti:** Permette di pulire la visuale nascondendo temporaneamente i casi contrassegnati come "DA COMPILARE".

---

## 4. Configurazione Iniziale (Setup Wizard)

Al primo avvio, il **Setup Wizard** guida l'utente nella configurazione dei parametri vitali:
1. **Percorsi di Lavoro:** Definizione della cartella Sorgente (dove arrivano i file dai dispositivi) e della cartella Archivio (dove verranno salvati i verbali).
2. **Password Amministratore:** Impostazione della password per proteggere le impostazioni critiche e la modifica dei dati sensibili.
3. **Dati Operatore:** Nome e matricola che verranno inseriti automaticamente nella firma dei documenti.

---

## 5. Importazione dei Casi (CSV & RAW)

### Importazione Automatica
Il sistema scansiona la cartella sorgente all'avvio e durante l'uso, segnalando nuovi casi tramite banner interattivi.
- **CSV Support:** Importazione massiva da file di export generati dai dispositivi E-killer.
- **RAW Folders:** Riconoscimento di cartelle contenenti video grezzi con estrazione della data/ora dal timestamp del file.

### Importazione Manuale
Oltre alla scansione automatica, è possibile aggiungere un singolo caso selezionando manualmente un file video esterno dal proprio PC e inserendo i dati necessari tramite l'apposita maschera.

### Forza Reimportazione
Permette di aggiornare prove multimediali (foto/video) di casi già esistenti senza intaccare i documenti Word o PDF già redatti.

---

## 6. Gestione e Dettaglio del Caso

Il doppio clic su un caso apre la finestra di dettaglio:
- **Correzione Dati:** Modifica targa, indirizzo e date con normalizzazione automatica del formato.
- **Media Player:** Visualizzazione rapida delle prove fotografiche e video.
- **Fullscreen Mode:** Avvio del player esterno per analisi dettagliata e acquisizione screenshot ad alta risoluzione.

---

## 7. Documenti, PDF/A e NDR

### Generazione Word
Cliccando sull'icona 📄, è possibile selezionare un modello (Template) che verrà popolato automaticamente con i dati del caso.

### Personalizzazione e Tag
I modelli Word possono essere personalizzati inserendo dei "Tag" (tra parentesi graffe) che il sistema sostituirà con i dati reali. Alcuni tag disponibili:
- `{{targa}}`, `{{indirizzo}}`, `{{veicolo}}`
- `{{data_inizio_evento}}`, `{{ora_inizio_evento}}`
- `{{operatore}}`, `{{matricola}}`, `{{numero_verbale}}`

È possibile decidere nelle impostazioni quali campi attivare per la compilazione automatica.

### Conversione PDF/A
Al termine della lavorazione (spostamento in "Lavorati"), il software avvia un processo in background che converte i file Word in formato **PDF/A** (non modificabile), standard richiesto per la conservazione documentale.

### Note Di Redazione (NDR)
L'icona `CONTENT_COPY` permette di estrarre rapidamente i dati dai PDF generati per incollarli in altri software gestionali o relazioni di servizio.

---

## 8. Esportazione Avanzata e Rollback

L'esportazione dei casi è progettata per la massima affidabilità:
- **Template Cartelle:** Le cartelle di output vengono rinominate secondo schemi personalizzabili (es. Data_Targa_Località).
- **Safe Export:** In caso di errore durante un'esportazione massiva (es. distacco USB), il sistema esegue un **Rollback automatico** per garantire che non rimangano cartelle incomplete o corrotte.
- **CSV di Riepilogo:** Ogni esportazione genera un file CSV con l'indice dei casi contenuti.

---

## 9. Filtri, Ricerca e Recidiva

- **Ricerca Fulminea:** Barra di ricerca universale per targa, indirizzo, data o ID.
- **Rilevamento Recidiva:** Cliccando sul badge numerico accanto alla targa, il sistema filtra istantaneamente tutti i casi associati allo stesso veicolo per identificare violazioni ripetute.
- **Paginazione Intelligente:** Gestione di migliaia di record con caricamento ottimizzato (25, 50, 100 o tutti).

---

## 10. Consultazione Documentazione e Verbali Cumulativi

### Documentazione Istituzionale
Sezione dedicata alla consultazione di manuali e circolari, con antepremi delle pagine generate in tempo reale tramite un motore di visualizzazione integrato.

### Verbali di Estrapolazione
Strumento per la generazione di verbali cumulativi: calcola automaticamente il numero di casi trattati in un determinato periodo e genera un documento unico pronto per la firma e la conversione in PDF/A.

---

## 11. Automazione e Bilanciamento

### Numerazione Automatica
Il sistema può gestire autonomamente il protocollo dei verbali, incrementando il numero ad ogni nuova generazione. È possibile impostare il valore di partenza o forzare un numero specifico nelle impostazioni condivise.

### Bilanciamento del Carico (Redistribuzione)
In caso di modifica del numero di code virtuali (es. aumento degli operatori), il software offre una funzione di **redistribuzione automatica** per riequilibrare istantaneamente i casi tra le nuove code, garantendo un flusso di lavoro equo ed efficiente.
