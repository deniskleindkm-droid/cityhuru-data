# CityHuru data

Data files for the CityHuru app, built from public City of Chicago sources
(data.cityofchicago.org and City notices). Updated automatically: permits every
morning, the full pack on the 1st of each month. A file is published only after
it passes every check.

| File | What it is |
|---|---|
| `manifest.json` | Pack version, file sizes and SHA-256 |
| `chicago_rules.json` | Winter ban, snow routes, sweeping, permit zones, bus and bike lanes, cameras |
| `chicago_streets.json` | Street blocks with house numbers |
| `sweeping_schedule_index.json` | Sweeping dates by zone |
| `chicago_permits.json` | Temporary no-parking and street work from CDOT permits |
| `permits_manifest.json` | Permit file date, size and SHA-256 |

Every rule in the files names its City source. Signs posted on the street always win.
