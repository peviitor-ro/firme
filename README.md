# Firme

Catalog web de firme din România — căutare, filtrare și administrarea datelor companiilor.

- **Site live:** https://firme.peviitor.ro
- **API folosit:** https://api.peviitor.ro/v1
- **Tip:** site static (HTML + CSS + JavaScript vanilla), servit prin GitHub Pages

## Funcționalități

- **Căutare** după denumire sau CUI/CIF.
  - CUI-ul este trimis la `/v1/firme/search/?id=`.
  - Căutarea după nume folosește `/v1/firme/qsearch/`, cu variante uppercase/diacritice pentru a găsi datele stocate în Solr.
- **Filtrare** în pagina principală:
  - Cu website / Fără website
  - Cu scraper / Fără scraper
  - Cu pagină carieră / Fără pagină carieră
- **Pagină de detalii companie** (`companie.html`) cu datele firmei.
- **Panou de administrare** (`admin.html`) pentru actualizarea, adăugarea și ștergerea atributelor unei firme.
- **Autentificare** prin magic link (email) pentru operațiile de administrare.
- **Temă** deschisă/închisă (light/dark).

## Structura proiectului

```
.
├── index.html            # pagina principală: căutare + listă + filtre
├── companie.html         # detalii companie
├── admin.html            # panou administrare
├── scripts/
│   ├── app.js            # logica de căutare, filtrare și paginare
│   ├── companie.js       # afișarea detaliilor companiei
│   ├── auth.js           # autentificare (magic link, token storage)
│   ├── theme.js          # comutare temă
│   ├── utils.js          # helper-e (ex. fetchJsonSafely)
│   └── admin/
│       ├── admin.js      # bootstrap panou admin
│       ├── adminApi.js   # apeluri către API pentru CRUD câmpuri
│       └── adminUi.js    # construirea interfeței de admin
├── styles/               # global.css, style.css, companie.css, admin.css
├── assets/               # logo, favicon
├── Backend/              # planuri JMeter + CSV-uri pentru import/ștergere
└── .github/workflows/    # workflow-uri GitHub Actions (JMeter)
```

## Rulare locală

Nu necesită build. E nevoie doar de un server static (pentru module ES și fetch):

```bash
npm start
# sau
npx --yes http-server . -p 5500 -c-1
```

Apoi deschide http://localhost:5500.

> Pe `localhost`/`127.0.0.1` autentificarea intră în **mod de test**, ca să nu depindă de CORS-ul serverului de auth.

## API folosit

| Operație | Endpoint |
|---|---|
| Listă companii (paginat) | `GET /v1/companies/?count=true&page=&rows=` |
| Detalii după CUI | `GET /v1/firme/search/?id=` |
| Căutare după nume | `GET /v1/firme/qsearch/?q=&page=&rows=` |
| Companie după CIF | `GET /v1/firme/company/?cif=` |
| Adăugare valoare câmp | `POST /v1/firme/<câmp>/add/` |
| Ștergere valoare câmp | `POST /v1/firme/<câmp>/delete/` |
| Actualizare denumire / `shouldScrape` | `PUT /v1/firme/company/add/` |

Operațiile de scriere sunt trimise cu token-ul de autentificare.

## Autentificare

- Server auth: `https://api.laurentiumarian.ro` (`/get_token`, `/authorized/<token>`).
- Flux: introduci emailul → primești un link → token-ul este salvat în `localStorage` (`firme_auth`).
- `window.authManager.authenticatedFetch(...)` adaugă token-ul la cererile protejate.

## Deploy

Site-ul este publicat prin **GitHub Pages** din branch-ul `main`. Domeniul custom este definit în `CNAME` (`firme.peviitor.ro`).

## Workflow-uri

În `Backend/` există planuri **JMeter**:

- `companii_ro.jmx` — import/verificare companii dintr-un CSV de la data.gov.ro.
- `delete_companii.jmx` — ștergere companii.

Rulează manual din **Actions** (`workflow_dispatch`).

## Contribuție

- Nu se face push direct pe `main`; se folosesc branch-uri + Pull Request.
- Pentru fiecare modificare, descrie în PR **ce** s-a schimbat și **de ce**.
- Rulează `node --check scripts/<fișier>.js` înainte de commit pentru fișierele JS modificate.

## Limitări cunoscute

- Filtrarea „Cu/Fără website” încarcă momentan detaliile fiecărei firme din pagină (mai multe apeluri per pagină). Soluția corectă — filtrare server-side într-un singur apel — este urmărită în [peviitor-ro/api#1199](https://github.com/peviitor-ro/api/issues/1199).
- Companiile cu `shouldScrape=false` sunt ascunse din listă (filtrare în frontend) și rămân accesibile prin căutare CIF/nume, ca să poată fi reactivate din pagina de detalii. Filtrarea server-side poate veni după ce câmpul există explicit în schema Solr.
