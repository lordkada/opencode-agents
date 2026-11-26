---
name: github-repo-review
description: Imposta una review completa (codice, documentazione, file Markdown o configurazioni) di una repository GitHub tramite Draft Pull Request tra un base branch vuoto e uno snapshot del branch target, ed esporta tutti i commenti in un report Markdown strutturato (review-report.md) tramite GitHub CLI (gh). Usa questa skill quando l'utente chiede di revisionare un'intera codebase o documentazione dalla UI web di GitHub, commentare file esistenti riga per riga, preparare una Draft PR di review o esportare i commenti di review in un report.
---

# GitHub Repo Review

Questa skill guida l'intero flusso di review (code review, revisione di documentazione, file Markdown, ADR o configurazioni) su una repository GitHub esistente sfruttando l'interfaccia web nativa di GitHub (*Files changed*):

1. Crea una **Draft PR** tra un branch vuoto (`review/empty-base`) e uno snapshot isolato del branch target (`review/snapshot`), mostrando tutti i file della repository come aggiunti (`+`) senza modificare il branch principale né la working directory.
2. Permette al revisore di navigare i file (o solo le cartelle di proprio interesse nei repo misti), aggiungere commenti inline e usare la spunta *Viewed* nella Web UI.
3. Esporta tutti i commenti (note generali, commenti inline su singole righe o intervalli, commenti file-level e risposte nei thread) in `review-report.md` tramite `gh`.
4. Chiude la Draft PR ed elimina i due branch temporanei remoti al termine della revisione.

---

## Regole Operative per l'Agente

- **Non toccare il branch principale/target** (`main`, `master`, ecc.): opera sempre sui due branch temporanei dedicati (`review/empty-base` e `review/snapshot`).
- **Usa sempre `--draft`**: evita notifiche automatiche a `CODEOWNERS` o reviewer configurati sulla repository.
- **Pausa dopo la Fase 1**: una volta creata la Draft PR, fornisci all'utente l'URL diretto alla scheda *Files changed* (`<PR_URL>/files`) e attendi che completi la review su GitHub (e clicchi *Submit review*) prima di eseguire la Fase 3.
- **Conferma obbligatoria per la Fase 4**: chiedi conferma esplicita all'utente prima di chiudere la PR ed eliminare i branch remoti temporanei.
- **Ambiente container OpenCode**: se `origin` usa SSH (`git@github.com:...`) dentro un container privo di `ssh`/`gpg`, usa i comandi `git` con `-c safe.directory="$PWD"` ed esegui il push su URL HTTPS autenticato tramite `gh` (`-c credential.helper='!gh auth git-credential'`), come previsto dalle regole condivise del workspace.

---

## Workflow Operativo

### Fase 1: Preparazione della Draft Pull Request

1. **Verifica prerequisiti (`gh` e branch target):**
   Controlla che GitHub CLI sia autenticato e individua il branch da revisionare (default: branch corrente, oppure `main`).

   ```bash
   gh auth status
   TARGET_BRANCH=$(git -c safe.directory="$PWD" branch --show-current)
   echo "Branch target: $TARGET_BRANCH"
   ```

   > - Se vuoi revisionare un branch diverso (es. `main` o un branch remoto), imposta `TARGET_BRANCH="nome-branch"` e assicurati che sia aggiornato in locale (`git fetch origin`).
   > - **Se stai operando fuori dal repository target** (es. da un altro progetto), puoi comunque eseguire i passi 2–3 in una directory temporanea con `git -c credential.helper='!gh auth git-credential' clone --depth 1 --bare https://github.com/OWNER/REPO.git "$TMP_REPO"` (eliminandola subito dopo il push) e passare `--repo OWNER/REPO` a `gh pr create`.

2. **Crea i commit temporanei senza modificare la working directory:**
   Usa `git commit-tree` per generare un commit con albero vuoto e un commit figlio con lo snapshot esatto di `TARGET_BRANCH`. In questo modo non rischi di perdere modifiche locali e `review/empty-base` e `review/snapshot` condividono un antenato comune (requisito obbligatorio di GitHub per aprire una PR).

   ```bash
   EMPTY_TREE=$(git -c safe.directory="$PWD" hash-object -t tree /dev/null)
   BASE_COMMIT=$(git -c safe.directory="$PWD" commit-tree "$EMPTY_TREE" -m "Empty base for review")
   HEAD_COMMIT=$(git -c safe.directory="$PWD" commit-tree "${TARGET_BRANCH}^{tree}" -p "$BASE_COMMIT" -m "Snapshot for review (${TARGET_BRANCH})")
   ```

   *(Nota: se `git commit-tree` segnala `Committer identity unknown`, configura `user.name` e `user.email` oppure passali con `-c user.name="..." -c user.email="..."`).*

3. **Pubblica i branch temporanei su `origin`:**
   ```bash
   git -c safe.directory="$PWD" push --force origin \
     "${BASE_COMMIT}:refs/heads/review/empty-base" \
     "${HEAD_COMMIT}:refs/heads/review/snapshot"
   ```
   *(In container con remote SSH, sostituisci `origin` con `https://github.com/OWNER/REPO.git` aggiungendo `-c credential.helper='!gh auth git-credential'`).*

