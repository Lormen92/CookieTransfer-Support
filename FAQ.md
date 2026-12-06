# FAQ – Cookie Transfer

Domande frequenti e risposte su Cookie Transfer.

---

## 🇮🇹 ITALIANO

### Domande Generali

#### D: Cos'è Cookie Transfer?
**R:** Cookie Transfer è un'estensione open source per Google Chrome che ti permette di visualizzare, esportare, importare, creare, modificare e eliminare cookie del browser. Funziona completamente localmente sul tuo dispositivo senza inviare dati a server esterni.

#### D: Cookie Transfer è gratuita?
**R:** Sì, Cookie Transfer è completamente gratuita e open source. È rilasciata sotto licenza MIT, che ti permette di usarla, modificarla e distribuirla liberamente.

#### D: È sicura? I miei dati sono privati?
**R:** Sì, Cookie Transfer è completamente sicura e respetta la tua privacy:
- **Nessun dato esterno:** Tutti i dati rimangono sul tuo dispositivo
- **Nessun server:** L'estensione non ha server remoti
- **Nessuna telemetria:** Non raccogliamo dati sul tuo utilizzo
- **Open source:** Il codice è disponibile per la revisione su GitHub

Consulta la [Privacy Policy](./PRIVACY_POLICY.md) per dettagli completi.

#### D: Quali browser supporta?
**R:** Cookie Transfer è disponibile per:
- **Google Chrome** (versione 90+)
- **Chromium** e altri browser basati su Chromium (Edge, Brave, Vivaldi, etc.)

**Nota:** Non è disponibile per Firefox o Safari, poiché la sua funzionalità dipende dalle API specifiche di Chrome.

#### D: Quanto spazio occupano i file esportati?
**R:** Dipende dal numero di cookie che hai:
- Un cookie piccolo occupa circa 100-500 byte
- Un file JSON con 100 cookie occupa circa 20-50 KB
- Rispetto ai backup completi del browser, i file di Cookie Transfer sono molto leggeri

#### D: Posso usare Cookie Transfer su più computer?
**R:** Sì! Puoi:
1. Esportare i cookie da un computer
2. Copiare il file JSON
3. Importare il file su un altro computer

Questo ti permette di sincronizzare i cookie tra dispositivi.

---

### Funzionalità dei Cookie

#### D: Quali attributi del cookie posso modificare?
**R:** Puoi modificare i seguenti attributi:
- **Name** – Nome del cookie
- **Value** – Valore del cookie
- **Domain** – Dominio a cui appartiene (per cookie non-host-only)
- **Path** – Percorso del cookie (default: "/")
- **Secure** – Se il cookie è trasmesso solo via HTTPS
- **HttpOnly** – Se il cookie è accessibile solo da HTTP (non da JavaScript)
- **SameSite** – Policy SameSite (Strict, Lax, None)
- **Expiration Date** – Data di scadenza
- **Host-Only** – Se il cookie è disponibile solo per l'host specifico

#### D: Cosa significa "Host-Only"?
**R:** Un cookie host-only è disponibile solo per l'host specifico (es. `example.com`), non per i suoi sottodomini (es. `www.example.com`).

**Differenza:**
- **Host-Only:** Cookie disponibile SOLO per `example.com` (e non per `www.example.com`, `api.example.com`, etc.)
- **Non Host-Only:** Cookie disponibile per `example.com` E tutti i suoi sottodomini

#### D: Qual è la differenza tra "Domain" e "Host-Only"?
**R:**
- Se abiliti **Host-Only**, il cookie è disponibile SOLO per l'host specifico (il campo domain viene ignorato)
- Se DISABILITI **Host-Only**, il cookie è disponibile per il dominio specificato nel campo "Domain" e tutti i suoi sottodomini

Esempio su `www.example.com`:
- **Host-Only abilitato:** Cookie disponibile solo per `www.example.com`
- **Host-Only disabilitato con Domain `.example.com`:** Cookie disponibile per `www.example.com`, `api.example.com`, `example.com`, etc.

#### D: Che cos'è "Secure"?
**R:** Se abiliti "Secure", il cookie viene trasmesso solo su connessioni HTTPS protette, non su HTTP. Questo è importante per la sicurezza dei cookie sensibili come token di sessione.

