# PQC Readiness Calculator & GRC Dashboard

**A one-file tool that tells you how ready your organization is for the post-quantum cryptography (PQC) transition — and exactly what to fix first.**

When large quantum computers arrive, today's encryption (RSA, ECC, DH) will break. Regulators and standards bodies (NIST, CNSA 2.0) are already setting deadlines: **deprecate classical crypto by 2030, disallow it by 2035**. This tool measures your current exposure, scores your readiness, and produces an evidence pack for audits and board reporting.

- **File:** `pqc-calculator.html` — a single HTML file, no installation, no server, no internet required
- **Audience:** junior analysts → senior management (see the role-based guides below)
- **Data stays on your machine:** everything is stored in your browser's local storage; nothing is ever uploaded

---

##  Quick Start (2 minutes)

1. **Double-click `pqc-calculator.html`** — it opens in any modern browser (Chrome, Edge, Firefox, Safari).
2. You'll see the **Dashboard** with sample ("demo") data — 12 fictional assets. A banner tells you you're in demo mode.
3. **Load your real data:** go to the **Inventory** tab → **⇪ Load my assets (CSV / JSON)** → download the CSV template, fill it in with your asset register, and import it. (Demo data is replaced; you can always **Reset to demo data**.)
4. Explore the tabs. Everything recalculates live.

---

##  For Senior Management — The 60-Second View

Open the **Dashboard**. Three numbers tell the story:

| What you see | What it means | What "good" looks like |
|---|---|---|
| **Readiness Score (0–100)** | Overall PQC preparedness across inventory, deployment, agility, governance, and downtime control | **80+ Exceptional** · 65+ Strong · 45+ Moderate · 25+ High Risk · <25 Critical |
| **HNDL Exposure ($M)** | *"Harvest Now, Decrypt Later"* — annualized dollar value of data that adversaries could be capturing **today** and decrypting once quantum computers exist | $0 — every exposed dollar is a future breach |
| **Gap % (Gap Analysis tab)** | How much of the NIST target state (FIPS 203/204/205, IR 8547, CNSA 2.0) you currently meet | 100% — all 22 controls met |

### Board / regulator talking points (built into the tool)

- **The clock is regulatory, not speculative.** NIST IR 8547 deprecates classical public-key crypto in **2030** and disallows it in **2035**. CNSA 2.0 sets US national-security timelines.
- **The risk is already happening.** "Harvest now, decrypt later" means long-lived secrets (S ≥ 10 years: health records, IP, state data) are being recorded by adversaries *now*.
- **Score > 45** is the minimum posture to answer a board or regulator inquiry on quantum readiness (stated on the Dashboard).
- **The prioritized fix list exists.** The **Gap Analysis → Gap Prioritization (P1–P5)** panel ranks open gaps by risk impact — fund P1 and P2 first.
- **Evidence is exportable.** Gap register (CSV), gap summary (JSON), and a CycloneDX CBOM (JSON) are one click — ready for audit packages and GRC platforms.

### Reading the demo baseline (before you import real data)

| Metric | Demo value | Interpretation |
|---|---|---|
| Readiness | **33 — High Risk** | Typical starting point for an unprepared estate |
| Avg QRS (risk score) | 60 | Mid-high per-asset risk |
| HNDL exposure | **$95.6M/yr** | Substantial capture-now-decrypt-later exposure |
| PQC coverage | 4% (1 of 24 instances) | Almost nothing migrated yet |
| Gap score | **7% — Severe Gap** | 1 of 22 NIST controls met |

**Once you import your own register, all numbers reflect your real estate.**

---

##  For Analysts — Tab-by-Tab Guide

### 1. Dashboard
- **Readiness gauge** with band chip (Exceptional → Critical) and the readiness formula breakdown (30% inventory · 25% coverage · 20% agility · 15% governance · 10% downtime control − risk drag).
- **KPI cards:** readiness, HNDL exposure, avg QRS, coverage %.
- **Risk by Algorithm Family** — HNDL $M exposure bars; click to inspect.
- **Exposure Heatmap** — asset × risk matrix; click a row to load that asset into the Calculator.
- **Weakest pillar** and **top exposure** pointers tell you where to start.

### 2. Calculator (per-asset scoring)
Select or create an asset, set its inputs, and see the score instantly:
- **S** = data lifetime in years (how long the data must stay secret)
- **E** = migration effort in months
- **H** = HNDL sensitivity (Yes / No / Partial) — is this data being harvested today?
- **W** = compliance weight (1.0–2.0; regulated data → higher)
- **C** = annual exposure in $M
- **Algorithms** — check what the asset uses (RSA, ECDH, ECDSA, DH, AES, SHA, ML-KEM, ML-DSA, SLH-DSA)
- Output: **QRS** (Quantum Risk Score 1–100, band CRITICAL/HIGH/MODERATE/LOW), **HNDL $**, **Mosca timeline** (years of margin before CRQC vs. migration time)

