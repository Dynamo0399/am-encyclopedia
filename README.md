# A\&M Encyclopedia

Enciclopedia anime in italiano: 374 titoli con copertine, dati base, titoli principali in inglese (titolo giapponese/romaji nella scheda), ricerca e filtri per genere, anno, stato e tipo. La scheda completa di esempio è quella di *My Hero Academia* stagione 1; le altre sono in arrivo a blocchi.

Sito statico: un solo `index.html` più le copertine locali in `assets/covers/` (374 file). Account e liste personali sono salvati su **Supabase**: registrazione con email, password e username, conferma via email, sezione utente (username, email, foto profilo caricata da file con inquadratura trascinabile e zoom, bio breve fino a 160 caratteri, da 1 a 3 anime preferiti scelti dall'enciclopedia o dalla propria lista con copertine e frecce orizzontali per ordinarli in classifica, anteprima del profilo e visibilità: privato / solo amici / pubblico), cambio password via link email e lista personale salvata online (stato, episodi visti e voto per ogni anime). Dopo il login il pulsante in alto mostra solo lo username. In **Account**, nella colonna di destra su PC (sotto il profilo su telefono), c'è **Importa la tua lista**: da **AniList** con lo username pubblico (nessuna password, lista pubblica), da **MyAnimeList** con lo username pubblico — se MyAnimeList blocca la lettura dal browser, il sito lo spiega e accetta il file XML di export MAL (`.xml` o `.xml.gz`) — oppure da **documento di testo** (file `.txt` o incolla, un titolo per riga, stato a scelta con default Completato). I titoli si abbinano ai 374 dell'enciclopedia (inglese, romaji, giapponese e sinonimi) e prima di salvare c'è sempre un'anteprima: trovati, già in lista (aggiornati con stato, episodi e voto importati, niente doppioni) e non trovati, che restano elencati e copiabili ma non vengono importati (e si possono segnalare con il modulo qui sotto). Sotto **Importa la tua lista**, sempre in Account e solo da loggati, c'è **Segnala anime mancanti**: fino a 100 titoli in una volta, un titolo per riga (contatore live e pulsante «Invia N segnalazioni»), nota comune facoltativa per tutti e link AniList/MyAnimeList facoltativo solo con un titolo. L'invio è in blocco nella tabella Supabase `anime\_requests` (una riga per anime; ogni utente inserisce e vede solo le proprie, con stato In attesa/Aggiunto): titoli già in enciclopedia, doppioni nella lista e richieste già in attesa vengono saltati senza bloccare gli altri, e a fine invio compare un report con inviati e saltati (con motivo) e viene aggiunta all'enciclopedia da chi gestisce il sito, con scheda e cover coerenti: gli utenti non caricano anime da soli. In Enciclopedia c'è il pulsante «Non lo trovi? Segnalalo», anche nella ricerca senza risultati, con il titolo cercato già compilato. Senza account l'enciclopedia si esplora libera; la lista richiede l'accesso. Solo per l'account admin (quello con le policy admin su `anime\_requests`, vedi sotto) compare anche il **Pannello admin** in cima alla pagina Account: badge con il numero di richieste in attesa in alto accanto allo username, sul pulsante Account e in testa all'Account, lista completa delle richieste (titolo, username di chi l'ha chiesta, link, nota, data) con filtri In attesa/Tutte/Aggiunte/Rifiutate, pulsanti **Segna aggiunto** / **Rifiuta** / **Riapri**, pulsante Aggiorna e «Copia titoli in attesa» per incollarli in chat. Il sito riconosce l'admin senza email scritte nel codice: se la query su `anime\_requests` restituisce anche richieste di altri utenti, la policy admin è attiva per quell'account e il pannello si accende; per tutti gli altri utenti resta invisibile. Finché non arriva almeno una richiesta di un altro utente il pannello non compare, perché non c'è ancora niente da gestire.

## Pubblicare su GitHub Pages

Repository: https://github.com/Dynamo0399/am-encyclopedia
Sito: https://dynamo0399.github.io/am-encyclopedia/

### 1\. Caricare i file nel repository

Scarica e decomprimi `am-encyclopedia-github.zip`. Dentro trovi già la struttura giusta, da caricare così com'è nella radice del repository:

```
index.html
README.md
assets/
  covers/   (374 copertine .jpg)
```

Metodo consigliato: **GitHub Desktop** oppure `git` da terminale. Per questo aggiornamento (85 anime segnalati dagli amici aggiunti, 374 titoli, alias di ricerca per le stagioni) sostituisci `index.html` e `README.md` e aggiungi le nuove copertine `assets/covers/289-\*.jpg` fino a `373-naruto.jpg`: le altre 289 copertine non cambiano.

