# Endringslogg – Utgifter

## v1.4.1 – 2026-11-30
- Søkefelt og sortering står på linje
- Beløp i detaljer brytes ikke over to linjer

## v1.4.0 – 2026-11-30
- Søk i utgifter – treffer navn, notat, kategori, detaljer og beløp, med uthevede treff
- Sortering: beløp, navn A–Å eller sist endret
- Antall treff og sum per måned for søket

## v1.3.0 – 2026-11-30
- Detaljer på hver utgift: egne felt som egenandel, bonus, polisenummer, rente osv.
- Forslag til felt ut fra kategorien, pluss «Eget felt»
- Detaljene vises under utgiften i lista
- Rettet: «Avsluttet»-valget ble nullstilt hvis du byttet frekvens før du lagret
- Småfiks: «Siste 12 mnd» farges ikke når det mangler data, ryddigere inntektsknapp

## v1.2.1 – 2026-11-29
- GitHub-bruker og repo er tomme som standard – hver bruker fyller inn sitt eget (lagrede innstillinger beholdes)
- `package.json` med versjon (vises på samlesiden)

## v1.2.0 – 2026-11-29
- Inntekt per måned (netto) med historikk – trykk på kortet under totalen
- «Til overs per måned» med andel av inntekten som går til faste utgifter
- Ny graf i Historikk: til overs per måned over tid

## v1.1.0 – 2026-11-29
- Kategorier kan trekkes sammen og utvides – trykk på kategorinavnet
- «Skjul alle / Vis alle» over utgiftslista
- Sammentrukket kategori viser antall utgifter og sum
- Valget huskes på enheten

## v1.0.1 – 2026-11-29
- Tydeligere melding ved tilkoblingstest når backup-fila ikke er opprettet ennå
- Meldinger vises lenger, så de rekker å bli lest

## v1.0.0 – 2026-11-29
- Første versjon
- Faste utgifter per kategori, med frekvens måned/kvartal/halvår/år omregnet til per måned
- Prishistorikk per utgift – ny pris med «gjelder fra»-måned
- Historikk-graf for månedlig total og liste over største økninger siste 12 måneder
- Avslutte utgifter (sagt opp) uten å miste historikken
- Automatisk backup til privat GitHub-repo 30 min etter siste endring, eller manuelt
- Konfliktsjekk hvis backup-fila er endret fra en annen enhet
- Gjenoppretting fra GitHub, eksport/import av JSON
- Redigerbare kategorier (navn, ikon, farge)
- PWA – fungerer offline og kan legges på hjemskjermen
