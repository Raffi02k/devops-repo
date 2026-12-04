# Incident report

## Timeline

Alla tider nedan är svensk lokal tid (CET, UTC+1) från den 27 november 2026:

- **11:37:54** – Commit `1354ff9` (`docs(10): document security analysis, gitleaks scan, and least privilege`) pushades till `main`. Endast `README.md` och `docs/10-sakerhet.md` ändrades.
- **11:38:00** – GitHub Actions startade både `Build and Test Pipeline` (run `45983742454`) och `Deploy Container App` (run `45983742513`). `Build and Test Pipeline` blev grön efter 14 sekunder.
- **11:38:14** – `Deploy Container App` (run `45983742513`) kraschade i steget `Build and Push Container Image` med felet att `crwaypointraffi` saknades i prenumerationen. Driftsättningsflödet var därefter blockerat.
- **15:47** – Upptäckt: felet upptäcktes vid kontroll av körningarna i GitHub Actions / terminalen inför fortsatt arbete.
- **15:50** – `crwaypointraffi` återskapades med Azure CLI och rollerna `AcrPush` (`id-waypoint-pipeline-raffi`) samt `AcrPull` (`id-waypoint-raffi`) tilldelades på nytt.
- **15:51:03** – Ny körning av `Deploy Container App` (run `46019608934`) startades manuellt direkt efter att ACR skapats.
- **15:51:27** – Körning `46019608934` föll efter 27 sekunder i `Build and Push Container Image` eftersom DNS för `crwaypointraffi.azurecr.io` ännu inte hunnit propagera (`no such host`).
- **15:55:01** – Mildrat/Åtgärdat: ny körning (run `46020191048`) startades efter att DNS hunnit spridas.
- **16:02:17** – `Deploy Container App` (run `46020191048`) blev grön (`success`), inklusive röktest mot `/health`.
- **16:07:20** – Även den ursprungliga körningen `45983742513` kördes om och gick igenom grönt (`success`).

Totalt var driftsättningspipelinen röd i cirka **4 timmar och 24 minuter** (11:38–16:02), varav **4 timmar och 9 minuter** innan avvikelsen upptäcktes och **15 minuter** från upptäckt till grön driftsättning. Själva Container Appen (`ca-waypoint-raffi`) låg inte nere för anrop under tiden, men inga nya releaser kunde byggas eller rullas ut.

## Cause

Två systembrister samverkade till att först orsaka en röd pipeline på en ren dokumentationspush och därefter en följdfel vid återställning:

1. **Saknat filfilter (`paths-ignore`) i deploy-pipelinen:**
   `.github/workflows/deploy-container-app-pipeline.yml` saknade `paths-ignore:` för `docs/**` och `*.md`. Därför startade ett fullständigt Azure-bygge och en driftsättning trots att commit `1354ff9` bara ändrade dokumentation.
2. **Nedstädat Container Registry (`crwaypointraffi`) utan förkontroll eller DNS-väntan:**
   Registret hade tidigare tagits bort via `./scripts/teardown-app-service.sh --all` för att spara studentkrediter. När pipelinen ändå kördes direkt mot `az acr build --registry crwaypointraffi` utan föregående kontroll föll den på saknad resurs. När registret sedan skapades på nytt startades bygget innan Azure-DNS hade hunnit propagera.

**Exakta kommandon och loggrader som visade felen:**

```bash
gh run list --status failure --limit 10
gh run view 45983742513 --log-failed
gh run view 46019608934 --log-failed
```

Ur `gh run view 45983742513 --log-failed` (11:38:14 CET / 10:38:14Z):
```text
Building image with tag: 1354ff9
ERROR: The resource with name 'crwaypointraffi' and type 'Microsoft.ContainerRegistry/registries' could not be found in subscription 'DevOps-utveckling (***)'.
##[error]Process completed with exit code 1.
```

Ur `gh run view 46019608934 --log-failed` (15:51:27 CET / 14:51:27Z):
```text
2026/11/27 14:51:22 Logging in to registry: crwaypointraffi.azurecr.io
failed to login, ran out of retries: failed to set docker credentials: Error response from daemon: Get "https://crwaypointraffi.azurecr.io/v2/": dial tcp: lookup crwaypointraffi.azurecr.io on 168.63.129.16:53: no such host
Run ID: dt1 failed after 6s. Error: failed during run, err: exit status 1
```

## What I am doing about it

