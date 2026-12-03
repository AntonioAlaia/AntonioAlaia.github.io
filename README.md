# antonio-alaia.github.io

Sito personale di Antonio Alaia, CEO e co-founder di Nami - Data Intelligence.
Direzione grafica: **Segnaletica** (giallo segnale, nero, bianco, magenta; caratteri Overpass e Overpass Mono).

Il sito è statico: HTML e CSS, senza JavaScript e senza strumenti di build.

## File

| File | Che cos'è |
|---|---|
| `index.html` | La pagina, con i dati strutturati (Person, Organization, ProfilePage) |
| `style.css` | Tutto lo stile |
| `404.html` | La pagina per gli indirizzi che non esistono |
| `favicon.svg` | L'icona della scheda |
| `og-image.png` | L'immagine che compare quando il link viene condiviso (1200×630) |
| `robots.txt`, `sitemap.xml` | Per i motori di ricerca |

## Pubblicarlo su GitHub Pages

1. Su GitHub, dall'account di Antonio, crea un repository pubblico chiamato esattamente `NOMEUTENTE.github.io`, dove NOMEUTENTE è il nome utente dell'account.
2. Carica tutti i file di questa cartella nella radice del repository (Add file › Upload files), poi Commit.
3. Vai in Settings › Pages, scegli **Deploy from a branch**, branch `main`, cartella `/ (root)`, e salva.
4. Dopo uno o due minuti il sito è online all'indirizzo `https://NOMEUTENTE.github.io/`.

**Se il nome utente non è `antonio-alaia`**, sostituisci `https://antonio-alaia.github.io/` con il nuovo indirizzo in `index.html` (canonical, Open Graph e dati strutturati), `robots.txt` e `sitemap.xml`. È una sola ricerca e sostituzione.

**Con un dominio suo** (per esempio `antonioalaia.it`): Settings › Pages › Custom domain, poi lo stesso cambio di indirizzo nei tre file.

## Dopo la pubblicazione

- Aggiungi il sito a Google Search Console e invia `sitemap.xml`.
- Nel sito di Maria (`maria-ascolese.github.io`), nel blocco Organization dei dati strutturati, sostituisci il fondatore `{ "@type": "Person", "name": "Antonio Alaia" }` con `{ "@id": "https://antonio-alaia.github.io/#antonio" }`, così i due siti si riconoscono a vicenda.
- Aggiungi il link a questo sito nei profili di Antonio (LinkedIn, Instagram) e, se possibile, nella sua firma su Namidia.

## Da verificare o completare prima di pubblicare

- La frase di apertura («Mi occupo di come dati e intelligenza artificiale…») e la bio breve vanno approvate da Antonio.
- Il webinar «Same AI, not the same access» del 23 ottobre 2026: titolo, organizzatore e il ruolo di Antonio non sono confermati da fonti pubbliche.
- La docenza all'ITS Innovaprofessioni: il materiale diceva «sarò docente», da confermare che il corso sia partito.
- Il profilo LinkedIn di Antonio non è nel sito: aggiungi il link nei Contatti e nell'elenco `sameAs` dei dati strutturati.
- Il nome Instagram è `antonioalaya`, mentre il cognome è Alaia: va bene così solo se è voluto.
- Contatto: è indicato `ask@namidi.it`; se Antonio preferisce un suo indirizzo, cambialo nei Contatti.
- Gli articoli seguono l'elenco di Namidia al 3 dicembre 2026: quando ne esce uno nuovo, aggiungilo come fermata alla linea giusta.
