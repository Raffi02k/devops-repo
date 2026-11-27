# Modul 10: Säkerhet – Hemligheter, Minsta Behörighet & Leveranskedjan

Denna dokumentation sammanfattar genomförandet av **Modul 10** i kursen DevOps utveckling. Målet med modulen är att praktiskt säkerställa och bevisa att repot saknar hemligheter, förstå hur incidenter hanteras vid en läcka, samt granska att identiteter i molnet följer principen om minsta möjliga behörighet (*Least Privilege*).

---

## 🎯 Kärnfilosofi: Veta, inte anta

Inom modern DevOps och molndrift bygger säkerhet på principen **Secure by Default**:
* Vi *antar* inte att koden saknar lösenord – vi *letar och bevisar det*.
* **Bästa skyddet är en hemlighet som inte finns:** Genom att använda **OIDC** (OpenID Connect) loggar vår pipeline in i Azure utan statiska lösenord eller API-nycklar. Ett lösenord som inte existerar kan aldrig läcka!

---

## 🔑 1. Var våra hemligheter finns idag

Vi inspekterade de hemligheter som lagras i repots GitHub Secrets:

```bash
gh secret list
```

**Resultat:**
```text
NAME                   UPDATED         
AZURE_CLIENT_ID        about 6 days ago
AZURE_SUBSCRIPTION_ID  about 6 days ago
AZURE_TENANT_ID        about 6 days ago
```

### Analys av hemligheterna:
Dessa tre värden är **inte lösenord** – de är publika/funktionella identifierare (ID-nummer):
* En angripare som kommer över dessa tre ID:n kan **inte** logga in i Azure.
* Azure accepterar endast inloggningar som backas upp av ett kryptografiskt signerat JWT-token från GitHub Actions, låst till repot `Raffi02k/devops-repo` och grenen `main`.
* De lagras under Secrets endast för att maskeras (`***`) och inte synas i byggloggarna.

---

## 🔍 2. Genomsökning av Git-historiken

Eftersom Git sparar alla tidigare commits i ett oföränderligt träd, räcker det inte att kontrollera den senaste commiten. Om en hemlighet någonsin committats finns den kvar i historiken.

Vi sökte på två oberoende sätt:

### A. Automatiserad skanning med Gitleaks
Vi körde branschstandardverktyget **Gitleaks** via dess officiella Docker-container mot repots fullständiga historik:

```bash
docker run \
  --rm \
  -v "$PWD:/repo" \
  ghcr.io/gitleaks/gitleaks:v8.30.1 \
  git /repo \
  --no-banner \
  --verbose \
  --redact
```

**Resultat:**
```text
10:30AM INF 61 commits scanned.
10:30AM INF scanned ~53280027 bytes (53.28 MB) in 2.03s
10:30AM INF no leaks found
```
Alla 61 commits i repots historik granskades utan några fynd.

### B. Manuell granskning med regex
Ett verktyg hittar bara vad dess fördefinierade regler känner igen. För att fånga lösenord inbäddade i anslutningssträngar eller URL:er (`user:password@host`) kördes en manuell sökning över alla commits och diffar:

```bash
git log \
  --all \
  -p \
  --format='commit %h %s' | grep -E -i '^commit|password=|://[^:/@ ]+:[^@ ]+@'
```

**Analys av träffarna:**
1. `CONNECTION_STRING="...Password=y..."` (commit `a3c5b6e`):
   * En dummy-sträng skapad i Modul 08 specifikt för att testa larmet vid framkallade 500-fel.
2. `connectionString: '...Password=${sqlAdminPassword}...'` (commit `41548bf`, `500045e`):
   * Bicep-kod med variabelinterpolering; inga skarpa lösenord lagras i mallen.
3. `Password=<password>` och `User ID=user;Password=password` (commit `1dca8e4`, `cee9a7e`):
   * Generisk exempelkod och dokumentation från ursprungsprojektet Waypoint (Modul 04).

👉 **Slutsats:** Ingen skarp hemlighet har någonsin committats till repot.

