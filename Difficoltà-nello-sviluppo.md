# Rapporto sulle Difficoltà di Sviluppo - Ritmo Giornaliero

## 1. Problemi di Integrazione di Clerk

### Descrizione del Problema

È stata riscontrata una sfida significativa nel tentativo di integrare Clerk, il nostro servizio di autenticazione scelto, con il backend della nostra applicazione di monitoraggio delle abitudini. Il problema principale derivava da una discrepanza tecnologica tra l'API di Clerk e il nostro stack backend.

### Dettagli Tecnici

- **Stack Frontend**: React con Vite
- **Stack Backend**: Java Spring Boot
- **Servizio di Autenticazione**: Clerk
- **Database**: PostgreSQL

### Soluzione Tentata

Inizialmente, abbiamo dedicato molto tempo a tentare di adattare Clerk per funzionare con il nostro backend Java Spring Boot. Questo ha comportato:

1. Esplorare la documentazione di Clerk per le opzioni di integrazione con Java.
2. Tentare di utilizzare direttamente gli endpoint dell'API REST di Clerk dal nostro backend.
3. Investigare potenziali middleware o adattatori che potessero collegare Clerk con Spring Security.

### Sfide Affrontate

1. **Incompatibilità dell'API**: Il supporto principale di Clerk è orientato verso backend basati su JavaScript (Node.js, Express), rendendo difficile l'integrazione diretta con Java Spring Boot.

2. **Verifica dei Token**: Difficoltà nella verifica dei JWT (JSON Web Tokens) di Clerk sul lato Spring Boot a causa delle differenze nella struttura dei token e negli algoritmi di firma.

3. **Gestione delle Sessioni**: Incoerenze tra la gestione delle sessioni di Clerk e quella di Spring Security hanno portato a problemi di sincronizzazione.

4. **Lacune nella Documentazione**: Risorse ed esempi limitati per l'integrazione di Clerk con backend basati su Java.

### Soluzione Alternativa Implementata

Dopo tentativi infruttuosi di integrare direttamente Clerk, abbiamo adottato un approccio alternativo:

1. **Flusso di Autenticazione dell'Utente**:
   - L'utente si autentica tramite Clerk sul frontend.
   - Dopo l'autenticazione riuscita, viene effettuata una richiesta POST al nostro backend con i dati dell'utente.

2. **Gestione degli Utenti nel Backend**:
   - Implementato un meccanismo di controllo nel backend per prevenire utenti duplicati con lo stesso ID.
   - Creata un'entità utente personalizzata nel nostro database PostgreSQL per memorizzare le informazioni necessarie sugli utenti.

3. **Gestione delle Sessioni**:
   - Utilizzare Spring Security per gestire le sessioni nel backend basate sui dati dell'utente autenticato ricevuti dal frontend.

4. **Sicurezza dell'API**:
   - Implementare l'autenticazione basata su JWT per le richieste successive dal frontend al backend.

### Esempio di Codice (Pseudo-codice)

```java
@RestController
public class AuthController {

    @Autowired
    private UserService userService;

    @PostMapping("/auth/login")
    public ResponseEntity<?> authenticateUser(@RequestBody ClerkUserData clerkUserData) {
        if (userService.existsById(clerkUserData.getId())) {
            User user = userService.getById(clerkUserData.getId());
            // Aggiorna le informazioni dell'utente se necessario
        } else {
            User newUser = new User(clerkUserData);
            userService.save(newUser);
        }
        
        // Genera il token JWT
        String token = jwtTokenProvider.generateToken(clerkUserData.getId());
        
        return ResponseEntity.ok(new AuthResponse(token));
    }
}
```

### Prossimi Passi

1. **Gestione Robusta degli Utenti**: Migliorare il meccanismo di controllo degli utenti per gestire casi limite e potenziali condizioni di gara.

2. **Integrazione della Gestione delle Abitudini**: Procedere con l'implementazione delle azioni per le abitudini, garantendo controlli di autorizzazione adeguati utilizzando il nuovo sistema di autenticazione.

3. **Audit di Sicurezza**: Condurre un audit di sicurezza approfondito del nuovo flusso di autenticazione per garantire che rispetti le migliori pratiche e non introduca vulnerabilità.

4. **Test delle Prestazioni**: Valutare l'impatto sulle prestazioni del nuovo processo di autenticazione, specialmente per carichi elevati di utenti.

5. **Documentazione**: Aggiornare la documentazione del progetto per riflettere il nuovo flusso di autenticazione e eventuali modifiche all'API.

## Conclusione

Sebbene l'integrazione di Clerk abbia posto sfide significative a causa delle discrepanze tecnologiche, la soluzione alternativa fornisce una via praticabile. Ci consente di sfruttare l'autenticazione user-friendly di Clerk sul frontend mantenendo il controllo sui dati degli utenti e sulle sessioni nel nostro backend. Questo approccio, pur richiedendo uno sforzo di sviluppo aggiuntivo, offre maggiore flessibilità e si allinea meglio con la nostra architettura backend esistente.