### 3. Inventory (your asset register)
- Table of all assets with QRS, algorithms, HNDL, phase.
- **⇪ Load my assets** — CSV or JSON import with preview before commit (Replace or Append).
- **⬇ Download CSV template** — columns: `Name, Class, DataLifetimeYears, MigrationMonths, HNDL, ComplianceWeight, AnnualExposureM, Algorithms, Phase` (header aliases accepted; algorithms separated by `| , / ;` or space; HNDL = Yes/No/Partial).
- **⬇ Inventory JSON** / **⬇ Risk register CSV** — exports for CMDB/GRC ingestion.
- Manual add/edit of individual assets also supported.
- **Reset to demo data** restores the 12-asset sample.

### 4. Gap Analysis (current vs. NIST target state)
- **Gauge:** % of target met across **22 NIST-aligned requirements** in **5 domains** (Governance & Policy · Inventory & CBOM · Cryptography & Algorithms · Architecture & Rollout · Operations & Assurance).
- **Gap Prioritization (P1–P5):** open gaps ranked by risk impact — each with the finding and remediation action.
- **Domain Gap Matrix:** current 0–100 vs. target 100 per domain, with evidence basis and HIGH/MEDIUM/LOW GAP rating.
- **Requirement-Level Gap Register:** each control shows status (MET / PARTIAL / GAP), finding, remediation action, and owner. Framework refs: NIST IR 8547, FIPS 203/204/205, CNSA 2.0, ISO 27001, CSF 2.0.
- **Per-Asset Algorithm Gaps:** vulnerable primitive → required FIPS target → hybrid path (e.g. `X25519MLKEM768 (TLS 1.3)`), with migration wave.
- **Exports:** `pqc-gap-register.csv` (trackable remediation register) and `pqc-gap-summary.json` (overall + domains + requirements).
- The analysis is **reactive**: tick checklist items in Migration Plan or import new data and gaps flip live.

### 5. Knowledge Graph (interactive estate map)
An interactive force-directed graph of your crypto estate :
- **Nodes:** assets (colored by QRS risk band), algorithms (red = quantum-vulnerable, green = PQC/safe, blue = symmetric/hash), gap requirements (GAP/PARTIAL/MET), NIST domains.
- **Edges:** `uses` asset→algorithm · `gap` asset→open requirement · `domain` requirement→domain.
- **Layouts:** Force / Radial / Clusters. Color by Risk or Type. Search (`/`), legend type filters, zoom/fit, edge labels.
- **Click any node** → provenance drawer with details and clickable relations (walk the graph: asset → its algorithms → its gaps).
- Rebuilds live from your inventory and gap analysis.
- *License note: the graph engine is adapted from KumoKG (PolyForm Noncommercial 1.0.0) — see attribution in the file. Commercial use of that engine may require their commercial license.*

### 6. Migration Plan (5-phase, zero-downtime)
The canonical PQC migration checklist, mapped from your inventory:
1. **Discover** — CBOM baseline, tag data lifetime, inventory HSM/PKI/code-signing keys, scan vendor crypto
2. **Assess** — QRS prioritization, rank by HNDL $ exposure, set CRQC assumption (Q) & budget
3. **Pilot** — hybrid TLS 1.3 (`X25519MLKEM768`) in staging, capture handshake evidence, test rollback
4. **Roll out** — canary → rings → fleet, dual-algorithm certificate chains, re-encrypt archives
5. **Govern** — continuous CBOM in CI/CD, crypto-agility runbook, quarterly re-scoring, third-party attestation, PQC gates in SAST/architecture review

Checklist progress persists per phase (stored locally). The **Migration Roadmap** shows each asset entering at the phase you set in Inventory.

### 7. CBOM (Cryptography Bill of Materials)
- CycloneDX 1.6 JSON generated live from your inventory — components typed `cryptographic-asset`, with props like `grc:readiness-score`, `grc:hndl-exposure-usd-millions`, and per-algo `pqc:qrs` / `pqc:quantum-safe` / `pqc:target`.
- Ingest into your CMDB / GRC platform or attach to audit evidence packages.

---

##  Glossary (plain English)

