# Fork: Haasie/owntube

**[mdbraber/owntube](https://github.com/mdbraber/owntube) is leidend.** Deze fork loopt mee met upstream
en bevat alleen de aanpassingen hieronder. Alles wat niet in deze lijst staat, hoort gelijk te zijn aan
upstream.

## Meelopen met upstream

- `.github/workflows/upstream-sync.yml` kijkt dagelijks (04:23 UTC) of upstream verder is. Zo ja: merge
  van `upstream/main` in de branch `sync/upstream`, de volledige CI draait daarop, en er komt een issue
  (label `upstream-sync`) met de link om de PR te openen. Bij een conflict meldt het issue de bestanden.
- Altijd **mergen, nooit rebasen of force-pushen op `main`**: de fork-commits blijven zo herkenbaar en
  de live-revisie (`org.opencontainers.image.revision`) blijft terug te vinden.
- Na het mergen bouwt de CI de images en zet Cosmos ze om 02:00 live (`cosmos-auto-update`).
- Handmatig: `git fetch upstream && git switch -c sync/upstream origin/main && git merge upstream/main`.

## Fork-aanpassingen (behouden)

| Wat | Bestanden | Waarom |
|---|---|---|
| haasieOS CI/CD-standaard (gitleaks, audit, tests, Trivy, SBOM/provenance, GHCR) | `.github/workflows/deploy.yml`, `.github/dependabot.yml`, `.gitleaksignore`, `apps/*/Dockerfile`, `apps/web/scripts/pnpm-shim.sh` | Private GHCR-images voor Cosmos; zie de skill `deploy-cosmos-cloud` |
| Upstream-sync | `.github/workflows/upstream-sync.yml`, dit bestand | Meelopen met upstream |
| Live deploy op haasieOS | `docker-compose.haasieos.yml` | GHCR-images, `cosmos-network`, `cosmos-auto-update`. `docker-compose.yml` blijft die van upstream; lokaal kiest `COMPOSE_FILE` in `.env` het haasieOS-bestand |
| SSRF-bescherming (IPv4-mapped IPv6) in de WebSub-hub | `feeds/hub/safety.ts` | Beveiliging; kandidaat om upstream aan te bieden |
| sharp 0.35.5-typefix | `apps/web` (7bb44d0) | Build-fix; kandidaat om upstream aan te bieden |
| API-tokenscope `assistant` | `apps/web/src/server/api-token.ts` (+ test) | MindRoom Apps-agent op Matrix (via de haasieOS-probe): lezen + in de wachtrij zetten, nooit verwijderen |

Een nieuwe fork-aanpassing? Voeg een rij toe. Heeft upstream iets zelf opgelost, haal de rij en de
code weg.

## Geschiedenis

Op 7-12-2026 is de fork opnieuw uitgelijnd met upstream (88f394e). De oude fork-geschiedenis van vóór
die tijd (51 commits: AirPlay-, HLS- en iOS-fixes, HMAC-mediatokens, companion-route, `update.sh`) staat
in de branch `archive/pre-realign-2026-12-07`. Het meeste daarvan heeft upstream sindsdien anders
opgelost (o.a. de gateway met ondertekende media-URL's, en "lessons from Haasie/owntube" in c189e61).
Nog niet terug: `AVAudioSession(.playback)` voor achtergrond-/AirPlay-audio in de iOS-app (4511537).