---

## 🚨 3. Incidenthantering: Om en hemlighet läcker

Om en hemlighet råkar committas uppstår en säkerhetsincident.

### Varför räcker det inte att ta bort filen i en ny commit?
1. **Historiken är intakt:** Commiten där filen lades till finns kvar i `.git`-databasen.
2. **Klonade repon:** Alla som redan har klonat repot (kollegor, byggservrar eller angripare) har filen sparad lokalt. Att köra `git rebase` eller ta bort filen ändrar inte andras kloner.

### De tre obligatoriska åtgärderna vid en läcka:
```text
1. ROTERA (Rotate)          2. UNDERSÖK (Audit)          3. DOKUMENTERA (Post-mortem)
┌───────────────────────┐   ┌───────────────────────┐   ┌───────────────────────┐
│ Byt lösenordet/nyckeln│   │ Granska loggar och    │   │ Skriv en incident-    │
│ omedelbart i källan   │──>│ behörigheter för att  │──>│ rapport för att       │
│ (Azure/databasen) så  │   │ se vem som haft access│   │ förhindra upprepning  │
│ gamla värdet dör.     │   │ och vad som gjorts.   │   │ i framtiden.          │
└───────────────────────┘   └───────────────────────┘   └───────────────────────┘
```

---

## 🛡️ 4. Minsta möjliga behörighet (*Least Privilege*)

Principen om minsta behörighet innebär att en identitet endast ges behörighet till det den behöver, på den mest begränsade nivån möjlig.

Vi kontrollerade pipeline-identitetens rolltilldelningar i Azure:

```bash
NAME="raffi"
RESOURCE_GROUP="RaffiMedzadaghlian"
IDENTITY_NAME="id-waypoint-pipeline-$NAME"

PRINCIPAL_ID=$(az identity show \
  --name "$IDENTITY_NAME" \
  --resource-group "$RESOURCE_GROUP" \
  --query principalId \
  --output tsv)

az role assignment list \
  --assignee "$PRINCIPAL_ID" \
  --all \
  --query "[].{role:roleDefinitionName, scope:scope}" \
  --output table
```

**Resultat:**
```text
Role         Scope
-----------  -------------------------------------------------------------------------------------
Contributor  /subscriptions/f99067e0-7664-4125-bc58-871a62825f4c/resourcegroups/RaffiMedzadaghlian
```

### Granskning av scope:
* Identiteten har rollen `Contributor` strikt avgränsad till **resursgruppen `RaffiMedzadaghlian`**.
* Identiteten har **inga** behörigheter på prenumerationsnivå (`/subscriptions/...`).
* Ingen identitet i pipelinen har rätt att tilldela nya roller (vilket förhindrar privilegieeskalering).

---

## 🧱 5. Ytterligare skyddsmekanismer inom DevOps

| Område | Risk | Skyddsåtgärd |
|---|---|---|
| **Leveranskedjan (*Software Supply Chain*)** | En tagg som `@v4` på en GitHub Action kan ändras i smyg av ägaren. | Fäst externa actions till en specifik kryptografisk **commit-hash** (SHA). |
| **Sårbarheter (*CVE*)** | Bibliotek och bas-images innehåller kända säkerhetshål. | Skanna containern med verktyg som **Trivy** och använd automatiserade uppdateringar (Dependabot). |
| **Icke-root i containrar** | Om appen kör som `root` får en intrångsgörare full kontroll över containern. | Kör containern som vanlig användare (i vår Dockerfile: `USER node`). |
| **Katastrofåterställning** | Databortfall eller utdragen nertid vid krasch. | Arbeta med definierade mått för **RPO** och **RTO**, och provkör återställning regelbundet. |

### RPO och RTO i korthet:
* **RPO (*Recovery Point Objective*):** Hur mycket data organisationen har råd att förlora (tiden mellan senaste backupen och felet).
* **RTO (*Recovery Time Objective*):** Hur lång tid återställningen får ta innan systemet är i full drift igen.
