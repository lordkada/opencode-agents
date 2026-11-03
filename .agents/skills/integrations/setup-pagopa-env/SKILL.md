---
name: Setup Credenziali PagoPA (.env)
description: Guida interattiva passo-passo per creare, configurare e testare il file .env con le credenziali aziendali PagoPA (Slack session token, Gmail App Password IMAP, Fellow API Key). Usa questa skill al primo avvio o quando un'integrazione restituisce errori di autenticazione.
---

# Skill: Setup Guidato Credenziali Aziendali (`.env`)

Procedura standard riutilizzabile in qualsiasi progetto OpenCode per accompagnare l'utente nella configurazione iniziale (o nel rinnovo) delle credenziali aziendali **Slack**, **Gmail** e **Fellow**.

## Quando usare questa skill
1. L'utente chiede di fare il **setup iniziale**, **configurare il progetto**, **configurare `.env`** o **aggiornare i token**.
2. Il file `.env` non esiste nella cartella di progetto (è presente solo `.env.template`).
3. Una delle integrazioni (`slack-pagopa`, `gmail-imap`, `fellow-notes`) fallisce l'autenticazione perché un valore in `.env` è un placeholder (`inserisci-qui...`, `nome.cognome@pagopa.it`, `xxxx...`) oppure è scaduto (`invalid_auth`).

## Regole di sicurezza
- **Non stampare mai in chiaro** token o password già presenti in `.env`.
- Verifica sempre che `.gitignore` contenga `.env` così che nessun secret possa essere committato per errore su Git.
- Procedi **un passo alla volta** (verifica stato → Slack → Gmail → Fellow), attendendo la risposta dell'utente tra un passo e l'altro e testando subito ogni integrazione appena configurata.

---

## Helper standard di caricamento `.env` (portabile)
Tutti gli script usano la ricerca del file `.env` nella directory di lavoro corrente (`./.env`), con fallback su `/work/.env` o `~/.config/opencode/.env`:

```python
import os

def find_env_path():
    for candidate in [".env", "/work/.env", os.path.expanduser("~/.config/opencode/.env")]:
        if os.path.exists(candidate):
            return candidate
    return ".env"

def load_env():
    env = {}
    path = find_env_path()
    if os.path.exists(path):
        with open(path) as f:
            for line in f:
                line = line.strip()
                if line and not line.startswith("#") and "=" in line:
                    k, v = line.split("=", 1)
                    env[k.strip()] = v.strip().strip('"').strip("'")
    return env
```

---

## Sequenza di Setup Guidato (Passo-Passo)

### Passo 0: Verifica iniziale dello stato di `.env`
Esegui uno script Python silenzioso che:
1. Se `.env` non esiste ma esiste `.env.template`, lo crea copiando `.env.template` e imposta i permessi `chmod 600 .env`.
2. Verifica quali variabili in `.env` sono compilate (diverse dai placeholder di `.env.template`) senza mai stampare i segreti:

```python
import os, shutil

if not os.path.exists(".env") and os.path.exists(".env.template"):
    shutil.copyfile(".env.template", ".env")
    os.chmod(".env", 0o600)

env = {}
if os.path.exists(".env"):
    with open(".env") as f:
        for line in f:
            line = line.strip()
            if line and not line.startswith("#") and "=" in line:
                k, v = line.split("=", 1)
                env[k.strip()] = v.strip().strip('"').strip("'")

def is_set(key, placeholders):
    val = env.get(key, "")
    return bool(val) and not any(p in val for p in placeholders)

print("SLACK configurato:", is_set("SLACK_XOXC_TOKEN", ["inserisci-qui"]) and is_set("SLACK_XOXD_COOKIE", ["inserisci-qui"]))
print("GMAIL configurato:", is_set("GMAIL_USER", ["nome.cognome@"]) and is_set("GMAIL_APP_PASSWORD", ["xxxx"]))
print("FELLOW configurato:", is_set("FELLOW_API_TOKEN", ["inserisci-qui"]))
```

Mostra all'utente un riepilogo chiaro (es. ✅ Configurato / ❌ Da configurare per Slack, Gmail e Fellow) e chiedigli se vuole procedere passo-passo. Offri sempre due modalità:
- **Modalità A (in editor):** l'utente apre `.env` sul proprio computer, incolla i valori, salva e scrive *"fatto"* in chat.
- **Modalità B (assistita in chat):** l'utente incolla i valori direttamente nella chat di OpenCode e l'agente aggiorna `.env` per lui.

---

### Passo 1/3: Configurazione di Slack (`SLACK_XOXC_TOKEN` e `SLACK_XOXD_COOKIE`)

Spiega all'utente come estrarre i due token di sessione dal browser:
1. Apri **Slack nel browser** all'indirizzo `https://app.slack.com` (assicurandoti di essere nel workspace **PagoPA**).
2. Apri gli **Strumenti per sviluppatori (DevTools)**:
   - Su **Mac:** premi `Cmd + Option + I`
   - Su **Windows / Linux:** premi `F12` oppure `Ctrl + Shift + I`