#### D: Che cos'è "HttpOnly"?
**R:** Se abiliti "HttpOnly", il cookie non è accessibile da JavaScript nel browser (protetto da XSS), ma è inviato automaticamente nelle richieste HTTP. È una misura di sicurezza importante per i cookie di autenticazione.

#### D: Che cos'è "SameSite"?
**R:** SameSite controlla se il cookie viene inviato nelle richieste cross-site:
- **Strict:** Il cookie NON viene inviato in richieste cross-site (massima sicurezza)
- **Lax:** Il cookie viene inviato solo in richieste GET di navigazione (default moderno)
- **None:** Il cookie viene sempre inviato (richiede Secure=true)

Protegge da attacchi CSRF (Cross-Site Request Forgery).

#### D: Come valido il dominio di un cookie?
**R:** Il dominio di un cookie deve essere uno dei seguenti:
- **Uguale al dominio corrente:** `example.com` sulla pagina `example.com` ✅
- **Un dominio più ampio:** `.example.com` sulla pagina `www.example.com` ✅
- **Un sottodominio del dominio corrente:** `example.com` sulla pagina `www.example.com` ✅

NON può essere:
- **Un dominio più ristretto:** `www.example.com` sulla pagina `example.com` ❌
- **Un dominio completamente diverso:** `google.com` sulla pagina `example.com` ❌

#### D: Qual è la scadenza di un cookie?
**R:** Un cookie ha una data di scadenza (expirationDate). Dopo questa data, il cookie viene automaticamente eliminato dal browser:
- Se non impostata, il cookie diventa una "session cookie" e viene eliminato quando chiudi il browser
- Se impostata a una data futura, il cookie rimane fino a quella data

---

### Esportazione e Importazione

#### D: In che formato vengono esportati i cookie?
**R:** I cookie vengono esportati in formato JSON, che è un formato standard e leggibile. Puoi visualizzare il file con qualsiasi editor di testo.

Esempio:
```json
[
  {
    "name": "session_id",
    "value": "abc123xyz",
    "domain": ".example.com",
    "path": "/",
    "secure": true,
    "httpOnly": true,
    "sameSite": "Lax",
    "expirationDate": 1735689600
  }
]
```

#### D: Posso modificare il file JSON esportato?
**R:** Sì, puoi modificare il file JSON con qualsiasi editor di testo. Assicurati di:
- Mantenere il formato JSON valido
- Usare valori corretti per i campi
- Testare prima di importare

#### D: Cosa succede se importo un cookie già esistente?
**R:** Il cookie verrà sovrascritto con i valori del file importato. Se vuoi mantenere la versione originale, copia il file prima.

#### D: Posso importare cookie da altri browser?
**R:** Dipende dal formato. Chrome e Chromium usano lo stesso formato JSON che Cookie Transfer esporta, quindi è compatibile. Per altri browser (Firefox, Safari), dovrai convertire i dati nel formato JSON di Cookie Transfer.

#### D: I file esportati contengono dati sensibili?
**R:** Sì! I file esportati contengono i cookie, che possono includere:
- Token di sessione
- Credenziali di autenticazione
- Preferenze dell'utente
- Cookie di tracciamento

**Proteggi questi file:**
- Non condividerli con persone non autorizzate
- Conservali in un luogo sicuro
- Crittografali se possibile
- Eliminali quando non più necessari

#### D: Come elimino un file esportato?
**R:** Come per qualsiasi file sul tuo dispositivo:
1. Apri il file manager (Esplora Risorse su Windows)
2. Individua il file JSON
3. Elimina il file (o spostalo nel cestino)

Puoi anche sovrascriverlo più volte prima di eliminarlo per essere sicuro.

---

### Personalizzazione

#### D: Come cambio il tema (dark/light)?
**R:** 
1. Apri Cookie Transfer
2. Clicca sull'icona di menu (tre linee) in alto a destra
3. Seleziona "Preferenze"
4. Cambia il tema a "Dark" o "Light"

Le preferenze vengono salvate automaticamente.