```bash
git clone https://github.com/Dynamo0399/am-encyclopedia.git
# copia index.html, README.md e la cartella assets/ dentro la cartella clonata
cd am-encyclopedia
git add .
git commit -m "Aggiunti 85 anime segnalati (374 titoli)"
git push
```

In alternativa, dal browser: apri il repository → **Add file → Upload files** e trascina i file aggiornati.

### 2\. Attivare GitHub Pages

1. Apri il repository su GitHub → **Settings**
2. Nel menu a sinistra: **Pages**
3. Sotto "Build and deployment": Source = **Deploy from a branch**
4. Branch: **main**, cartella: **/ (root)** → **Save**
5. Aspetta 1–2 minuti, poi apri https://dynamo0399.github.io/am-encyclopedia/

Se vedi una versione vecchia dopo un aggiornamento, ricarica con Ctrl+F5 (o svuota la cache del browser sul telefono).

### 3\. Configurare Supabase (una volta sola)

Progetto Supabase: `am-encyclopedia` — https://hgufokyeqhuzwutbmtur.supabase.co

Le tabelle `profiles`, `user\_anime` e `anime\_requests` sono già create, con Row Level Security attiva: ogni utente vede e modifica solo la propria lista e le proprie richieste di anime mancanti (i profili pubblici sono leggibili da tutti). Le richieste si leggono dal **Pannello admin** nel sito (Account, solo per l'account admin) oppure da Supabase → Table Editor → `anime\_requests`. Le policy admin, già create il 22 dicembre 2026, permettono solo all'account admin di leggere tutte le richieste e aggiornarne lo stato (`pending` → `added`/`rejected`) direttamente dal pannello, senza aprire Supabase: sono le policy `admin read all requests` (select) e `admin update requests` (update) su `anime\_requests`, legate all'email dell'account admin nel JWT. L'email non sta nel codice del sito: per cambiarla si ricreano le due policy in Supabase con la nuova email.

Perché i link di **conferma email** e **reset password** riportino sul sito giusto, in Supabase vai in **Authentication → URL Configuration** e imposta:

* **Site URL**: `https://dynamo0399.github.io/am-encyclopedia/`
* **Redirect URLs**: aggiungi `https://dynamo0399.github.io/am-encyclopedia/`

Quando passerai a un dominio tuo, aggiorna questi due campi con il nuovo indirizzo: account e liste restano gli stessi, perché stanno nel database Supabase, non nel sito.

Note:

* Nel sito c'è solo la chiave **publishable** (`sb\_publishable\_…`), che è pubblica per design: la sicurezza la fa la Row Level Security. La chiave `service\_role` e la password del database **non** vanno mai messe nel sito né condivise.
* La registrazione richiede la conferma via email (impostazione predefinita di Supabase): chi si registra deve cliccare il link ricevuto, poi accedere. Se l'email non arriva, controllare lo spam. Il piano gratuito ha un limite basso di email all'ora: con molti beta tester in poco tempo qualche conferma può ritardare.
* La foto profilo si carica da file (click o trascinamento, JPG/PNG/WebP): si inquadra trascinando e zoomando, poi **Salva foto** la ritaglia quadrata e la salva sul profilo. Niente link di immagini online.
* Bio e anime preferiti stanno nelle colonne `profiles.bio` e `profiles.favorite\_anime` (text\[]), già aggiunte il 22 dicembre 2026 con la SQL qui sotto (che creava anche `profiles.favorite\_characters`, oggi inutilizzata: i personaggi preferiti sono stati rimossi, nessuna SQL nuova da fare):

```sql
alter table public.profiles
add column if not exists favorite\_anime text\[] not null default '{}',
add column if not exists favorite\_characters text\[] not null default '{}',
add column if not exists bio text;
```

Si vedono in **Account** con un'anteprima che segue la privacy scelta: privato (solo tu), solo amici (in attesa della funzione amici), pubblico (chiunque).

* Le copertine sono file locali in `assets/covers/`: si vedono per chiunque apra il link, senza dipendere da AniList.
* Font (Baloo 2 e Nunito) e libreria Supabase si caricano da CDN: serve una connessione, come per qualsiasi sito.

## Aggiornare il sito

Ogni volta che modifichi i file e fai `git push` sul branch `main` (o carichi i file aggiornati dal browser), GitHub Pages ripubblica il sito da solo entro un paio di minuti, allo stesso indirizzo.

## Prossimi passi pianificati

* Profili pubblici e amici (la visibilità è già salvata nel profilo)
* Schede complete degli altri anime, a blocchi
* Aura