- **Hoppa över rena dokumentationsändringar i deploy-pipelinen:** Lagt till `paths-ignore` (`docs/**` och `**/*.md`) i `.github/workflows/deploy-container-app-pipeline.yml` så att dokumentations-commits inte triggar Azure-byggen. **Gjort.**
- **Förkontroll av ACR och väntan på DNS-propagering:** Lagt till steget `Verify ACR and Wait for DNS` i `.github/workflows/deploy-container-app-pipeline.yml` som kontrollerar att `crwaypointraffi` finns (med tydligt felmeddelande om registret är nedstädat) och väntar upp till 60 sekunder på att `crwaypointraffi.azurecr.io` ska svara i DNS innan `az acr build` körs. **Gjort.**
- **Tydligare uppdelning i startup-skript:** Uppdatera eller komplettera `scripts/start-all.sh` så att det finns en tydlig uppdelning mellan gamla App Service (`infra/main.bicep`) och Container Apps + ACR, så att man inte kör fel startup-skript efter en teardown. **Planerat i Modul 12 (drifthandboken).**

## AI support

- **Vad jag frågade och vad som hjälpte:** Jag bad AI-assistenten om hjälp att förstå varför `Deploy Container App` hade blivit röd, starta upp tjänsterna igen och få pipelinen grön. Assistenten hämtade loggen från run `45983742513`, identifierade direkt via `az resource list` att just `crwaypointraffi` saknades medan Container Appen fanns kvar, återskapade ACR samt tilldelade `AcrPush` och `AcrPull` på nytt, och läste sedan ut DNS-felet från `46019608934`.
- **Vad verktyget hade fel om / missade:**
  1. Vid återskapandet av `crwaypointraffi` väntade verktyget inte på att Azure-DNS skulle hinna propagera utan triggade `gh workflow run` direkt efter ~10 sekunder, vilket direkt orsakade kraschen `no such host` i run `46019608934`.
  2. Tidigare i `README.md` hänvisades till `./scripts/start-all.sh` som universellt startskript, trots att det skriptet bara körde den gamla App Service-mallen (`infra/main.bicep`), vilket ledde till att körningen av `start-all.sh` misslyckades med kapacitetsfel (`No available instances to satisfy this request`) i Sweden Central i stället för att hantera Container Apps.
  3. Vid första skapandet av `.github/workflows/deploy-container-app-pipeline.yml` i Modul 09 glömdes `paths-ignore:` bort, trots att den gamla pipelinen hade det.

## Explanations ruled out

Följande alternativa hypoteser testades och uteslöts med hjälp av loggar och kommandon:

1. **Hypotes: Fel i källkoden eller en trasig ändring i commit `1354ff9`.**
   - *Test:* Kontrollerade ändrade filer med `git show --stat 1354ff9` och status på CI-pipelinen `Build and Test Pipeline` (run `45983742454`).
   - *Resultat:* Commit `1354ff9` ändrade enbart `README.md` och `docs/10-sakerhet.md`, och `Build and Test Pipeline` gick igenom grönt på 14 sekunder. **Utesluten.**
2. **Hypotes: Utgången OIDC-inloggning eller saknad `AcrPush`-behörighet mot Azure.**
   - *Test:* Kontrollerade stegen före felet i loggen för run `45983742513` och `46019608934`.
   - *Resultat:* Steget `Azure Login` skrev ut `Azure CLI login succeeds by using OIDC`, och felen var `could not be found` respektive `no such host` – inte `401 Unauthorized` eller `403 Forbidden`. **Utesluten.**
3. **Hypotes (vid körning `46019608934`): Registret hade skapats med fel namn eller i fel resursgrupp.**
   - *Test:* Kontrollerade resurserna i Azure Portal (`5 of 5` visade `crwaypointraffi` i `RaffiMedzadaghlian`) samt `az acr list --resource-group RaffiMedzadaghlian -o table`, och startade därefter körning `46020191048` 4 minuter senare utan att ändra namn eller kod.
   - *Resultat:* Körning `46020191048` hittade `crwaypointraffi.azurecr.io` och blev helt grön, vilket bevisade att felet i `46019608934` berodde på fördröjd DNS-propagering. **Utesluten.**

## Improvement, measured

**Förbättring:** Lagt till `paths-ignore` för `docs/**` och `**/*.md` i [`.github/workflows/deploy-container-app-pipeline.yml`](../.github/workflows/deploy-container-app-pipeline.yml) så att rena dokumentationsändringar aldrig startar ett containerbygge eller en Azure-driftsättning.

- **Före:** Av de **3 senaste rena dokumentations-commitsen** på `main` efter att Container Apps-pipelinen lades till (`ad0ed3a`, `ff446c5` och `1354ff9`) utlöste **3 av 3 (100 %)** `Deploy Container App` i onödan – och den sista (`1354ff9`) resulterade i en röd pipeline eftersom ACR var nedstädat.
- **Efter:** Med `paths-ignore` på plats startar en ren push av dokumentation (t.ex. `docs/incident-report.md` och `README.md`) **0 körningar (0 %)** av `Deploy Container App`, medan `Build and Test Pipeline` fortsätter att köras och validera repot. *(Verifieras i `gh run list` vid push av endast markdown-filer efter att workflow-ändringen ligger på `main`.)*