| Term | Meaning |
|---|---|
| **PQC / Post-Quantum Cryptography** | Encryption designed to resist quantum computers |
| **CRQC** | Cryptographically Relevant Quantum Computer — the machine that actually breaks RSA/ECC |
| **QRS** | Quantum Risk Score (1–100) for one asset. ≥75 CRITICAL · ≥50 HIGH · ≥25 MODERATE · else LOW |
| **HNDL** | "Harvest Now, Decrypt Later" — adversaries record encrypted traffic today to decrypt it post-CRQC |
| **Mosca's rule** | Migration must finish before: (time until CRQC) − (data lifetime) < (migration time). The tool computes your slack in years |
| **FIPS 203 / 204 / 205** | NIST standards: ML-KEM (key exchange), ML-DSA (signatures), SLH-DSA (signatures) |
| **IR 8547** | NIST guidance: deprecate classical public-key crypto by 2030, disallow by 2035 |
| **CNSA 2.0** | US national-security algorithm suite timelines (mandates PQC migration) |
| **Hybrid TLS** | Running classical + PQC key exchange together (e.g. `X25519MLKEM768`) so nothing breaks during cutover |
| **CBOM** | Cryptography Bill of Materials — inventory of all cryptographic assets (like an SBOM, for crypto) |
| **Quantum-safe coverage** | % of asymmetric crypto instances already using PQC (AES/SHA excluded — they're already safe) |
| **Crypto-agility** | Ability to swap algorithms quickly without redesigning systems |
| **QRS-descending order** | Fix the highest-risk assets first — the tool's default prioritization |

---

##  Scoring Methodology (transparent, auditable)

**Per-asset QRS:**
```
QRS = clamp(round((V·40 + clamp(S/15,0,1.5)·22 + clamp(E/12,0,1.5)·10 + 5) × (1 + 0.5·H) × (clamp(W,1,2)/2)), 1, 100)
  V = fraction of the asset's algorithms that are quantum-vulnerable (V = 0 → base score 15)
  S = data lifetime (years) · E = migration effort (months) · H = HNDL flag (0/0.5/1) · W = compliance weight (1–2)
Bands: ≥75 CRITICAL · ≥50 HIGH · ≥25 MODERATE · else LOW
```

**HNDL exposure per asset:**
```
hndl = C × 0.5 × H × min(1.5, 1 + 0.03·S) × V      ($M annualized; C = annual exposure in $M)
```

**Mosca slack:** `(Q − 2026) − E/12` years, where Q = CRQC arrival assumption (default 2030, adjustable in Calculator).

**Readiness score (0–100):**
```
30% inventory + 25% PQC coverage + 20% crypto-agility (phases ≥2 share)
+ 15% governance (phases 1–2 checklist) + 10% max(rollout, pilot×0.3)
− risk drag: min(1, (critical + 0.6·high)/n) × 0.55
Bands: 80+ Exceptional · 65+ Strong · 45+ Moderate · 25+ High Risk · <25 Critical
```

**Gap score:** each of the 22 requirements is MET (100) / PARTIAL (50) / GAP (0); domain score = average of its requirements; overall % = average across all 22.

---

## Data & Privacy

- **100% local.** No servers, no APIs, no telemetry. Data lives in your browser's `localStorage` under key `pqc-grc-v1`.
- **Single file.** Copy `pqc-calculator.html` to a USB stick or internal share and it works offline.
- **Exports are explicit.** CSV/JSON files are only written when you click a download button.
- To wipe everything: clear site data for `file://` in your browser, or use **Reset to demo data** (inventory) — the register and checklist reset.

---

##  FAQ

**Q: Do I need to install anything?**
No. Double-click the HTML file. Works on Windows/macOS/Linux, any modern browser.

**Q: Where does my data go?**
Nowhere — it stays in your browser on your machine. Nothing is transmitted.

**Q: I imported my CSV but the numbers look wrong.**
Check the import preview: it shows parsed rows and QRS before you commit. Common fixes: use the downloaded template headers, separate multiple algorithms with `|`, and set HNDL to Yes/No/Partial. Defaults (if blank): S=10, E=6, H=Yes, W=1.3, C=$5M, Phase=1.

**Q: How do I get this in front of leadership?**
Dashboard (readiness + HNDL + band) → Gap Analysis (P1–P5 priorities + exports) → Migration Plan (roadmap). Export `pqc-gap-register.csv` for the remediation tracker and `pqc-gap-summary.json` for the risk register.

**Q: What's the difference between QRS and the Gap score?**
QRS scores **one asset's** technical risk. The Gap score measures **program maturity** against NIST's target state (policies, evidence, controls). You can have low per-asset risk but high program gaps (or vice versa) — you need both.

**Q: Can two analysts work on it?**
It's single-user by design (browser local storage). For team use, each analyst keeps their own file, or ingest the CSV/JSON exports into your shared GRC platform.

**Q: Is the Knowledge Graph required?**
No — it's a visual aid. Every graph fact is also in the Inventory and Gap Analysis tables.

---

## Files

| File | Purpose |
|---|---|
| `pqc-calculator.html` | The tool — everything is in this one file |
| `docs/index.html` | GitHub Pages copy of the tool |
| `README.md` | This document |

GitHub Pages builds from `/docs`. After editing the standalone tool, update the
published copy with `cp pqc-calculator.html docs/index.html` and commit both files.

*Aligned to NIST FIPS 203/204/205, NIST IR 8547, CNSA 2.0, and NIST CSF 2.0. .*
