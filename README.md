# S&OP Planning Tool

Taktisk og strategisk S&OP planlægningsværktøj med scenarieplanlægning, produktfamilier, leveringsperformance og kapacitetsbeslutninger.

## Deploy på Vercel (5 minutter)

### Trin 1 – GitHub
1. Opret et nyt repository på github.com (f.eks. `sop-tool`)
2. Upload `index.html` og `vercel.json` til repositoriet

### Trin 2 – Vercel
1. Gå til [vercel.com](https://vercel.com) og log ind
2. Klik **Add New → Project**
3. Vælg dit GitHub-repository
4. Klik **Deploy** – ingen konfiguration nødvendig

Din app er live på `https://[dit-repo].vercel.app` inden for 60 sekunder.

---

## Funktioner

### Taktisk horisont (4–13 uger)
- Produktfamilie-overblik med tre spørgsmål: Råvarer, Kapacitet, Leverandør
- Justerbare slidere: ordreindgang, leverandørtid, kapacitet, OTIF
- Issues-liste med konkrete handlinger
- Leverandør OTIF-tabel med scenariejustering
- Familiefilter og præsetter

### Strategisk horisont (3–18 måneder)
- Gantt-tidslinje: kapacitetspres + kontraktudløb måned for måned
- Kapacitetsbeslutninger med lead time og investeringsestimat
- Leverandørkontrakter med genforhandlingsdeadline
- Scenarieparametre: vækst, råvarepriser, stabilitet, kapacitetsudvidelse

## Tilpasning

Åbn `index.html` i en editor og find sektionen `// ─── DATA ───`. Her kan du:

- Redigere `T_FAM` – taktiske produktfamilier (lager, kapacitet, kritisk råvare)
- Redigere `S_FAM` – strategiske familier (investerings-lead time, estimat)
- Redigere `SUPPLIERS` – leverandører med OTIF og lead time
- Redigere `S_SUP` – leverandørkontrakter med udløbsmåned
