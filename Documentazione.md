# Applicazione Ritmo Giornaliero - Architettura e Requisiti

## 1. Architettura di Base

### Architettura Front-end

- **Framework**: React con Vite
- **Libreria UI**: Bootstrap e react-bootstrap
  - Vantaggi: Design responsivo, ampia libreria di componenti, personalizzabile
- **Routing**: react-router-dom
  - Vantaggi: Routing dichiarativo, semplice routing nidificato
- **Gestione dello Stato**: Redux
  - Vantaggi: Gestione centralizzata dello stato, aggiornamenti dello stato prevedibili
- **Autenticazione**: Clerk
  - Vantaggi: Facile integrazione, supporta diversi metodi di autenticazione inclusi Google
- **Deployment**: Vercel
  - Vantaggi: Facile deployment, CI/CD automatico, buone prestazioni

### Architettura Back-end

- **Framework**: Spring Boot (Java)
  - Vantaggi: Robusto, scalabile, ampio ecosistema
- **Database**: PostgreSQL
  - Vantaggi: Struttura relazionale adatta al modello di dati, buone prestazioni, open-source
- **Sicurezza API**: JWT (JSON Web Tokens)
  - Vantaggi: Autenticazione stateless, scalabile

### Diagramma dell'Architettura di Sistema

```mermaid
graph TD
    A[Utente] -->|Interagisce con| B[App React Front-end]
    B -->|Richieste API| C[Backend Spring Boot]
    C -->|Query| D[Database PostgreSQL]
    C -->|Invia| E[Notifiche Email]
    C -->|Invia| F[Notifiche Browser]
    B -->|Autentica| G[Servizio Auth Clerk]
```

## 2. Requisiti del Prodotto

### Requisiti Funzionali

1. Autenticazione Utente
   - Registrazione tramite email o account Google
   - Accesso per sezioni protette
   - Funzionalità di logout

2. Gestione delle Abitudini
   - Creare nuove abitudini con nome, frequenza e promemoria
   - Modificare abitudini esistenti
   - Eliminare abitudini
   - Segnare abitudini come completate
   - Ordinare e nascondere abitudini completate

3. Pianificazione delle Routine
   - Impostare routine ricorrenti (giornaliere, settimanali, giorni specifici)
   - Coinvolgere altri utenti nelle routine

4. Sistema di Notifiche
   - Inviare notifiche periodiche basate sulle routine definite
   - Notifiche del browser per il monitoraggio delle attività
   - Notifiche email per gli utenti coinvolti

5. Monitoraggio dei Progressi
   - Monitorare il completamento delle singole attività
   - Visualizzare grafici dei progressi (giornalieri, settimanali, mensili)

6. Reportistica
   - Generare report sul seguito delle abitudini (giornalieri, settimanali, mensili)

7. Interfaccia Utente
   - Implementare la modalità scura
   - Supportare più lingue

### Requisiti Non Funzionali

1. Prestazioni
   - Tempo di caricamento della pagina < 2 secondi
   - Tempo di risposta dell'API < 200ms per il 95% delle richieste

2. Scalabilità
   - Supportare fino a 100.000 utenti simultanei
   - Capacità di scalabilità orizzontale sia per il front-end che per il back-end

3. Sicurezza
   - Implementare HTTPS per tutte le comunicazioni
   - Utilizzare JWT per l'autenticazione sicura dell'API
   - Crittografare i dati sensibili degli utenti nel database
   - Implementare il rate limiting per prevenire abusi

4. Manutenibilità
   - Seguire i principi del clean code e le best practice
   - Implementare test unitari e di integrazione completi
   - Utilizzare Git per il controllo di versione con una chiara strategia di branching
   - Documentare gli endpoint dell'API e i componenti principali
## 3. Requisiti dei Dati

### Creazione dei Dati

1. Tabella Utenti
   - Campi: id, username, email, hashed_password, created_at, updated_at

2. Tabella Abitudini
   - Campi: id, user_id (FK), name, frequency, reminder_time, created_at, updated_at

3. Tabella Log delle Abitudini
   - Campi: id, habit_id (FK), completed_at

4. Tabella Notifiche
   - Campi: id, user_id (FK), habit_id (FK), message, scheduled_at, sent_at

### Modifica dei Dati

1. Tabella Users
   - Consentire aggiornamenti a username, email e password
   - Tracciare l'ultimo tempo di aggiornamento

2. Tabella Habits
   - Consentire aggiornamenti a name, frequency e reminder_time
   - Tracciare l'ultimo tempo di aggiornamento

3. Tabella Habits Logs
   - Consentire l'aggiornamento dello stato di completamento e del tempo

4. Tabella Notifications
   - Consentire l'aggiornamento del tempo programmato e del messaggio

### Eliminazione dei Dati

1. Tabella Users
   - Implementare la cancellazione soft per mantenere l'integrità referenziale
   - Opzione di cancellazione definitiva con eliminazione a cascata dei dati associati

2. Tabella Habits
   - Consentire la cancellazione individuale delle abitudini
   - Eliminazione a cascata dei log delle abitudini e delle notifiche associate

3. Tabella Habits Logs
   - Consentire la cancellazione delle singole voci di log

4. Tabella Notifications
   - Consentire la cancellazione delle notifiche inviate dopo un certo periodo

### Diagramma del Modello dei Dati

```mermaid
erDiagram
    USERS ||--o{ HABITS : creates
    NOTIFICATIONS ||--o{ USERS : receives
    HABITS ||--o{ NOTIFICATIONS : generates

    USERS {
        string id
        string email
        datetime created_at
        datetime updated_at
    }

    HABITS {
        int id
        string name
        enum frequency
        bool reminder
        bool completed
        datetime created_at
        datetime updated_at
        string user_id
    }


    NOTIFICATIONS {
        int id
        string user_id
        int habit_id
        string message
        datetime scheduled_at
        datetime sent_at
    }
```

Questa suddivisione completa copre l'architettura di base, i requisiti del prodotto e i requisiti dei dati per la tua applicazione di monitoraggio delle abitudini. L'architettura sfrutta le tecnologie specificate e i requisiti sono adattati per soddisfare le esigenze del progetto, considerando prestazioni, scalabilità, sicurezza e manutenibilità.