#### D: Come cambio la lingua?
**R:**
1. Apri Cookie Transfer
2. Clicca sull'icona di menu (tre linee) in alto a destra
3. Seleziona "Preferenze"
4. Cambia la lingua a "Italiano" o "English"

Le preferenze vengono salvate automaticamente.

#### D: Le preferenze vengono sincronizzate tra dispositivi?
**R:** No. Le preferenze vengono salvate localmente sul tuo dispositivo. Se utilizzi Cookie Transfer su più computer, dovrai impostare le preferenze su ogni dispositivo separatamente.

---

### Troubleshooting

#### D: Cookie Transfer non funziona. Cosa faccio?
**R:** Prova questi step:

1. **Ricarica l'estensione:**
   - Vai a `chrome://extensions/`
   - Disabilita e riabilita Cookie Transfer

2. **Verifica il browser:**
   - Assicurati di usare Chrome, Chromium o un browser compatibile
   - Aggiorna il browser all'ultima versione

3. **Cancella la cache:**
   - Vai a Impostazioni > Privacy e sicurezza
   - Cancella i dati di navigazione

4. **Disinstalla e reinstalla:**
   - Vai a `chrome://extensions/`
   - Clicca su "Rimuovi" per Cookie Transfer
   - Reinstalla l'estensione da Chrome Web Store

