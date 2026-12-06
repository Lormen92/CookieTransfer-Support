# Cookie Transfer – Privacy Policy

**Ultimo aggiornamento:** 6 dicembre 2026  
**Versione:** 1.0

---

## 🇮🇹 ITALIANO

### 1. Introduzione

Cookie Transfer è un'estensione per Google Chrome progettata per consentire agli utenti di visualizzare, esportare, importare e gestire i cookie del browser in modo semplice e intuitivo.

La tutela della privacy è un principio fondamentale di questo progetto. L'estensione è stata realizzata per operare esclusivamente in locale sul dispositivo dell'utente, garantendo che nessun dato gestito viene trasmesso a server esterni o infrastrutture di terzi.

### 2. Dati Trattati

Cookie Transfer accede e tratta le seguenti categorie di informazioni:

#### Cookie del Browser
- Nomi e valori dei cookie
- Domini e percorsi associati
- Date di scadenza e attributi (Secure, HttpOnly, SameSite, Partitioned)
- Identificativi di memorizzazione (store ID)
- Flag di configurazione host-only

#### Informazioni di Configurazione Utente
- Preferenze di tema (chiaro/scuro)
- Linguaggio selezionato (italiano/inglese)
- Modalità di incolla preferita (mantenimento dominio originale o adattamento)
- Impostazioni di durata predefinita per i cookie persistenti

#### File di Importazione ed Esportazione
- Contenuto dei file JSON utilizzati per trasferire cookie tra dispositivi
- Dati temporanei durante operazioni di copia negli appunti

Questi dati vengono trattati **esclusivamente** per abilitare le funzionalità richieste dall'utente e per personalizzare l'esperienza d'uso.

### 3. Modalità di Trattamento e Archiviazione

#### Elaborazione Locale
Tutte le operazioni di Cookie Transfer sono eseguite in locale sul dispositivo dell'utente attraverso le API messe a disposizione da Google Chrome (APIs: `chrome.cookies`, `chrome.storage.local`, `chrome.tabs`).

L'estensione **non dispone** di:
- Server backend o infrastrutture cloud
- Database remoti
- Sistemi di sincronizzazione in cloud

#### Flusso dei Dati
- **Lettura cookie:** accesso diretto all'archivio cookie del browser
- **Esportazione:** generazione di file JSON locale nel dispositivo dell'utente
- **Importazione:** lettura locale di file JSON dal dispositivo dell'utente
- **Modifica cookie:** applicazione diretta delle modifiche alle API del browser
- **Preferenze utente:** memorizzazione locale tramite `chrome.storage.local`

**Nessun dato viene trasmesso a sistemi esterni.**

### 4. Comunicazione a Terzi

Cookie Transfer **non**:
- Vende, condivide, comunica o trasferisce dati a terzi
- Integra servizi di analisi o telemetria (Google Analytics, Mixpanel, etc.)
- Utilizza sistemi pubblicitari
- Contatta server remoti per l'elaborazione dei cookie
- Sincronizza dati con infrastrutture cloud
- Trasmette informazioni allo sviluppatore
- Raccolge dati di utilizzo

**Nessuna comunicazione con parti esterne avviene.**

### 5. Dati Sensibili nei Cookie

Cookie Transfer potrebbe accedere a cookie contenenti:
- Token di sessione e autenticazione
- Informazioni personali
- Dati finanziari

Questi dati rimangono **interamente sotto il controllo dell'utente** e non vengono:
- Visualizzati al di fuori del browser dell'utente
- Registrati in log
- Trasmessi a terzi
- Archiviati su server esterni

### 6. Conservazione e Cancellazione dei Dati

#### File Esportati
I file esportati rimangono sotto il controllo esclusivo dell'utente. L'estensione non:
- Conserva copie dei file esportati
- Monitora i file dopo l'esportazione
- Accede ai file dopo la generazione

#### Preferenze Locali
Le preferenze dell'utente (tema, lingua, modalità incolla) sono archiviate in `chrome.storage.local` e rimangono sul dispositivo fino alla disinstallazione dell'estensione.

#### Disinstallazione
La disinstallazione dell'estensione comporta:
- Cancellazione automatica delle preferenze locali
- Nessun impatto sui cookie del browser (rimangono nel browser)
- Nessun accesso a dati precedentemente elaborati

### 7. Sicurezza e Responsabilità dell'Utente

