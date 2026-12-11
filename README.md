# DevOps Kursrepo – YH Utbildning

Detta repository används under min yrkeshögskoleutbildning (YH) i kursen **DevOps utveckling**.

Projektet byggs upp steg för steg vecka för vecka genom praktiska moduler – från grundläggande arbetssätt, versionshantering och CI/CD-pipelines till molndriftsättning i Azure, infrastruktur som kod (IaC), containrar och observerbarhet.

---

## 📚 Kursmoduler & Progress

| Modul | Område | Status / Innehåll |
|:---:|---|---|
| **01** | **DevOps som arbetssätt** | Klar – Värdeflödeskarta (VSM), flaskhalsanalys och DORA-mått ([docs/01-delivery-analysis.md](docs/01-delivery-analysis.md)) |
| **02** | **Versionshantering** | Klar – Trunk-based development, PR-mall, CODEOWNERS, SemVer och releasetagg `v0.1.0` ([docs/02-branching-strategy.md](docs/02-branching-strategy.md)) |
| **03** | **Kontinuerlig integration (CI)** | Klar – GitHub Actions pipeline, lokala bygg-/testskript, commit-validering och kvalitetsgrindar ([docs/03-ci-pipeline.md](docs/03-ci-pipeline.md)) |
| **04** | **Azure App Service** | Klar – Driftsättning via Azure CLI, resursgrupper, App Service Plan, hälskontroll och kostnadskontroll ([docs/04-Azure.md](docs/04-Azure.md)) |
| **05** | **CI/CD till Azure** | Klar – Automatiserad CD-pipeline med GitHub Actions, OIDC-autentisering, zip-deploy och smoke test ([docs/05-cicd-azure.md](docs/05-cicd-azure.md)) |
| **06** | **Bicep (IaC)** | Klar – Deklarativ infrastruktur med Bicep-moduler, Azure SQL Database, parameterfiler (.bicepparam) samt automatiserad pipeline med What-If och OIDC ([docs/06-bicep-iac.md](docs/06-bicep-iac.md)) |
| **07** | **Containrar** | Klar – Dockerfile, multi-arch byggen (`linux/amd64`), Azure Container Registry (ACR), RBAC (`AcrPush`) och Azure Budgets ([docs/07-containrar.md](docs/07-containrar.md)) |
| **08** | **Observerbarhet** | Klar – Log Analytics Workspace, KQL-frågor, diagnostikinställningar, Action Groups och automatiserade larm (`alerts.bicep`) ([docs/08-observerbarhet.md](docs/08-observerbarhet.md)) |
| **09** | **Container Apps** | Klar – Azure Container Apps (ACA), Least Privilege med Managed Identity (`AcrPull`), Bicep-mallar (`container-app.bicep`), serverlös skalning (`0-3`), och CI/CD-pipeline ([docs/09-container-apps.md](docs/09-container-apps.md)) |
| **10** | **Säkerhet** | Klar – Hemlighetsgranskning med Gitleaks & git log, säker hantering av läckor (rotering), minsta behörighet (Least Privilege) i Azure RBAC, OIDC och leveranskedjesäkerhet ([docs/10-sakerhet.md](docs/10-sakerhet.md)) |
| **11** | **Incidenthantering** | Klar – Skuldfri post-mortem (VG-nivå) med tidslinje, orsak, uteslutna hypoteser, AI-utvärdering och mätbar pipeline-förbättring ([docs/incident-report.md](docs/incident-report.md), [docs/11-incidenthantering.md](docs/11-incidenthantering.md)) |
| **12** | **Förbättring och redovisning** | Klar – Drifthandbok på VG-nivå (deploy, rollback, loggar, bevis och arkitekturval) samt slutkontroll inför inlämning ([docs/runbook.md](docs/runbook.md), [docs/12-forbattring-och-redovisning.md](docs/12-forbattring-och-redovisning.md)) |

---

## 🛠 Repots struktur & verktyg

