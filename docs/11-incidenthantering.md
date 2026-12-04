# Modul 11: Incidenthantering & Skuldfri Post-Mortem

Denna dokumentation sammanfattar **Modul 11** i kursen DevOps utveckling. Till skillnad från tidigare moduler byggs ingen ny Azure-resurs den här veckan – i stället ligger fokus på **incidenthantering**, **hypotesdriven felsökning** och att skriva en **skuldfri post-mortem** ([`docs/incident-report.md`](incident-report.md)), som är ett av de två bedömda dokumenten i projektarbetet.

---

## 🚨 Vad är en incident & De fyra faserna

En **incident** uppstår när systemet slutar göra det användarna förväntar sig (t.ex. felkoder, nertid, en röd pipeline eller förlorad data).

Alla incidenter följer fyra faser i samma ordning:

```text
1. UPPTÄCK                  2. MILDRA (Mitigate)        3. ÅTGÄRDA (Fix)            4. LÄR (Post-mortem)
┌───────────────────────┐   ┌───────────────────────┐   ┌───────────────────────┐   ┌───────────────────────┐
│ Larm, röd pipeline    │   │ Stoppa skadan för     │   │ Hitta grundorsaken i  │   │ Skuldfri genomgång:   │
│ eller felrapport från │──>│ användarna direkt     │──>│ kod/mall och rätta    │──>│ vad hände, varför och │
│ användare.            │   │ (t.ex. rollback).     │   │ felet permanent.      │   │ vad ändrar vi nu?     │
└───────────────────────┘   └───────────────────────┘   └───────────────────────┘   └───────────────────────┘
```

### Viktiga begrepp:
* **Mildra (*Mitigate*) vs Åtgärda (*Fix*):** Att *mildra* stoppar skadan direkt för användarna (t.ex. trafik-rollback i Container Apps). Att *åtgärda* tar bort grundorsaken i kod eller konfiguration.
* **Återställningstid (*Time to Restore Service* / MTTR):** `Tid till upptäckt + Tid till mildring`. Ingen av delarna kräver att du redan förstår rotorsaken — därför minskar bra larm och snabb rollback återställningstiden drastiskt.
* **SLI, SLO & Felbudget (*Error Budget*):**
  * **SLI:** Det man mäter (t.ex. andel anrop till `/health` som svarar `200 OK`).
  * **SLO:** Målet (t.ex. `99 %`).
  * **Felbudget:** `100 % - SLO = 1 %` – hur mycket fel tjänsten "får" ha innan fokus måste flyttas från nya funktioner till stabilitet.
* **Skuldfri (*Blameless*) post-mortem:** Frågan är aldrig *"vems fel var det?"*, utan **"vad i systemet gjorde att felet kunde gå igenom?"**. Varje åtgärd ska vara konkret och uppföljningsbar.
* **Hypotesdriven felsökning:** Ställ upp en testbar **hypotes** → utför en **mätning** (kommando/logg) → **uteslut eller bekräfta**.
* **AI som stöd:** Ett AI-verktyg kan sortera loggar, föreslå hypoteser och strukturera utkast, men ett AI-förslag är **alltid bara en hypotes** tills det verifierats mot verkliga loggar. Känsliga uppgifter och persondata ska aldrig klistras in.

---

## 🛠 Kommandon som användes i felsökningen

### 1. Lista misslyckade GitHub Actions-körningar
```bash
# Lista de 10 senaste misslyckade pipeline-körningarna
gh run list --status failure --limit 10
```

### 2. Granska felloggar från de specifika incidenterna
```bash
# Visa exakt fellogg för körning 45983742513 (saknat Container Registry crwaypointraffi)
gh run view 45983742513 --log-failed

# Visa exakt fellogg för körning 46019608934 (DNS-propagering: no such host)
gh run view 46019608934 --log-failed
```

### 3. Kontrollera status på övriga körningar och resurser
```bash
# Lista de 10 senaste körningarna (både gröna och röda) med detaljer
gh run list --limit 10

# Se vilka filer som faktiskt ändrades i commiten som utlöste felet
git show --stat 1354ff9

# Kontrollera vilka resurser som finns aktiva i resursgruppen i Azure
az resource list \
  --resource-group RaffiMedzadaghlian \
  --query "[].{Name:name, Type:type}" \
  --output table
```

---

## 📄 Bedömd incidentrapport

Själva den skuldfria incidentrapporten (på VG-nivå med uteslutna hypoteser och mätbar förbättring) finns i:
* [`docs/incident-report.md`](incident-report.md)
