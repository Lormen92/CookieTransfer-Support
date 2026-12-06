# Contributing – Cookie Transfer

⚠️ **NOTA IMPORTANTE:** Il repository di Cookie Transfer è **privato** e attualmente **non accettiamo contributi esterni** per lo sviluppo o miglioramento dell'estensione.

Tuttavia, apprezziamo il vostro interesse e feedback!

---

## 🇮🇹 ITALIANO

### Come Contattarci

Se desideri segnalare un bug, suggerire una funzionalità o fornire feedback, puoi contattare lo sviluppatore attraverso:

- **GitHub Issues:** [Lormen92/CookieTransfer-Support - Issues](https://github.com/Lormen92/CookieTransfer-Support/issues)
- **Email:** Consulta la [Privacy Policy](./PRIVACY_POLICY.md) per l'indirizzo di contatto

### Non Accettiamo Pull Requests

Il repository sorgente è privato e **non accettiamo pull requests** per il codice. Se hai un'idea o una correzione:

1. ✅ **Apri un issue** per segnalare il problema
2. ✅ **Descrivi la soluzione** che suggerisci
3. ⏳ **Aspetta il feedback** dallo sviluppatore
4. ❌ **Non inviare PR non richieste** – non verranno considerate

### Cosa Puoi Fare

#### 🐛 Segnalare Bug

Se trovi un bug, apri un issue con:

1. **Titolo descrittivo** del problema
2. **Descrizione dettagliata** di cosa non funziona
3. **Versione di Chrome** e sistema operativo
4. **Passi per riprodurre** il bug
5. **Comportamento atteso** vs **comportamento effettivo**
6. **Screenshot o video** (se applicabile)

**Esempio:**
```
Titolo: Cookie non viene importato se il path è vuoto

Descrizione:
Quando importo un file JSON con un cookie che non ha un path definito,
l'importazione fallisce con un errore di validazione.

Browser: Chrome 120.0.6099.129
OS: Windows 11

Passi per riprodurre:
1. Crea un file JSON con un cookie senza path
2. Apri Cookie Transfer
3. Premi "Importa"
4. Seleziona il file JSON

Comportamento atteso: Il cookie viene importato e il path viene impostato a "/"
Comportamento effettivo: Errore di validazione
```

#### 💡 Suggerire Miglioramenti

Se hai un'idea per una nuova funzionalità, apri un issue con:

1. **Titolo descrittivo** della funzionalità
2. **Descrizione del caso d'uso** – Perché serve?
3. **Comportamento desiderato** – Come dovrebbe funzionare?
4. **Esempi** o mockup se possibile

**Esempio:**
```
Titolo: Aggiungere filtro per domain nel form di creazione

Descrizione:
Quando creo un cookie, mi piacerebbe avere un autocomplete del domain
basato sui domain del cookie già presenti nel browser.

Caso d'uso:
Se ho molti cookie, vorrei velocemente selezionare il domain corrente
senza doverlo scrivere manualmente.

Comportamento desiderato:
1. Nel form di creazione, il campo domain mostra un dropdown con i domain disponibili
2. Posso cercare un domain scrivendo caratteri
3. Posso comunque inserire un domain custom se lo desidero
```

#### 📝 Feedback sulla Documentazione

Se trovi errori o imprecisioni nella documentazione:

1. Apri un issue descrivendo l'errore
2. Suggerisci il testo corretto se possibile
3. Indica quale documento ha l'errore

#### ⭐ Condividere il Feedback

Se ami Cookie Transfer, puoi:

- ⭐ **Lascia una stella su GitHub** per mostrare il tuo supporto
- 📢 **Condividi l'estensione** con amici e colleghi
- 🌟 **Lascia una recensione su Chrome Web Store** per aiutare altri utenti

### Cosa Non Puoi Fare

- ❌ **Inviare pull requests** per il codice (il repository è privato)
- ❌ **Creare fork pubblici** del codice sorgente
- ❌ **Distribuire versioni modificate** dell'estensione
- ❌ **Rivendicare proprietà** del codice

### Processo di Sviluppo

Lo sviluppo di Cookie Transfer è gestito dal proprietario del progetto. Dopo aver ricevuto feedback:

1. **Issue viene valutata** dallo sviluppatore
2. **Priorità viene assegnata** in base all'impatto
3. **Fix o feature viene implementata** (se approvata)
4. **Nuovo rilascio** viene pubblicato su Chrome Web Store
5. **CHANGELOG.md** viene aggiornato

Il processo può richiedere tempo – apprezziamo la pazienza!

### Licenza

Cookie Transfer è rilasciato sotto licenza MIT. Consulta il file [LICENSE](./LICENSE) per dettagli completi.

**Nota:** Anche se il codice è open source nella licenza, il repository sorgente rimane privato e accettiamo solo segnalazioni di bug e suggerimenti, non contributi di codice.

---

## 🇬🇧 ENGLISH

### How to Contact Us

If you want to report a bug, suggest a feature, or provide feedback, you can contact the developer through:

- **GitHub Issues:** [Lormen92/CookieTransfer-Support - Issues](https://github.com/Lormen92/CookieTransfer-Support/issues)
- **Email:** See the [Privacy Policy](./PRIVACY_POLICY.md) for contact information

### We Do Not Accept Pull Requests

The source repository is **private** and **we do not accept pull requests** for code contributions. If you have an idea or a fix:

1. ✅ **Open an issue** to report the problem
2. ✅ **Describe the solution** you suggest
3. ⏳ **Wait for feedback** from the developer
4. ❌ **Don't send unsolicited PRs** – they will not be considered

### What You Can Do

#### 🐛 Report Bugs

If you find a bug, open an issue with:

1. **Descriptive title** of the problem
2. **Detailed description** of what doesn't work
3. **Chrome version** and operating system
4. **Steps to reproduce** the bug
5. **Expected behavior** vs **actual behavior**
6. **Screenshot or video** (if applicable)

**Example:**
```
Title: Cookie not imported if path is empty

Description:
When I import a JSON file with a cookie that has no path defined,
the import fails with a validation error.

Browser: Chrome 120.0.6099.129
OS: Windows 11

Steps to reproduce:
1. Create a JSON file with a cookie without a path
2. Open Cookie Transfer
3. Press "Import"
4. Select the JSON file

Expected behavior: Cookie is imported and path is set to "/"
Actual behavior: Validation error
```

#### 💡 Suggest Improvements

If you have an idea for a new feature, open an issue with:

1. **Descriptive title** of the feature
2. **Description of the use case** – Why is it needed?
3. **Desired behavior** – How should it work?
4. **Examples** or mockups if possible

**Example:**
```
Title: Add domain filter in cookie creation form

Description:
When I create a cookie, I would like to have an autocomplete of the domain
based on the domains of cookies already in the browser.

Use case:
If I have many cookies, I want to quickly select the correct domain
without having to type it manually.

Desired behavior:
1. In the creation form, the domain field shows a dropdown with available domains
2. I can search for a domain by typing characters
3. I can still enter a custom domain if I want
```

#### 📝 Feedback on Documentation

If you find errors or inaccuracies in the documentation:

1. Open an issue describing the error
2. Suggest the correct text if possible
3. Indicate which document has the error

#### ⭐ Share Your Feedback

If you love Cookie Transfer, you can:

- ⭐ **Leave a star on GitHub** to show your support
- 📢 **Share the extension** with friends and colleagues
- 🌟 **Leave a review on Chrome Web Store** to help other users

### What You Cannot Do

- ❌ **Send pull requests** for code (the repository is private)
- ❌ **Create public forks** of the source code
- ❌ **Distribute modified versions** of the extension
- ❌ **Claim ownership** of the code

### Development Process

Cookie Transfer development is managed by the project owner. After receiving feedback:

1. **Issue is evaluated** by the developer
2. **Priority is assigned** based on impact
3. **Fix or feature is implemented** (if approved)
4. **New release** is published to Chrome Web Store
5. **CHANGELOG.md** is updated

The process may take time – we appreciate your patience!

### License

Cookie Transfer is released under the MIT license. See the [LICENSE](./LICENSE) file for full details.

**Note:** Although the code is open source in the license, the source repository remains private and we only accept bug reports and suggestions, not code contributions.
