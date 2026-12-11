# Runbook

Waypoint är en länkförkortare skriven i Node.js 24 (`src/`) med inbyggd hälsokontroll (`/health`).
Systemet körs i **Azure Container Apps** som appen **`ca-waypoint-raffi`** inuti miljön **`cae-waypoint-raffi`** i resursgruppen **`RaffiMedzadaghlian`** (Sweden Central), med containerbilder i **`crwaypointraffi`**.

* **Produktion-URL:** `https://ca-waypoint-raffi.happywave-4eaa4fa9.swedencentral.azurecontainerapps.io`
* **Hälsokontroll:** `https://ca-waypoint-raffi.happywave-4eaa4fa9.swedencentral.azurecontainerapps.io/health`

*(Obs: Den äldre App Service-konfigurationen i `infra/main.bicep` och `.github/workflows/infra-deploy-pipeline.yml` från Modul 04–08 ligger kvar inaktiverad på `workflow_dispatch` för att undvika löpande B1-kostnader.)*

## Deploy

All driftsättning sker via GitHub Actions-pipelinen [`.github/workflows/deploy-container-app-pipeline.yml`](../.github/workflows/deploy-container-app-pipeline.yml) med lösenordslös OIDC-inloggning (`id-waypoint-pipeline-raffi`).

1. **Kontrollera att ACR finns (om resursgruppen tidigare har städats):**
   Registret `crwaypointraffi` måste finnas i `RaffiMedzadaghlian` med `AcrPush` på `id-waypoint-pipeline-raffi` och `AcrPull` på `id-waypoint-raffi` (annars stoppar steget `Verify ACR and Wait for DNS` tidigt).
2. **Skicka ändringen till `main`:**
   * För kod- eller infrastrukturändringar: `git push origin main` (triggar både `Build and Test Pipeline` och `Deploy Container App` automatiskt).
   * För en manuell driftsättning utan ny kod-commit: gå till **Actions -> Deploy Container App -> Run workflow** på GitHub (eller kör `gh workflow run deploy-container-app-pipeline.yml`).
   * *(Rena dokumentationsändringar under `docs/**` och `**/*.md` hoppas över av `Deploy Container App` tack vare `paths-ignore`.)*
3. **Verifiera att driftsättningen lyckades:**
   * Öppna **Actions** på GitHub och bekräfta att både **Build and Test Pipeline** och **Deploy Container App** (inklusive steget **Smoke Test Container App**) är gröna (`success`).
   * Kontrollera live-endpointen i terminalen (väntar på `200 OK` och rätt `version`):
     ```bash
     curl -i https://ca-waypoint-raffi.happywave-4eaa4fa9.swedencentral.azurecontainerapps.io/health
     ```

## Roll back

Container Appen är konfigurerad med `activeRevisionsMode: 'Multiple'` i [`infra/modules/container-app.bicep`](../infra/modules/container-app.bicep), så tidigare revisioner finns sparade. Om en ny driftsättning orsakar fel flyttas all trafik tillbaka till föregående fungerande revision utan ombyggnad:

1. **Lista revisionerna för att hitta den senaste stabila revisionens namn:**
   ```bash
   az containerapp revision list \
     --name "ca-waypoint-raffi" \
     --resource-group "RaffiMedzadaghlian" \
     --output table
   ```
2. **Flytta 100 % av trafiken tillbaka till den stabila revisionen (`<PREVIOUS_REVISION>`) och 0 % till den felaktiga (`<BROKEN_REVISION>`):**
   ```bash
   az containerapp ingress traffic set \
     --name "ca-waypoint-raffi" \
     --resource-group "RaffiMedzadaghlian" \
     --revision-weight "<PREVIOUS_REVISION>=100" "<BROKEN_REVISION>=0"
   ```
3. **Verifiera att den tidigare versionen svarar igen:**
   ```bash
   for i in {1..10}; do
     curl -s "https://ca-waypoint-raffi.happywave-4eaa4fa9.swedencentral.azurecontainerapps.io/health" | grep "version"
   done
   ```
   När alla 10 svar visar föregående `version` är återställningen klar. *(Nästa gröna push till `main` skapar en ny revision som får 100 % trafik igen eftersom `latestRevision: true` är satt i Bicep-mallen.)*

## Logs

* **Pipeline- och byggloggar:** Öppna **Actions** i GitHub-repot och klicka på aktuell körning, eller kör i terminalen:
  ```bash
  gh run list --limit 10
  gh run view <RUN_ID> --log-failed
  ```