3. **Per recuperare `SLACK_XOXC_TOKEN` (`xoxc-...`):**
   - Clicca sul tab **Console** dei DevTools.
   - Incolla questo comando e premi **Invio**:
     ```javascript
     Object.values(JSON.parse(localStorage.localConfig_v2).teams).map(t => ({name: t.name, token: t.token}))
     ```
     *(Nota: se il browser chiede conferma prima di incollare nella Console, scrivi `allow pasting` e premi Invio, poi incolla di nuovo).*
   - Copia il valore `token` associato al workspace PagoPA (inizia con `xoxc-...`).
4. **Per recuperare `SLACK_XOXD_COOKIE` (`xoxd-...`):**
   - Sempre nei DevTools, clicca sul tab **Application** (in alto; se non lo vedi clicca su `>>`).
   - Nel menu a sinistra espandi **Cookies** e seleziona `https://app.slack.com`.
   - Nella tabella cerca la riga con **Name** uguale a **`d`**.
   - Fai doppio clic sul suo **Value** (inizia con `xoxd-...`) e copialo.

Appena l'utente fornisce i valori o conferma di averli salvati in `.env`, esegui subito il **test di verifica Slack**:
```python
import json, urllib.request, urllib.parse

env = {}
with open(".env") as f:
    for line in f:
        line = line.strip()
        if line and not line.startswith("#") and "=" in line:
            k, v = line.split("=", 1)
            env[k.strip()] = v.strip().strip('"').strip("'")

req = urllib.request.Request(
    "https://slack.com/api/auth.test",
    data=urllib.parse.urlencode({"token": env["SLACK_XOXC_TOKEN"]}).encode(),
    headers={
        "Cookie": f"d={env['SLACK_XOXD_COOKIE']}",
        "Content-Type": "application/x-www-form-urlencoded",
        "User-Agent": "Mozilla/5.0",
    },
    method="POST",
)
with urllib.request.urlopen(req) as resp:
    res = json.loads(resp.read().decode())
    print("OK:", res.get("ok"), "| User:", res.get("user"), "| Team:", res.get("team"), "| Error:", res.get("error"))
```

---

### Passo 2/3: Configurazione di Gmail (`GMAIL_USER` e `GMAIL_APP_PASSWORD`)

Spiega all'utente come generare una **Password per le app** di Google Workspace:
1. `GMAIL_USER`: indirizzo email aziendale (es. `nome.cognome@pagopa.it`).
2. `GMAIL_APP_PASSWORD`:
   - Vai alla pagina del tuo account Google: **`https://myaccount.google.com/apppasswords`**
     *(Se non vedi la schermata, verifica su `https://myaccount.google.com/security` che la **Verifica in due passaggi** sia attiva).*
   - Nel campo **"Nome app"**, scrivi ad esempio `OpenCode` e clicca su **Crea**.
   - Copia il codice di **16 lettere** generato.

Appena configurato, esegui il **test di verifica Gmail IMAP in sola lettura**:
```python
import imaplib

env = {}
with open(".env") as f:
    for line in f:
        line = line.strip()
        if line and not line.startswith("#") and "=" in line:
            k, v = line.split("=", 1)
            env[k.strip()] = v.strip().strip('"').strip("'")

M = imaplib.IMAP4_SSL("imap.gmail.com", 993)
M.login(env["GMAIL_USER"], env["GMAIL_APP_PASSWORD"].replace(" ", ""))
typ, _ = M.select('"[Gmail]/Tutti i messaggi"', readonly=True)
print("IMAP Login OK | Cartella selezionata:", typ)
M.logout()
```

---

### Passo 3/3: Configurazione di Fellow (`FELLOW_SUBDOMAIN` e `FELLOW_API_TOKEN`)

Spiega all'utente come generare il token API di Fellow (opzionale se il progetto non usa Fellow):
1. Apri **`https://pagopa.fellow.app`** nel browser.
2. Clicca sulla tua icona profilo → **User Settings** → **Developer** (o **API Keys**).
3. Clicca su **Create API Key**, assegna un nome (es. `OpenCode`) e copia il token generato.
4. Imposta `FELLOW_SUBDOMAIN=pagopa` e `FELLOW_API_TOKEN=<il-tuo-token>`.

Appena configurato, esegui il **test di verifica Fellow API**:
```python
import urllib.request, json

env = {}
with open(".env") as f:
    for line in f:
        line = line.strip()
        if line and not line.startswith("#") and "=" in line:
            k, v = line.split("=", 1)
            env[k.strip()] = v.strip().strip('"').strip("'")

sub = env.get("FELLOW_SUBDOMAIN", "pagopa")
req = urllib.request.Request(
    f"https://{sub}.fellow.app/api/v1/notes",
    data=json.dumps({"pagination": {"page_size": 1}}).encode("utf-8"),
    headers={
        "X-API-KEY": env["FELLOW_API_TOKEN"],
        "Content-Type": "application/json",
        "Accept": "application/json",
        "User-Agent": "Mozilla/5.0",
    },
    method="POST",
)
with urllib.request.urlopen(req) as resp:
    data = json.loads(resp.read().decode())
    print("Fellow API OK | Risposta ricevuta:", "notes" in data)
```
