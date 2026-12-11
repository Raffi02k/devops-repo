# Modul 12: Förbättring och Redovisning

Denna dokumentation sammanfattar **Modul 12** – kursens avslutande modul i DevOps utveckling. Fokus ligger på att dokumentera hur systemet drivs i praktiken via en **drifthandbok** ([`docs/runbook.md`](runbook.md)) så att någon annan kan ta över driften, förstå skillnaden mellan olika pipeline-fel samt göra slutkontrollen inför inlämning av projektarbetet.

---

## 📖 Vad en drifthandbok (*Runbook*) är

En **drifthandbok** är en steg-för-steg-manual skriven för en person som **inte själv byggde systemet** och som tar över driften i morgon med bara handboken framför sig.

Den måste ge konkreta kommandon och exakta steg (inte bara att *"det går att backa"*) och svara på tre centrala frågor:

1. **Deploy:** Hur driftsätter jag en ändring och hur verifierar jag att det fungerade?
2. **Roll back:** Hur återställer jag systemet till föregående fungerande version om något går sönder?
3. **Logs:** Var hittar jag applikations-, container- och pipeline-loggar och hur öppnar jag dem?

Utöver de tre grundfrågorna innehåller drifthandboken:
* **`Last tested`** – Datum för senaste genomförda driftsättningstest.
* **`Evidence`** – Bevis på när en rollback testades, exakt hur den utfördes och vad `/health` svarade efteråt.
* **`Why it is built this way` (VG)** – Motivering av viktiga arkitektur- och säkerhetsval samt vad som hade kunnat gå fel utan dem.

---

## 🚦 Misslyckade ändringar vs Fungerande kvalitetsgrind

En viktig distinktion i DORA-måttet **andel misslyckade ändringar (*Change Failure Rate*)** är var i kedjan en röd pipeline sker:

| Var körningen blev röd | Vad det betyder | Räknas som misslyckad ändring? |
|---|---|---|
| **Röd i tester (`Build and Test Pipeline`)** | **Grinden fungerar!** Felet fångades lokalt/i CI innan ändringen nådde Azure eller användarna. | ❌ **Nej** |
| **Röd i / efter driftsättning (`Deploy`)** | **Misslyckad ändring (*Failed change*).** Ändringen nådde driftsättningen eller produktion och bröt systemet. | ✅ **Ja** (kräver rollback / åtgärd) |

När något går fel i produktion följer man principen: **backa först** (om en ny version nyligen gått ut) för att minimera nertid för användarna, **läs loggarna sedan** för att hitta grundorsaken.

---

## 📦 Vad som lämnas in i projektarbetet

Bedömningen görs direkt på innehållet i GitHub-repot:

1. **Hela systemet (Modul 03–10):** Koden (`src/`), testerna (`tests/`), Bicep-mallarna (`infra/`), skripten (`scripts/`) och CI/CD-pipelinerna (`.github/workflows/`).
2. **Drifthandboken:** [`docs/runbook.md`](runbook.md) (denna modul).
3. **Incidentrapporten:** [`docs/incident-report.md`](incident-report.md) (Modul 11).

Båda dokumenten är länkade längst ner i [`README.md`](../README.md).

---

## 🔄 Kontinuerlig förbättring (Efter kursen)

Ett DevOps-system blir aldrig "färdigt". Om systemet fortsätter drivas i produktion krävs löpande förvaltning:
* **Återkommande säkerhetsgranskningar:** Nya sårbarheter (CVE) upptäcks varje vecka i paket som var säkra igår, vilket kräver uppdaterade beroenden och regelbunden skanning.
* **Levande drifthandbok:** Varje gång infrastrukturen, portar, URL:er eller pipelines ändras måste `docs/runbook.md` uppdateras samtidigt så att instruktionerna aldrig blir inaktuella.
* **Kostnadskontroll:** Säkerställa att oanvända resurser skalas till noll (`minReplicas: 0`) eller tas ner med `./scripts/teardown-app-service.sh --all`.

---

## ✅ Slutkontroll inför inlämning

```bash
# 1. Kör sista hemlighetsskanningen med Gitleaks (Docker Desktop igång)
docker run --rm -v "$PWD:/repo" ghcr.io/gitleaks/gitleaks:v8.30.1 git /repo --no-banner --verbose --redact

# 2. Kör manuell historikkoll efter inbäddade lösenord
git log --all -p --format='commit %h %s' | grep -E -i '^commit|password=|://[^:/@ ]+:[^@ ]+@'
```

* Verifiera på GitHub att länkarna **Runbook** och **Incident report** i `README.md` öppnas korrekt.
* Kontrollera att repot är publikt (eller att `neurothrone` är inbjuden under **Settings -> Collaborators**).
* Lämna in länken till GitHub-repot på ItsLearning.