```text
devops-repo/
├── .dockerignore                           # Exkluderar filer och kataloger från Docker-byggkontext
├── .github/
│   ├── workflows/
│   │   ├── build-test-pipeline.yml         # CI-pipeline som körs vid push/PR mot main
│   │   ├── deploy-app-service-pipeline.yml # CD-pipeline med OIDC-driftsättning till Azure (Legacy)
│   │   ├── deploy-container-app-pipeline.yml # CD-pipeline för Container Apps med OIDC och Bicep
│   │   └── infra-deploy-pipeline.yml       # IaC-pipeline för App Service (ersatt i Modul 09)
│   ├── CODEOWNERS                          # Automatisk tilldelning av granskare
│   └── pull_request_template.md            # Mall för Pull Requests med kvalitetsfrågor
├── Dockerfile                              # Optimerad containerdefinition (Node.js 24-slim, icke-root)
├── docs/                                   # Kursdokumentation och modulrapporter
│   ├── 11-incidenthantering.md             # Modul 11 teori, felsökningskommandon och sammanfattning
│   ├── 12-forbattring-och-redovisning.md   # Modul 12 sammanfattning, failed change vs CI-grind och inlämning
│   ├── incident-report.md                  # Skuldfri post-mortem / incidentrapport (Modul 11)
│   └── runbook.md                          # Drifthandbok för systemet (Modul 12)
├── infra/                                  # Infrastruktur som kod (IaC) i Bicep
│   ├── budget.bicep                        # Azure Budgets kostnadsbevakning och tidiga larm
│   ├── container-apps.bicepparam           # Parameterfil för Container Apps
│   ├── dev.bicepparam                      # Parameterfil för App Service
│   ├── identity.bicep                      # Hanterad identitet och OIDC-federering
│   ├── main-container-apps.bicep           # Huvudmall för Container Apps
│   ├── main.bicep                          # Huvudmall för App Service
│   └── modules/
│       ├── alerts.bicep                    # Larmregel (high-error-rate) och Action Group (e-post)
│       ├── app-service.bicep               # App Service (Linux, Node.js 24) & diagnostikinställning
│       ├── app-service-plan.bicep          # App Service Plan (Linux B1)
│       ├── container-app.bicep             # Container Apps miljö och app (skala 0-3, multiple revisions)
│       ├── container-registry.bicep        # Azure Container Registry (crwaypointraffi)
│       ├── contributor-role.bicep          # Rollfördelning för pipeline-identitet
│       ├── log-analytics.bicep             # Central Log Analytics Workspace
│       ├── pull-identity.bicep             # Användartilldelad identitet för AcrPull
│       └── sql-database.bicep              # Azure SQL Database och Server (brandvägg & AAD-auth)
├── scripts/
│   ├── build.sh                            # Bygg- och strukturkontroll (körs lokalt & i CI)
│   ├── check-commit-messages.sh            # Validerar Conventional Commits
│   ├── deploy-app-service.sh               # Paketerar och driftsätter via Azure CLI
│   ├── health-check.sh                     # Hälskontroll av rullad applikation (pollning)
│   ├── provision-app-service.sh            # Etablerar plan, webbapp och identitet i Azure
│   ├── teardown-app-service.sh             # Raderar webbapp och plan i Azure samt listar kvarvarande resurser
│   └── test.sh                             # Funktionella och strukturella tester
├── src/                                    # Waypoint webbapplikation (Node.js 24)
└── README.md
```

---

## 🚀 Köra skripten lokalt & CI-tester

Innan du pushar eller öppnar en Pull Request kan du köra testerna lokalt i terminalen:

```bash
# Kör byggkontrollen
./scripts/build.sh

# Kör testsviten (enhetstester)
./scripts/test.sh

# Validera dina senaste commit-meddelanden (Conventional Commits)
./scripts/check-commit-messages.sh
```

---

## 🔍 Kontrollera status och drifthälsa ("Kika")

Använd dessa skript och kommandon för att kontrollera att dina servrar, containrar och Azure-resurser mår bra:

### 1. Testa drifthälsa (Smoke Test)
```bash
# Testa lokal Node.js-app (port 3000)
./scripts/health-check.sh "http://localhost:3000/health"

# Testa lokal Docker-container (port 8080) och verifiera commit-ID
./scripts/health-check.sh "http://localhost:8080/health" "$(git rev-parse HEAD)"

# Testa skarp applikation i Azure
./scripts/health-check.sh "https://app-waypoint-raffi.azurewebsites.net/health"
```

### 2. Kika på status för dina appar i Azure
```bash
# Lista webbappar och se om de är "Running" eller "Stopped"
az webapp list \
  --resource-group RaffiMedzadaghlian \
  --query "[].{Namn:name, Status:state, URL:defaultHostName}" \
  --output table

# Se alla aktiva resurser i resursgruppen (planer, databaser, identiteter)
az resource list \
  --resource-group RaffiMedzadaghlian \
  --query "[].{Namn:name, Typ:type}" \
  --output table

# Se vilka Docker-taggar som finns uppladdade i Azure Container Registry (ACR)
az acr repository show-tags \
  --name crwaypointraffi \
  --repository waypoint \
  --output table

# Se alla aktiva Container App-revisioner, repliker och trafikfördelning (Modul 09)
az containerapp revision list \
  --name "ca-waypoint-raffi" \
  --resource-group "RaffiMedzadaghlian" \
  --output table

# Hämta URL (FQDN) för Azure Container App
az containerapp show \
  --name "ca-waypoint-raffi" \
  --resource-group "RaffiMedzadaghlian" \
  --query properties.configuration.ingress.fqdn \
  --output tsv
```

### 3. Trafikdelning & Blixtsnabb Rollback (Container Apps)
```bash
# Dela trafiken 50/50 mellan två revisioner (Canary testing)
az containerapp ingress traffic set \
  --name "ca-waypoint-raffi" \
  --resource-group "RaffiMedzadaghlian" \
  --revision-weight "<GAMMAL_REVISION>=50" "<NY_REVISION>=50"

# Testa trafikfördelning live i en loop (visar hur anropen växlar mellan versionerna)
APP_URL=$(az containerapp show --name "ca-waypoint-raffi" --resource-group "RaffiMedzadaghlian" --query properties.configuration.ingress.fqdn -o tsv)
for i in {1..10}; do curl -s "https://$APP_URL/health" | grep "version"; done

# Omedelbar rollback på 2 sekunder (flytta 100% tillbaka till stabil revision)
az containerapp ingress traffic set \
  --name "ca-waypoint-raffi" \
  --resource-group "RaffiMedzadaghlian" \
  --revision-weight "<STABIL_REVISION>=100" "<FELAKTIG_REVISION>=0"
```

