# Utgifter

Oversikt over faste månedlige utgifter med prishistorikk.
App: https://kilemann.github.io/Utgifter.io/

- Ren HTML/CSS/JS, ingen avhengigheter, fungerer offline (PWA)
- Data lagres lokalt i nettleseren (localStorage)
- Backup som `utgifter.json` til et **privat** repo (fylles inn under Innstillinger) via GitHub Contents API

## Oppsett av backup
1. GitHub → Settings → Developer settings → Fine-grained tokens → Generate new token
2. Repository access: *Only select repositories* → ditt private data-repo
3. Permissions → Repository → *Contents: Read and write*
4. Lim inn tokenen under Innstillinger i appen og trykk «Lagre og test tilkobling»

Tokenen lagres bare lokalt på enheten. Dette repoet inneholder ingen utgiftsdata.

## Dataformat
```json
{ "schema": 1,
  "categories": [{ "id": "bolig", "name": "Bolig", "icon": "🏠", "color": "#2dd4bf" }],
  "income": [{ "from": "2025-01", "amount": 42000 }],
  "items": [{ "id": "…", "name": "Bilforsikring", "cat": "forsikring", "freq": "y",
              "note": "", "end": null, "details": [{ "k": "Egenandel", "v": "4 000 kr" }],
              "prices": [{ "from": "2025-01", "amount": 5400 }, { "from": "2026-01", "amount": 6100 }] }] }
```
`income` er netto per måned med «gjelder fra»-måned. `freq`: `m` måned, `q` kvartal, `h` halvår, `y` år. Beløp er per frekvens; appen deler på 1/3/6/12.

Se [CHANGELOG.md](CHANGELOG.md).