4. **Apri la Draft Pull Request:**
   ```bash
   gh pr create \
     --draft \
     --base review/empty-base \
     --head review/snapshot \
     --title "Review completa (${TARGET_BRANCH})" \
     --body "Draft PR temporanea per revisione inline su GitHub Web UI (${TARGET_BRANCH})."
   ```

   **Criterio di verifica:** `gh pr create` restituisce l'URL della PR; aprendo `<PR_URL>/files` su GitHub, tutti i file della repository compaiono come aggiunti (`+`) con il checkbox **Viewed** e il pulsante `+` su ogni riga.

---

### Fase 2: Esecuzione della Review Inline (su GitHub Web UI)

Indica all'utente i passaggi da seguire nella UI web di GitHub:
1. Apri la scheda **Files changed** della Draft PR (`<PR_URL>/files`).
   - Nei repository misti (codice + documentazione), usa la **sidebar ad albero dei file** sulla sinistra per navigare direttamente nelle cartelle di tua competenza.
   - Sui file Markdown (`.md`), usa la vista **Source** (`<>`) per inserire commenti riga per riga e alterna con **Rich diff** solo per controllare la resa visiva.
2. Passa sul numero di riga (o trascina su più righe per un intervallo) e clicca `+` per aggiungere un commento; per note sull'intero file usa l'icona di commento nell'intestazione del file.
3. Usa **Start a review** per accumulare i commenti e spunta **Viewed** in alto a destra su ogni file completato.
4. **Obbligatorio al termine:** clicca su **Finish your review**, seleziona **Comment** *(unica opzione disponibile sulle proprie PR)* e premi **Submit review**. Finché restano in stato *Pending*, i commenti non sono accessibili tramite API.

---

### Fase 3: Esportazione del Report (`review-report.md`)

Una volta che l'utente conferma di aver eseguito **Submit review**, estrai eventuali commenti generali delle review e tutti i commenti inline (solo dei file effettivamente commentati), raggruppati per file e ordinati per numero di riga.

Lo script:
- accetta opzionalmente `OWNER/REPO` (default: `{owner}/{repo}` dal repository locale) e il percorso del file di output (default: `review-report.md`);
- verifica se esistono review ancora in stato **`PENDING`** con commenti non inviati e avvisa esplicitamente su `stderr`;
- taglia i `diff_hunk` troppo lunghi mantenendo solo il contesto rilevante attorno alla riga commentata.

```bash
PR_NUMBER="<NUMERO_PR>"
REPO_SLUG="{owner}/{repo}"        # oppure "OWNER/REPO" se eseguito da fuori repo
OUTPUT_FILE="review-report.md"

python3 - "$PR_NUMBER" "$REPO_SLUG" "$OUTPUT_FILE" <<'PY'
import json
import re
import subprocess
import sys
from collections import defaultdict

pr_number, repo_slug, output_file = sys.argv[1], sys.argv[2], sys.argv[3]

def gh_api_ndjson(endpoint):
    res = subprocess.run(
        ["gh", "api", endpoint, "--paginate", "--jq", ".[]"],
        capture_output=True,
        text=True,
        check=True,
    )
    return [json.loads(line) for line in res.stdout.splitlines() if line.strip()]

reviews = gh_api_ndjson(f"repos/{repo_slug}/pulls/{pr_number}/reviews")
comments = gh_api_ndjson(f"repos/{repo_slug}/pulls/{pr_number}/comments")

# Rileva eventuali review rimaste in stato PENDING
pending_reviews = [r for r in reviews if r.get("state") == "PENDING"]
pending_count = 0
for pr in pending_reviews:
    p_comments = gh_api_ndjson(f"repos/{repo_slug}/pulls/{pr_number}/reviews/{pr['id']}/comments")
    pending_count += len(p_comments)

if pending_count:
    print(
        f"AVVISO: trovati {pending_count} commenti ancora in stato PENDING "
        f"(non inclusi nel report). Clicca 'Finish your review' -> 'Submit review' su GitHub.",
        file=sys.stderr,
    )

summary_reviews = [
    r for r in reviews
    if r.get("state") != "PENDING" and (r.get("body") or "").strip()
]

if not comments and not summary_reviews:
    print(
        "ATTENZIONE: nessun commento pubblicato trovato.",
        file=sys.stderr,
    )
    sys.exit(1)

by_file = defaultdict(list)
replies = defaultdict(list)
for c in comments:
    if c.get("in_reply_to_id"):
        replies[c["in_reply_to_id"]].append(c)
    else:
        by_file[c["path"]].append(c)

def sort_key(c):
    line = (
        c.get("start_line")
        or c.get("line")
        or c.get("original_start_line")
        or c.get("original_line")
        or 0
    )
    return (line, c.get("created_at", ""), c.get("id", 0))

def safe_fence(text):
    runs = [len(m.group(0)) for m in re.finditer(r"`+", text)]
    return "`" * max(4, (max(runs) + 1) if runs else 3)

