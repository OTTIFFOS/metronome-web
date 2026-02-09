# Template — Web (天井【OTTIFFOS】)

Template base per progetti **Web** (HTML/CSS/JS e in futuro TypeScript/React).
Obiettivo: partire sempre con una repo pulita e coerente, pronta per portfolio e deploy.

## Cosa include
- `.editorconfig` (formattazione coerente tra editor)
- `.gitignore` (file comuni da escludere)
- Struttura consigliata cartelle (facoltativa)
- Checklist “Definition of Done” per pubblicare un progetto

## Come usare questo template
### Opzione A — GitHub (consigliata)
1. Apri questa repo su GitHub
2. Clicca **Use this template**
3. Dai un nome al nuovo progetto e crea la repo
4. Clona la nuova repo in locale e lavora

### Opzione B — Locale (senza template GitHub)
1. Copia questa cartella e rinominala
2. `git init`
3. crea una nuova repo su GitHub e collega il remote
4. commit + push

## Struttura consigliata (adatta al progetto)
Esempio per progetto statico:

/
index.html
styles.css
app.js
assets/
README.md

Esempio per progetto con tooling (Vite/React):

/
src/
public/
README.md


## Run (locale)
- Progetti statici: apri `index.html` oppure usa un server (consigliato).
- In VS Code: estensione **Live Server** → tasto destro su `index.html` → Open with Live Server

## Deploy (GitHub Pages) — progetti statici
1. Vai su **Settings → Pages**
2. Source: **Deploy from a branch**
3. Branch: `main` / Folder: `/(root)`
4. Salva e prendi il link pubblicato

> Nota: serve un `index.html` nella cartella pubblicata.

## Definition of Done (prima di considerare “finito” un progetto)
- [ ] Il progetto gira in locale senza errori
- [ ] Repo pulita (niente file inutili, niente segreti in chiaro)
- [ ] README con: descrizione, come avviare, feature principali, screenshot/GIF, link demo
- [ ] Deploy pubblico funzionante (se applicabile)
- [ ] 3–10 commit con messaggi sensati (non un unico mega-commit)

## Convenzioni commit (semplici)
- `feat:` nuova feature
- `fix:` bugfix
- `docs:` documentazione
- `chore:` pulizia/organizzazione

Esempi:
- `feat: add bpm control`
- `fix: prevent invalid accent input`
- `docs: add deploy link`

---

Creato da 天井【OTTIFFOS】 — template per portfolio e crescita fullstack.