### 4. Säkerhetsgranskning & Hemlighetsskanning (Modul 10)
```bash
# Se sparade hemligheter i GitHub (skall endast vara OIDC-identifierare, inga lösenord)
gh secret list

# Skanna hela repots Git-historik efter hemligheter med Gitleaks via Docker
docker run --rm -v "$PWD:/repo" ghcr.io/gitleaks/gitleaks:v8.30.1 git /repo --no-banner --verbose --redact

# Manuell sökning i all Git-historik efter lösenord eller inbäddade credentials
git log --all -p --format='commit %h %s' | grep -E -i '^commit|password=|://[^:/@ ]+:[^@ ]+@'

# Verifiera Minsta behörighet (Least Privilege) för pipelinen i Azure (scope skall sluta på resursgruppen)
az role assignment list \
  --assignee "$(az identity show --name id-waypoint-pipeline-raffi --resource-group RaffiMedzadaghlian --query principalId -o tsv)" \
  --all \
  --query "[].{role:roleDefinitionName, scope:scope}" \
  --output table
```

### 5. Incidenthantering & Felsökning i GitHub Actions (Modul 11)
```bash
# Lista de 10 senaste misslyckade pipeline-körningarna
gh run list --status failure --limit 10

# Visa felloggen från en specifik körning
gh run view 45983742513 --log-failed
gh run view 46019608934 --log-failed

# Lista de 10 senaste körningarna totalt (t.ex. för att verifiera paths-ignore efter docs-push)
gh run list --limit 10
```

---

## 🚀 Starta upp allt igen (Startup)

Om du har stängt ner dina resurser och vill starta upp allt (infrastruktur via Bicep, App Service, databas, hälskontroll och GitHub-integration) med ett enda skript:

```bash
./scripts/start-all.sh
```

---

## 🛑 Kostnadskontroll & Stänga ner (Teardown)

En viktig princip inom DevOps och molndrift är att **inte låta resurser stå och ticka pengar** när de inte används (särskilt App Service Plan på B1-nivå och Container Registry).

### Snabb nedstängning med skriptet:
```bash
# 1. Standard (Snabb): Raderar App Service och App Service Plan – stoppar timdebiteringen direkt!
./scripts/teardown-app-service.sh

# 2. Full städning: Raderar även larmregel, Action Group, Log Analytics Workspace, ACR och SQL-server:
./scripts/teardown-app-service.sh --all
```

*(Identiteterna och Container Apps i viloläge kostar 0 kr).*

### Kvarvarande resurser efter nedstängning (0 kr i viloläge):

| Resurs i Azure | Typ | Vad den gör & varför den kostar 0 kr |
|---|---|---|
| `ca-waypoint-raffi` | Container App | Själva container-applikationen (Modul 09). Konfigurerad med `minReplicas: 0` så den skalar ner till noll och kostar **0 kr** utan trafik. |
| `cae-waypoint-raffi` | Container Apps Environment | Den serverlösa plattformsmiljön runt Container Appen. Ingen fast timkostnad (**0 kr** i viloläge). |
| `id-waypoint-pipeline-raffi` | Managed Identity | Identiteten som GitHub Actions använder via OIDC (`Contributor` på resursgruppen). Möjliggör automatisk driftsättning utan lösenord (**0 kr**). |
| `id-waypoint-raffi` | Managed Identity | Appens egen identitet för *Least Privilege* (`AcrPull` på registret när ACR är skapat). (**0 kr**). |
| `id-rg-lock` | Managed Identity | Skolans/plattformens skyddsankare (`purpose: rg-delete-lock-anchor`) som hindrar att resursgruppen råkas raderas (**0 kr – ska aldrig tas bort**). |

*(Alla resurser som tickar löpande tim-/dygnskostnad – App Service Plan B1, Container Registry `crwaypointraffi`, SQL Server och Log Analytics – tas bort helt av `./scripts/teardown-app-service.sh --all`).*

---

## 🐳 Docker: Bygga & köra containern lokalt

Snabbreferens för att testa containerbygget lokalt:

```bash
# 1. Bygg imagen och baka in commit-ID
TAG=$(git rev-parse --short HEAD)
docker build \
  --build-arg COMMIT=$(git rev-parse HEAD) \
  -t waypoint:$TAG \
  .

# 2. Starta containern isolerat i bakgrunden på port 8080
docker run -d --rm --name waypoint -p 8080:8080 waypoint:$TAG

# 3. Kolla realtidsloggar från appen
docker logs waypoint

# 4. Stoppa containern
docker stop waypoint
```

---

## 📄 Rapporter & Bedömda Dokument

- [Runbook](docs/runbook.md)
- [Incident report](docs/incident-report.md)