* **Applikationsloggar (live i Azure Portal):** Gå till Azure Portal -> Resource group **`RaffiMedzadaghlian`** -> Container App **`ca-waypoint-raffi`** -> **Monitoring** -> **Log stream**.
* **Applikationsloggar via Azure CLI:**
  ```bash
  az containerapp logs show \
    --name "ca-waypoint-raffi" \
    --resource-group "RaffiMedzadaghlian" \
    --follow
  ```
* **Systemloggar (vid image pull-fel eller containerkrascher vid start):**
  ```bash
  az containerapp logs show \
    --name "ca-waypoint-raffi" \
    --resource-group "RaffiMedzadaghlian" \
    --type system \
    --tail 20
  ```

## Last tested

* **2026-12-11** (run `48860421849`): `Deploy Container App` verifierade ACR + DNS, byggde imagen i `crwaypointraffi`, driftsatte revision `ca-waypoint-raffi--0000005` via Bicep och fick `HTTP/2 200` (`"version": "1.1.0"`) mot `/health`.
* **2026-11-27** (run `46020191048`): `Deploy Container App` byggde imagen i ACR, driftsatte revision `ca-waypoint-raffi--0000004` via Bicep och fick `200 OK` i steget `Smoke Test Container App`.
* **2026-12-04** (run `47339266477` på commit `da4c511`): `Build and Test Pipeline` gick igenom grönt efter `paths-ignore`-uppdateringen och hoppade över onödig Azure-deploy på rena dokumentationsändringar.

## Evidence

* **2026-11-20** (Modul 09): Efter driftsättning av version `1.1.0` (`ca-waypoint-raffi--0000002` i run `44748785816`) och 50/50-trafikdelning gjordes en full rollback till version `1.0.0` (`ca-waypoint-raffi--0000001`) med kommandot:
  ```bash
  az containerapp ingress traffic set \
    --name "ca-waypoint-raffi" \
    --resource-group "RaffiMedzadaghlian" \
    --revision-weight "ca-waypoint-raffi--0000001=100" "ca-waypoint-raffi--0000002=0"
  ```
* Efteråt kördes 10 anrop mot `https://ca-waypoint-raffi.happywave-4eaa4fa9.swedencentral.azurecontainerapps.io/health` och **samtliga 10 svarade med `"version": "1.0.0"`**.

## Why it is built this way

1. **Lösenordslös inloggning med OIDC (`azure/login` + `id-waypoint-pipeline-raffi`)**
   * *Vad det skyddar mot:* Utan OIDC hade statiska client secrets för Azure behövts i GitHub. Om en sådan hemlighet läcker kan vem som helst använda den var som helst. Med OIDC finns inget lösenord att läcka, och Azure accepterar bara kortlivade tokens som kommer direkt från `Raffi02k/devops-repo` på grenen `main`.
2. **Minsta möjliga behörighet (*Least Privilege*) med separata identiteter (`AcrPush` vs `AcrPull`) och resursgruppsavgränsning**
   * *Vad det skyddar mot:* Om appen bara körde på samma identitet som pipelinen (`Contributor` + `AcrPush`), skulle en sårbarhet i applikationen kunna användas för att radera resurser eller pusha manipulerade images. Dessutom saknar pipelinen rätt att dela ut roller – annars hade en komprometterad pipeline kunnat ge sig själv högre rättigheter. All behörighet slutar på resursgruppen `RaffiMedzadaghlian` (aldrig på hela prenumerationen).
3. **Deklarativ infrastruktur i Bicep (`infra/main-container-apps.bicep`) och skalning till noll (`minReplicas: 0`)**
   * *Vad det skyddar mot:* Utan Bicep uppstår driftavvikelse (*configuration drift*) där manuella portaländringar gör att miljön inte går att återskapa exakt efter nedstädning. Med `activeRevisionsMode: 'Multiple'` och `minReplicas: 0` undviks både långsamma kod-ombyggnader vid rollback och löpande kostnader när ingen använder appen.
4. **Kvalitetsgrindar i CI, `paths-ignore` och ACR/DNS-förkontroll i CD**
   * *Vad det skyddar mot:* Utan `Build and Test Pipeline` som egen grind (`npm test` + Conventional Commits) når trasig kod Azure. Utan `paths-ignore` på `docs/**` och `**/*.md` skapas falska röda körningar på dokumentationspushes när labbresurser är nedstädade, och utan ACR/DNS-kontrollen i pipelinen kraschar nyuppsatta register med `no such host` (se [`docs/incident-report.md`](incident-report.md)).
5. **Icke-root i containern (`USER node`) och skannad Git-historik (Gitleaks + `git log`)**
   * *Vad det skyddar mot:* Utan `USER node` i `Dockerfile` får en angripare som tar sig in i Node-processen fulla `root`-rättigheter inne i containern. Utan skanning av hela Git-historiken kan gamla borttagna lösenord fortfarande läsas av alla som klonar repot.