def trim_diff_hunk(hunk, s_line, e_line, context_before=10):
    lines = hunk.splitlines()
    if len(lines) <= 1:
        return hunk
    header, body = lines[0], lines[1:]
    span = max(1, (e_line - s_line + 1) if (s_line and e_line) else 1)
    keep = max(12, span + context_before)
    if len(body) <= keep:
        return hunk
    omitted = len(body) - keep
    m = re.search(r"\+(\d+)", header)
    orig_start = int(m.group(1)) if m else 1
    new_start = orig_start + omitted
    tail = body[-keep:]
    new_header = f"@@ -0,0 +{new_start},{len(tail)} @@ (prime {omitted} righe omesse)"
    return "\n".join([new_header] + tail)

out = [f"# Review Report (PR #{pr_number})\n"]

if summary_reviews:
    out.append("## Note Generali della Review\n")
    for r in summary_reviews:
        user = (r.get("user") or {}).get("login", "utente")
        body = r["body"].strip()
        out.append(f"- **`@{user}`** ([apri su GitHub]({r['html_url']})):\n\n  {body.replace(chr(10), chr(10) + '  ')}\n")

for path in sorted(by_file):
    out.append(f"## `{path}`\n")
    for c in sorted(by_file[path], key=sort_key):
        s_line = c.get("start_line") or c.get("original_start_line")
        e_line = c.get("line") or c.get("original_line")
        if c.get("subject_type") == "file" or (s_line is None and e_line is None):
            loc = "Intero file"
        elif s_line and e_line and s_line != e_line:
            loc = f"Righe {s_line}-{e_line}"
        else:
            loc = f"Riga {s_line or e_line}"

        body = (c.get("body") or "").strip().replace("\n", "\n  ")
        out.append(f"- **{loc}** ([apri su GitHub]({c['html_url']})):\n\n  {body}\n")

        for r in sorted(replies.get(c["id"], []), key=lambda x: x.get("created_at", "")):
            r_user = (r.get("user") or {}).get("login", "utente")
            r_body = (r.get("body") or "").strip().replace("\n", "\n    ")
            out.append(f"  - **Risposta (`@{r_user}`)** ([link]({r['html_url']})):\n\n    {r_body}\n")

        hunk = c.get("diff_hunk")
        if hunk:
            trimmed = trim_diff_hunk(hunk, s_line, e_line)
            fence = safe_fence(trimmed)
            out.append(f"{fence}diff\n{trimmed}\n{fence}\n")

with open(output_file, "w", encoding="utf-8") as f:
    f.write("\n".join(out))

print(f"Report generato in {output_file} ({len(comments)} commenti inline, {len(summary_reviews)} note generali).")
PY
```

**Criterio di verifica:** il file di report viene creato nel percorso indicato e contiene esclusivamente i file commentati (in ordine alfabetico), i commenti ordinati per riga, i link diretti alle discussioni, le risposte annidate e i rispettivi `diff_hunk` ridotti al contesto utile e racchiusi in code fence sicuri.

---

### Fase 4: Pulizia Finale (Opzionale, previa conferma)

Dopo che l'utente ha verificato `review-report.md` e confermato la pulizia, chiudi la Draft PR ed elimina entrambi i branch temporanei remoti:

```bash
gh pr close "$PR_NUMBER"
git -c safe.directory="$PWD" push origin --delete review/empty-base review/snapshot
```

*(Se operi fuori dal repository target, passa `--repo OWNER/REPO` a `gh pr close` ed esegui il delete verso `https://github.com/OWNER/REPO.git` o via API `gh api -X DELETE repos/OWNER/REPO/git/refs/heads/...`).*

**Criterio di verifica:** la PR risulta chiusa e né `review/empty-base` né `review/snapshot` compaiono più su `origin` (i commenti esportati restano comunque consultabili nello storico della PR chiusa).

---

## Gotchas e Errori Comuni

- **Commenti mancanti o report vuoto:** i commenti aggiunti con *Start a review* restano privati in stato *Pending* finché non premi **Finish your review → Comment → Submit review**.
- **Repository molto grandi:** GitHub UI non espande automaticamente diff molto grandi (*"Large diffs are not rendered by default"*: clicca manualmente *Load diff* sui file desiderati) e tronca PR con oltre 3.000 file. Per monorepo estesi, puoi creare `HEAD_COMMIT` su una sottocartella specifica (`${TARGET_BRANCH}:percorso/cartella`).
- **Workflow GitHub Actions / CI:** l'apertura di una PR e il push di `review/snapshot` possono attivare workflow CI configurati su `pull_request` o `push`. L'uso di `--draft` evita almeno le notifiche automatiche a `CODEOWNERS`.
- **Permessi insufficienti:** su repository di terzi senza accesso in scrittura, crea prima un fork ed esegui il flusso sul fork.