#### Sicurezza della Trasmissione
Poiché tutti i dati sono elaborati localmente, non è necessario trasmettere informazioni sensibili attraverso connessioni di rete.

#### Gestione Responsabile dei File Esportati
I file esportati possono contenere informazioni sensibili (token di sessione, dati personali). L'utente è responsabile di:
- Conservare i file esportati in luogo sicuro
- Non condividere i file con persone non autorizzate
- Eliminare i file quando non più necessari
- Proteggere l'accesso al dispositivo su cui risiedono i file

#### Limitazioni della Responsabilità dello Sviluppatore
Lo sviluppatore **non è responsabile** di:
- Uso improprio o non autorizzato di file esportati
- Perdita o furto di file esportati
- Danni derivanti dalla condivisione non autorizzata di file
- Accesso non autorizzato al dispositivo dell'utente

### 8. Servizi e Piattaforme di Terzi

#### Google Chrome
Cookie Transfer dipende da Google Chrome. L'uso di Chrome rimane soggetto alla [Privacy Policy di Google Chrome](https://www.google.com/chrome/privacy/).

#### Siti Web Visitati
I cookie sono creati e gestiti dai siti web visitati. Cookie Transfer non è responsabile di:
- Modalità di creazione dei cookie da parte dei siti
- Contenuto dei cookie
- Utilizzo dei cookie da parte dei siti
- Conformità dei siti alla normativa sulla privacy

### 9. Conformità Normativa

#### GDPR (Regolamento UE 2016/679)
Cookie Transfer è conforme al GDPR in quanto:
- Processa dati esclusivamente a richiesta dell'utente
- Non esegue elaborazione automatizzata
- Non condivide dati con terzi
- Consente il controllo completo sui dati
- Non esegue profilazione

#### Normativa Italiana (Codice della Privacy - D.Lgs. 196/2003)
L'estensione è conforme alla normativa italiana sulla protezione dei dati personali.

### 10. Diritti dell'Utente

L'utente ha i seguenti diritti:
- **Accesso:** accedere a qualsiasi dato elaborato (attraverso le funzionalità di esportazione)
- **Rettifica:** modificare o eliminare cookie attraverso l'interfaccia dell'estensione
- **Cancellazione:** eliminare cookie o disinstallare l'estensione
- **Portabilità:** esportare cookie in formato JSON standard

Poiché l'estensione non conserva dati centralmente e non effettua profilazione, molti diritti GDPR non sono applicabili nella pratica (ad esempio, diritto all'oblio per i dati conservati localmente dal browser).

### 11. Modifiche alla Privacy Policy

La presente informativa può essere aggiornata nel tempo per:
- Riflettere modifiche alle funzionalità dell'estensione
- Adeguarsi a nuove normative sulla privacy
- Migliorare la chiarezza e la completezza

Le modifiche sostanziali saranno comunicate attraverso:
- Aggiornamenti nella pagina ufficiale dell'estensione
- Note di rilascio nelle versioni dell'estensione

L'utilizzo continuato dell'estensione dopo la pubblicazione di modifiche costituisce accettazione della versione aggiornata.

### 12. Contatti

Per domande, richieste o chiarimenti relativi alla presente Privacy Policy:

**GitHub:** [Lormen92/CookieTransfer-Support](https://github.com/Lormen92/CookieTransfer-Support)

**Segnalazione problemi di privacy:** Aprire un issue nel repository GitHub Support con tag `[privacy]`

---

## 🇬🇧 ENGLISH

### 1. Introduction

Cookie Transfer is a Google Chrome extension designed to allow users to view, export, import, and manage browser cookies in a simple and intuitive way.

Privacy protection is a fundamental principle of this project. The extension has been built to operate exclusively locally on the user's device, ensuring that no processed data is transmitted to external servers or third-party infrastructure.

### 2. Data Processed

Cookie Transfer accesses and processes the following categories of information:

#### Browser Cookies
- Cookie names and values
- Associated domains and paths
- Expiration dates and attributes (Secure, HttpOnly, SameSite, Partitioned)
- Storage identifiers (store ID)
- Host-only configuration flags

#### User Configuration Information
- Theme preferences (light/dark)
- Language selection (Italian/English)
- Preferred paste mode (preserve original domain or adapt)
- Default duration settings for persistent cookies

#### Import and Export Files
- Contents of JSON files used to transfer cookies between devices
- Temporary data during clipboard copy operations

This data is processed **exclusively** to enable the functionality requested by the user and to personalize the user experience.

### 3. Data Processing and Storage

#### Local Processing
All Cookie Transfer operations are executed locally on the user's device through APIs provided by Google Chrome (APIs: `chrome.cookies`, `chrome.storage.local`, `chrome.tabs`).

The extension does **not operate**:
- Backend servers or cloud infrastructure
- Remote databases
- Cloud synchronization systems

#### Data Flow
- **Cookie reading:** direct access to the browser's cookie storage
- **Export:** local JSON file generation on the user's device
- **Import:** local JSON file reading from the user's device
- **Cookie modification:** direct application of changes through browser APIs
- **User preferences:** local storage via `chrome.storage.local`

**No data is transmitted to external systems.**

### 4. Data Sharing with Third Parties

Cookie Transfer does **not**:
- Sell, share, disclose, or transfer data to third parties
- Integrate analytics or telemetry services (Google Analytics, Mixpanel, etc.)
- Use advertising systems
- Contact remote servers for cookie processing
- Synchronize data with cloud infrastructure
- Transmit information to the developer
- Collect usage data

**No communication with external parties occurs.**

### 5. Sensitive Data in Cookies

Cookie Transfer may access cookies containing:
- Session and authentication tokens
- Personal information
- Financial data

This data remains **entirely under the user's control** and is not:
- Viewed outside the user's browser
- Logged or recorded
- Transmitted to third parties
- Stored on external servers

### 6. Data Retention and Deletion

#### Exported Files
Exported files remain under the exclusive control of the user. The extension does not:
- Store copies of exported files
- Monitor files after export
- Access files after generation

#### Local Preferences
User preferences (theme, language, paste mode) are stored in `chrome.storage.local` and remain on the device until the extension is uninstalled.

#### Uninstallation
Uninstalling the extension results in:
- Automatic deletion of local preferences
- No impact on browser cookies (they remain in the browser)
- No access to previously processed data

### 7. Security and User Responsibility

#### Transmission Security
Since all data is processed locally, there is no need to transmit sensitive information over network connections.

#### Responsible Handling of Exported Files
Exported files may contain sensitive information (session tokens, personal data). The user is responsible for:
- Storing exported files in a secure location
- Not sharing files with unauthorized individuals
- Deleting files when no longer needed
- Protecting access to the device where files reside

#### Limitation of Developer Liability
The developer is **not responsible** for:
- Improper or unauthorized use of exported files
- Loss or theft of exported files
- Damages resulting from unauthorized sharing of files
- Unauthorized access to the user's device

### 8. Third-Party Services and Platforms

#### Google Chrome
Cookie Transfer depends on Google Chrome. Use of Chrome remains subject to [Google Chrome's Privacy Policy](https://www.google.com/chrome/privacy/).

#### Visited Websites
Cookies are created and managed by visited websites. Cookie Transfer is not responsible for:
- How websites create cookies
- Cookie contents
- How websites use cookies
- Websites' compliance with privacy regulations

### 9. Regulatory Compliance

#### GDPR (EU Regulation 2016/679)
Cookie Transfer complies with the GDPR because:
- It processes data exclusively at the user's request
- It performs no automated processing
- It does not share data with third parties
- It enables complete user control over data
- It performs no profiling

#### Italian Regulation (Privacy Code - D.Lgs. 196/2003)
The extension complies with Italian personal data protection regulations.

### 10. User Rights

Users have the following rights:
- **Access:** access any data processed (through export functionality)
- **Rectification:** modify or delete cookies through the extension interface
- **Erasure:** delete cookies or uninstall the extension
- **Data portability:** export cookies in standard JSON format

Since the extension does not store data centrally and performs no profiling, many GDPR rights are not practically applicable (for example, the right to be forgotten for data stored locally by the browser).

### 11. Changes to This Privacy Policy

This Privacy Policy may be updated to:
- Reflect changes to extension functionality
- Adapt to new privacy regulations
- Improve clarity and completeness

Substantial changes will be communicated through:
- Updates on the extension's official page
- Release notes in extension versions

Continued use of the extension after publication of changes constitutes acceptance of the updated version.

### 12. Contact

For questions, requests, or clarifications regarding this Privacy Policy:

**GitHub:** [Lormen92/CookieTransfer-Support](https://github.com/Lormen92/CookieTransfer-Support)

**Privacy issue reporting:** Open an issue in the GitHub Support repository with tag `[privacy]`

---

**© 2026 Cookie Transfer. All rights reserved.**
