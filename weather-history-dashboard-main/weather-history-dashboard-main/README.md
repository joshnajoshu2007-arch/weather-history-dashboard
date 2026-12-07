# Weather History Dashboard

## Descrizione

Progetto realizzato come assignment per **Innovhead**.
L’applicazione consente di visualizzare le **statistiche storiche delle temperature** di una città, sfruttando le API di Open Meteo, con la **possibilità di osservare le temperature medie storiche** selezionando una data di partenza e una di fine.

Il progetto richiedeva l'uso di **Laravel** (scelta che avrei comunque fatto spontaneamente), e per me è stata un'ottima occasione per rimettermi alla prova dopo circa un anno e mezzo senza utilizzarlo.
Ho cercato di prestare particolare attenzione alla **pulizia del codice**, **commenti chiari e descrittivi**, **usabilità** e **presentazione grafica** tenendo conto del tempo a disposizione e della scadenza.

---

## Scelte progettuali

* **Laravel come framework**: era richiesto dall’assignment, ma è una scelta che condivido pienamente. Mi ha permesso di organizzare il codice in **MVC**, centralizzare la validazione (con **FormRequest**) e integrare facilmente la **cache**.
* **Open-Meteo API**: anch’esse richieste dall’assignment. Le ho utilizzate per ottenere i dati storici delle temperature, lavorando sulla normalizzazione e la persistenza dei dati nel database.
* **Bootstrap 5**: adottato per la parte di UI/UX, sfruttando le sue classi per una grafica pulita e responsive. Riconosco che ci siano margini di miglioramento sia nell’uso delle classi sia nella gestione della parte responsive.
* **Chart.js**: il suo utilizzo era suggerito, ma avevo già avuto occasione di lavorarci nella mia ultima esperienza lavorativa per integrare grafici in applicazioni web. Si è confermata una libreria leggera e immediata per rappresentare le medie giornaliere in modo chiaro e interattivo.
* **Persistenza nel database**: i dati ricevuti dall’API vengono salvati nel DB locale (`weather_records`), che di fatto agisce già come una cache.
* **Caching lato server (extra)**: ho aggiunto anche un layer di caching tramite Laravel per evitare chiamate duplicate e migliorare i tempi di risposta. Non era strettamente necessario, ma l’ho inserito per dimostrare attenzione alle performance e conoscenza degli strumenti messi a disposizione dal framework.
* **Card trasparenti e overlay scuro**: scelte grafiche per garantire leggibilità su sfondo stagionale senza sacrificare l’estetica, riflettendo anche il mio gusto personale.

---

## Scelte del codice

* **Controller leggeri**: ho cercato di non appesantirli con troppa logica, limitandomi a farli gestire il flusso tra richiesta, servizio e vista.
* **Service dedicato (OpenMeteoService)**: invece di scrivere tutto nei controller, ho preferito creare un servizio separato che si occupa delle chiamate all’API, della normalizzazione dei dati e del salvataggio nel database. In questo modo il codice rimane più ordinato e facile da mantenere.
* **Model Eloquent**: li ho usati per rappresentare le entità principali (`City`, `WeatherRecord`) e sfruttare le relazioni offerte da Laravel in maniera naturale.
* **View Blade**: con Blade e Bootstrap ho potuto mantenere le viste abbastanza pulite, evitando di mischiare logica e interfaccia.
* **Commenti**: ho dato molta importanza a commenti chiari e descrittivi, così che anche chi non conosce il progetto possa orientarsi facilmente nel codice.

---

## Funzionalità implementate

* **Ricerca città**: tramite un form è possibile inserire il nome della città da analizzare.
* **Intervallo di date personalizzabile**: l’utente può scegliere una data di inizio e una di fine; se lasciate vuote, l’app mostra gli ultimi 7 giorni.
* **Statistiche principali**: per l’intervallo selezionato vengono calcolate media, minima e massima delle temperature.
* **Grafico interattivo**: le medie giornaliere vengono rappresentate con un grafico a barre, così da rendere più immediata la lettura dei dati.
* **Tabella dei dettagli**: sotto al grafico è possibile visualizzare una tabella con i valori giorno per giorno. Ho aggiunto un toggle per mostrarla o nasconderla a piacere.
* **Cache**: per evitare chiamate ripetute e velocizzare l’applicazione, i risultati vengono messi in cache e/o salvati nel database.

---

## Validazione dei dati

Per la validazione ho usato una **FormRequest dedicata** (`DashboardRequest`), così da tenere i controller più puliti.

* Ho reso il campo **città** obbligatorio solo quando il form viene inviato, mentre al primo caricamento può restare vuoto.
* Ho aggiunto una **regex** per permettere solo lettere, spazi, apostrofi, trattini e punti, evitando nomi scritti male (es. punteggiatura ripetuta o all’inizio/fine).
* Le **date** sono opzionali, ma devono essere in formato `YYYY-MM-DD`. In più, se entrambe sono presenti, verifico che la data di inizio non sia successiva a quella di fine.
* Ho personalizzato i **messaggi di errore** per renderli chiari e comprensibili.

In questo modo l’input dell’utente viene sempre pulito e coerente.

---

## Funzionalità extra

* **UI migliorata** con card “vetro” semitrasparenti, overlay scuro e testi leggibili.
* **Responsive design** per adattarsi anche su mobile.
* **Toggle tabella dati**: possibilità di mostrare/nascondere i dati dettagliati.
* **Colori dinamici nel grafico**: sfumatura blu → arancione → rosso in base alla temperatura.
  *(c’è comunque margine per migliorare ulteriormente la scelta dei colori)*

---

## Struttura progetto

* `app/Services/OpenMeteoService.php` → contiene la logica per le chiamate alle API, la normalizzazione dei dati e la gestione della cache.
* `resources/views/dashboard.blade.php` → la vista principale con form di ricerca, statistiche, grafico e tabella.
* `resources/js/chart.js` → logica per la generazione del grafico con Chart.js.
* `resources/js/app.js` → script per le interazioni frontend (toggle tabella, scroll automatico).
* `resources/css/app.css` → stili custom (overlay, card semitrasparenti, piccoli miglioramenti grafici).

---

## Installazione e Setup

1. **Clona la repository**:

   ```bash
   git clone https://github.com/FabioCostantino84/weather-history-dashboard.git
   cd weather-history-dashboard
   ```

2. **Installa le dipendenze**:

   ```bash
   composer install
   npm install
   ```

3. **Configura l'ambiente**:

   * Copia `.env.example` in `.env`
   * Apri `.env` e aggiorna i parametri del database (`DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`)
   * Crea il database:

     ```bash
     mysql -u root -p -e "CREATE DATABASE weather_dashboard;"
     ```
   * Genera la chiave e avvia le migrazioni:

     ```bash
     php artisan key:generate 
     php artisan migrate
     ```

4. **Avvia l'applicazione**:

   * Avvio del backend Laravel:

     ```bash
     php artisan serve
     ```
   * Avvio del frontend con Vite:

     ```bash
     npm run dev
     ```

---

## Demo

**Durante la demo intendo mostrare**:

1. La navigazione dell’applicazione: ricerca città, selezione date, statistiche e grafici.

   * In questa parte evidenzierò anche i controlli implementati nella **FormRequest** (`DashboardRequest`), come la validazione del nome città, il formato e la coerenza delle date, e i messaggi di errore personalizzati.
2. Le API implementate e come vengono utilizzate per recuperare i dati storici.
3. Le principali scelte progettuali (organizzazione in MVC, validazione, caching e UI).

---

*Questo progetto è stato sviluppato a scopo didattico come assignment per Innovhead.*

---