# Kammarmusik i Sverige – data

Offentlig datafil för prototypappen Kammarmusikförbundet (Clara Verba Kultur): kommande kammarmusikkonserter i Sverige,
uppdaterad varje natt.

- `konserter.json` – konserterna, arrangörerna (med uppgift om medlemskap i Kammarmusikförbundet) och genrerna
- `status.json` – hur många konserter varje arrangör gav i senaste körningen
- `cache/` – sparade biljettlänkar och programtexter, så att sidor inte hämtas om varje natt
- `privacy-policy.md` – appens integritetspolicy

Källor: arrangörernas egna webbplatser (robots.txt följs, högst en sida i sekunden per webbplats), Ticksters och
Nortics publika sitemaps, Svenska kyrkans kalender via Kyrkokonserter (CC BY 4.0) och konserthusens program via
European Concert Hall Performances. Facebook och Instagram läses inte.

## Arbetsflöden (Actions)
- **Hämta konserter** – varje natt kl. 02:15 (svensk vintertid) och för hand.
- **Bygg Android-appen** – för hand: signerad `app-release.aab` med den senaste datan.
- **Bygg iOS-appen** – för hand: bygger iPhone-appen och laddar upp den till TestFlight.

Koden ligger i ett privat repo och hämtas med en läsnyckel. Hemligheter: `CODE_DEPLOY_KEY`, `KEYSTORE_BASE64`,
`KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`, `ASC_KEY_ID`, `ASC_ISSUER_ID`, `ASC_KEY_P8`, `ASC_TEAM_ID`.