5. **Segnala il bug:**
   - Se il problema persiste, apri un issue su [GitHub](https://github.com/Lormen92/CookieTransfer-Support/issues)
   - Includi il messaggio di errore e i dettagli del tuo sistema

#### D: Non riesco a creare un cookie. Perché?
**R:** Verifiche comuni:
- **Domain non valido:** Il domain deve essere accessibile dalla pagina corrente
- **Campi obbligatori mancanti:** Verifica di aver compilato Name, Value, etc.
- **Formato non valido:** Controlla che i campi abbiano il formato corretto

Consulta la sezione "Validazione del Domain" sopra per maggiori dettagli.

#### D: Dopo l'importazione, i cookie non appaiono. Perché?
**R:** Verifiche comuni:
- **Domain non valido:** Il dominio potrebbe non essere accessibile
- **Formato JSON non valido:** Verifica che il file JSON sia ben formato
- **Versione Chrome obsoleta:** Aggiorna Chrome all'ultima versione

Prova ad importare il file in una seconda volta e controlla se compaiono errori.

#### D: Cookie Transfer utilizza i miei dati per scopi di tracciamento?
**R:** No, assolutamente no. Cookie Transfer:
- Non raccoglie dati sul tuo utilizzo
- Non ha server remoti
- Non integra servizi di analitiche
- Non condivide dati con terzi

Consulta la [Privacy Policy](./PRIVACY_POLICY.md) per garantie complete.

#### D: Dove segnalo un bug o suggerisco una funzionalità?
**R:** Usa il repository GitHub:
- **Bug report:** [GitHub Issues](https://github.com/Lormen92/CookieTransfer-Support/issues)
- **Feature request:** [GitHub Discussions](https://github.com/Lormen92/CookieTransfer-Support/discussions) o Issues
- **Contatto diretto:** Consulta la [Privacy Policy](./PRIVACY_POLICY.md) per info di contatto

---

## 🇬🇧 ENGLISH

### General Questions

#### Q: What is Cookie Transfer?
**A:** Cookie Transfer is an open source Chrome extension that allows you to view, export, import, create, modify, and delete browser cookies. It works entirely locally on your device without sending data to external servers.

#### Q: Is Cookie Transfer free?
**A:** Yes, Cookie Transfer is completely free and open source. It is released under the MIT license, which allows you to use, modify, and distribute it freely.

#### Q: Is it safe? Is my data private?
**A:** Yes, Cookie Transfer is completely safe and respects your privacy:
- **No external data:** All data remains on your device
- **No servers:** The extension has no remote servers
- **No telemetry:** We don't collect data about your usage
- **Open source:** The code is available for review on GitHub

Consult the [Privacy Policy](./PRIVACY_POLICY.md) for full details.

#### Q: Which browsers does it support?
**A:** Cookie Transfer is available for:
- **Google Chrome** (version 90+)
- **Chromium** and other Chromium-based browsers (Edge, Brave, Vivaldi, etc.)

**Note:** It is not available for Firefox or Safari, as its functionality depends on Chrome-specific APIs.

#### Q: How much space do exported files take up?
**A:** It depends on the number of cookies you have:
- A small cookie takes about 100-500 bytes
- A JSON file with 100 cookies takes about 20-50 KB
- Compared to full browser backups, Cookie Transfer files are very lightweight

#### Q: Can I use Cookie Transfer on multiple computers?
**A:** Yes! You can:
1. Export cookies from one computer
2. Copy the JSON file
3. Import the file on another computer

This allows you to sync cookies between devices.

---

### Cookie Functionality

#### Q: Which cookie attributes can I modify?
**A:** You can modify the following attributes:
- **Name** – Cookie name
- **Value** – Cookie value
- **Domain** – Domain the cookie belongs to (for non-host-only cookies)
- **Path** – Cookie path (default: "/")
- **Secure** – Whether the cookie is transmitted only via HTTPS
- **HttpOnly** – Whether the cookie is accessible only from HTTP (not from JavaScript)
- **SameSite** – SameSite policy (Strict, Lax, None)
- **Expiration Date** – Expiration date
- **Host-Only** – Whether the cookie is available only for the specific host

#### Q: What does "Host-Only" mean?
**A:** A host-only cookie is available only for the specific host (e.g., `example.com`), not for its subdomains (e.g., `www.example.com`).

**Difference:**
- **Host-Only:** Cookie available ONLY for `example.com` (not for `www.example.com`, `api.example.com`, etc.)
- **Non Host-Only:** Cookie available for `example.com` AND all its subdomains

#### Q: What is the difference between "Domain" and "Host-Only"?
**A:**
- If you enable **Host-Only**, the cookie is available ONLY for the specific host (the domain field is ignored)
- If you DISABLE **Host-Only**, the cookie is available for the specified domain and all its subdomains

Example on `www.example.com`:
- **Host-Only enabled:** Cookie available only for `www.example.com`
- **Host-Only disabled with Domain `.example.com`:** Cookie available for `www.example.com`, `api.example.com`, `example.com`, etc.

#### Q: What is "Secure"?
**A:** If you enable "Secure", the cookie is transmitted only over secure HTTPS connections, not HTTP. This is important for the security of sensitive cookies like session tokens.

#### Q: What is "HttpOnly"?
**A:** If you enable "HttpOnly", the cookie is not accessible from JavaScript in the browser (protected from XSS), but is automatically sent in HTTP requests. It is an important security measure for authentication cookies.

#### Q: What is "SameSite"?
**A:** SameSite controls whether the cookie is sent in cross-site requests:
- **Strict:** The cookie is NOT sent in cross-site requests (maximum security)
- **Lax:** The cookie is sent only in GET navigation requests (modern default)
- **None:** The cookie is always sent (requires Secure=true)

It protects against CSRF (Cross-Site Request Forgery) attacks.

#### Q: How do I validate a cookie domain?
**A:** A cookie's domain must be one of the following:
- **Same as the current domain:** `example.com` on page `example.com` ✅
- **A broader domain:** `.example.com` on page `www.example.com` ✅
- **A subdomain of the current domain:** `example.com` on page `www.example.com` ✅

It CANNOT be:
- **A narrower domain:** `www.example.com` on page `example.com` ❌
- **A completely different domain:** `google.com` on page `example.com` ❌

#### Q: What is a cookie's expiration?
**A:** A cookie has an expiration date (expirationDate). After this date, the cookie is automatically deleted from the browser:
- If not set, the cookie becomes a "session cookie" and is deleted when you close the browser
- If set to a future date, the cookie remains until that date

---

### Export and Import

#### Q: What format are cookies exported in?
**A:** Cookies are exported in JSON format, which is a standard and readable format. You can view the file with any text editor.

Example:
```json
[
  {
    "name": "session_id",
    "value": "abc123xyz",
    "domain": ".example.com",
    "path": "/",
    "secure": true,
    "httpOnly": true,
    "sameSite": "Lax",
    "expirationDate": 1735689600
  }
]
```

#### Q: Can I modify the exported JSON file?
**A:** Yes, you can modify the JSON file with any text editor. Make sure to:
- Keep the JSON format valid
- Use correct values for fields
- Test before importing

#### Q: What happens if I import a cookie that already exists?
**A:** The cookie will be overwritten with the values from the imported file. If you want to keep the original version, copy the file first.

#### Q: Can I import cookies from other browsers?
**A:** It depends on the format. Chrome and Chromium use the same JSON format that Cookie Transfer exports, so it is compatible. For other browsers (Firefox, Safari), you will need to convert the data to Cookie Transfer's JSON format.

#### Q: Do exported files contain sensitive data?
**A:** Yes! Exported files contain cookies, which may include:
- Session tokens
- Authentication credentials
- User preferences
- Tracking cookies

**Protect these files:**
- Don't share them with unauthorized people
- Keep them in a secure location
- Encrypt them if possible
- Delete them when no longer needed

#### Q: How do I delete an exported file?
**A:** Like any file on your device:
1. Open File Manager (File Explorer on Windows)
2. Locate the JSON file
3. Delete the file (or move it to trash)

You can also overwrite it multiple times before deletion to be safe.

---

### Customization

#### Q: How do I change the theme (dark/light)?
**A:**
1. Open Cookie Transfer
2. Click the menu icon (three lines) in the top right
3. Select "Preferences"
4. Change the theme to "Dark" or "Light"

Preferences are saved automatically.

#### Q: How do I change the language?
**A:**
1. Open Cookie Transfer
2. Click the menu icon (three lines) in the top right
3. Select "Preferences"
4. Change the language to "Italiano" or "English"

Preferences are saved automatically.

#### Q: Are preferences synced across devices?
**A:** No. Preferences are saved locally on your device. If you use Cookie Transfer on multiple computers, you will need to set preferences on each device separately.

---

### Troubleshooting

#### Q: Cookie Transfer doesn't work. What do I do?
**A:** Try these steps:

1. **Reload the extension:**
   - Go to `chrome://extensions/`
   - Disable and re-enable Cookie Transfer

2. **Verify your browser:**
   - Make sure you're using Chrome, Chromium, or a compatible browser
   - Update your browser to the latest version

3. **Clear the cache:**
   - Go to Settings > Privacy and security
   - Clear browsing data

4. **Uninstall and reinstall:**
   - Go to `chrome://extensions/`
   - Click "Remove" for Cookie Transfer
   - Reinstall the extension from Chrome Web Store

5. **Report the bug:**
   - If the problem persists, open an issue on [GitHub](https://github.com/Lormen92/CookieTransfer-Support/issues)
   - Include the error message and details about your system

#### Q: I can't create a cookie. Why?
**A:** Common checks:
- **Invalid domain:** The domain must be accessible from the current page
- **Missing required fields:** Check that you have filled in Name, Value, etc.
- **Invalid format:** Check that fields have the correct format

See the "Domain Validation" section above for more details.

#### Q: After import, the cookies don't appear. Why?
**A:** Common checks:
- **Invalid domain:** The domain may not be accessible
- **Invalid JSON format:** Verify that the JSON file is well-formed
- **Outdated Chrome version:** Update Chrome to the latest version

Try importing the file a second time and check for errors.

#### Q: Does Cookie Transfer use my data for tracking purposes?
**A:** No, absolutely not. Cookie Transfer:
- Does not collect data about your usage
- Has no remote servers
- Does not integrate analytics services
- Does not share data with third parties

Consult the [Privacy Policy](./PRIVACY_POLICY.md) for full guarantees.

#### Q: Where do I report a bug or suggest a feature?
**A:** Use the GitHub repository:
- **Bug report:** [GitHub Issues](https://github.com/Lormen92/CookieTransfer-Support/issues)
- **Feature request:** [GitHub Discussions](https://github.com/Lormen92/CookieTransfer-Support/discussions) or Issues
- **Direct contact:** See the [Privacy Policy](./PRIVACY_POLICY.md) for contact info

---

**© 2026 Cookie Transfer. All rights reserved.**
