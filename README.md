# A&M Encyclopedia

Enciclopedia anime in italiano: 288 titoli con copertine, dati base, titoli principali in inglese (titolo giapponese/romaji nella scheda), ricerca e filtri per genere. La scheda completa di esempio è quella di *My Hero Academia* stagione 1; le altre sono in arrivo a blocchi.

Sito statico: un solo `index.html` più le copertine locali in `assets/covers/` (288 file). Nessun server, nessun login per ora: la lista personale parte vuota e non viene salvata tra una visita e l'altra (il login con liste salvate arriverà con Supabase).

## Pubblicare su GitHub Pages

Repository: https://github.com/Dynamo0399/am-encyclopedia
Sito atteso: https://dynamo0399.github.io/am-encyclopedia/

### 1. Caricare i file nel repository

Scarica e decomprimi `am-encyclopedia-github.zip`. Dentro trovi già la struttura giusta, da caricare così com'è nella radice del repository:

```
index.html
README.md
assets/
  covers/   (288 copertine .jpg)
```

Metodo consigliato (288 file sono tanti per il caricamento dal browser): **GitHub Desktop** oppure `git` da terminale.

Con git:

```bash
git clone https://github.com/Dynamo0399/am-encyclopedia.git
# copia index.html, README.md e la cartella assets/ dentro la cartella clonata
cd am-encyclopedia
git add .
git commit -m "Prima versione A&M Encyclopedia"
git push
```

In alternativa, dal browser: apri il repository → **Add file → Upload files** e trascina `index.html`, `README.md` e la cartella `assets`. Se il browser rifiuta troppi file in una volta, carica le copertine in più gruppi dentro `assets/covers/`, oppure passa a GitHub Desktop.

### 2. Attivare GitHub Pages

1. Apri il repository su GitHub → **Settings**
2. Nel menu a sinistra: **Pages**
3. Sotto "Build and deployment": Source = **Deploy from a branch**
4. Branch: **main**, cartella: **/ (root)** → **Save**
5. Aspetta 1–2 minuti, poi apri https://dynamo0399.github.io/am-encyclopedia/

Se vedi una versione vecchia dopo un aggiornamento, ricarica con Ctrl+F5 (o svuota la cache del browser sul telefono).

### 3. Aggiornare il sito

Ogni volta che modifichi i file e fai `git push` sul branch `main` (o carichi i file aggiornati dal browser), GitHub Pages ripubblica il sito da solo entro un paio di minuti, allo stesso indirizzo.

## Note

- Le copertine sono file locali in `assets/covers/`: si vedono per chiunque apra il link, senza dipendere da AniList.
- I font (Baloo 2 e Nunito) si caricano da Google Fonts: serve una connessione, come per qualsiasi sito.
- Prossimo passo pianificato: login e liste personali salvate con Supabase.
