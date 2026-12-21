# Open 4D Dynamic PPI & Allosteric Pocket Atlas (`ppi-4d-atlas`)

> [!NOTE]
> **Work in Progress (`v2.2` Audited Reproducibility Release — Full Atlas `v3.0` Scheduled for `2026-12-22`):** This repository is actively being expanded. All `v2.2` peer-review fixes, cleaned seam tables, prepared receptor `.pdbqt` structures, exact Vina boxes, and finalist `.pdbqt` poses are live below. The full expanded **`v3.0` atlas update** — covering the complete cleaned seam catalog (`140` native human disease cavities from the `167` raw pockets) plus our ongoing ultra-large multi-million compound screen across the unsolved wishlist targets — is completing final verification and scheduled for **`2026-12-22`**.

> [!TIP]
> ### 🌐 [▶ LAUNCH LIVE INTERACTIVE 3D+4D BREATHING VIEWER → `void0labs.github.io/ppi-4d-atlas`](https://void0labs.github.io/ppi-4d-atlas/)
> **Spin 11 real `A+B` disease complexes in 3D (`SOD1 G85R`, `TYK2–IFNAR1`, `NEK7–NLRP3`, `14-3-3σ`, `DJ-1` + Stage-0 controls), toggle `Breathe 4D` motion vectors, inspect exact docked poses, and search all `140` cleaned native human apo cavities directly in your browser (self-contained single-file HTML viewer; zero external UI frameworks; cookieless Cloudflare Web Analytics).**

[![Click to open Live Interactive 3D+4D Breathing Viewer](assets/ppi_4d_hero.png)](https://void0labs.github.io/ppi-4d-atlas/)

> **⚠️ Strictly In-Silico Exploratory Open Science (Non-Clinical):** Every candidate below is an early computational hypothesis released free for academic wet labs to test experimentally (`DSF`, `SPR`, `TR-FRET`, `co-IP`, cryo-EM). **Nothing here is medical advice, a proven treatment, or a clinical claim.**

---

## Executive Summary

Static 3D crystal structures capture frozen snapshots of protein–protein interfaces, whereas living complexes fluctuate thermally. Across **`149` human disease `A+B` protein–protein complexes** (`145` passing native inter-chain contact verification), we performed a **deduplicated full-atlas sweep across `73` unique native human disease `(Protein A, Protein B)` pairs** on a single desktop CPU (`0` GPU):

1. **Static 3D vs. 4D Apo Cavity Denominator (Deposited Verbatim):** After excluding **`19` non-native / engineered / chimera / duplicate-WDR5 PDBs** (listed in [`AUDIT_KILL_LOG.md`](AUDIT_KILL_LOG.md)) and rejecting **`445+` sealed internal core voids** via exterior solvent flood-fill (`r_mouth >= 2.50 Å`), **`88` strictly drug-free native human apo complexes yielded `343` cavities** ([`data/stage1_apo_3d_vs_4d_all_native.csv.gz`](data/stage1_apo_3d_vs_4d_all_native.csv.gz); `416` across `107` PDBs prior to the 19-PDB exclusion). Of those `343` clean native cavities, **`176 / 343` (`51.3%`)** measured `< 220 Å³` in static 3D solvent flood-fill — including **`75` measuring `0 Å³`** — before `< 1 Å` clash-free 4D breathing.
2. **The "Pancake-Slit" Thickness Gate (`140` Clean Native Cavities):** Raw cavity volume (`>= 220 Å³`) still admits thin `~2.5 Å` planar cracks. Enforcing a 3D inscribed-sphere thickness filter (`r_inscribed >= 3.3 Å`, `core30 >= 25 Å³`) removed `203 / 343` flat slits and isolated **`140` roomy cavities across `80` clean native human disease apo complexes** ([`data/stage1_spacious_apo_seams.csv.gz`](data/stage1_spacious_apo_seams.csv.gz)): **`132` dual-chain composite seams** (`frac_A > 0` and `frac_B > 0`) plus **`8` single-chain interface-adjacent allosteric pockets** (`frac_A = 100%, frac_B = 0%`, explicitly tagged `SINGLE_CHAIN_ALLOSTERIC` in `pocket_topology`, including `4PO6`).
3. **Hostile Self-Audit (`140 / 146` Finalists Disqualified):** All **`73` unique native human disease pairs** (`10` Pass-2 flagships + `63` Stage-2 pairs) were screened via `20`-conformer rigid Stage-1 pre-screening → `25`-conformer `MMFF94` lowest-energy seed preparation for Stage-2 flexible `AutoDock Vina` (`exh=16`, `3` seeds: `42, 137, 2026`, `16×16×16 Å` box) → thermodynamic bridge (`ΔΔG_bridge`) → `3` non-CYP off-target decoys (`HIVPR 1HSG`, `COX2 3LN1`, `EGFR 6LUD`) + hepatic `CYP3A4 (3NXU + heme)` → cross-PPI selectivity → `4D` thermal jitter → PAINS/Brenk/PAH → PK/`Cmax`/toxicity → `EuropePMC` title checks. **`6` Tier-1 exploratory leads + `2` validated structural-only wishlist targets** survived; all **`140` kills/downgrades** are documented in [`AUDIT_KILL_LOG.md`](AUDIT_KILL_LOG.md).

> **Decoy Reporting Convention:** Every lead below is evaluated against `3` non-CYP off-target decoys (`HIVPR`, `COX2`, `EGFR`) plus hepatic `CYP3A4` (`3NXU`). We report `CYP3A4` explicitly for every molecule and state *"beats all 4 decoys (including CYP3A4)"* **only** where the target score strictly outperforms `CYP3A4` as well (`Levorphanol`, `Levomethorphan`, `Vindolinine`).

---

## Tier-1 Audited Exploratory Leads (`AutoDock Vina exh=16`, 3 Seeds)

> **Real-World Availability Buckets:**
> - **💊 Bucket 1 — Off-Patent Generic Drugs:** `Naltrexone` (`SOD1 G85R` dimer) & non-opioid `Dextrorphan` / OTC `Dextromethorphan` (`TYK2` allosteric pocket) — expired patents, established human pharmacology, readily purchasable for academic wet-lab assays (`DSF`, `SPR`, `TR-FRET`).
> - **🔒 Bucket 2 — On-Patent / Controlled FDA Drugs:** `Samidorphan` (approved 2021 in fixed-combination `Lybalvi`, `SOD1 G85R`) & `Levorphanol` (Schedule II μ-opioid blueprint, `TYK2`) — positive chemical series benchmarks to pair alongside their off-patent Bucket-1 analogs.
> - **🌿 Bucket 3 — Exploratory Natural-Product Scaffolds (Pre-Clinical Only):** `7-Oxokaurenolide` (`SOD1 G85R`), `Vindolinine` (`TYK2`), `guidongnin A` (`14-3-3σ–ARHGEF2`), *Lendenfeldia* `Scalarane` (`14-3-3σ–p65`) — unpatented starting scaffolds never tested in humans; require cytotoxicity counter-screening and biophysical validation.

### 1. 💎 ALS / Motor Neurone Disease — `Samidorphan` *(On-Patent 2021)* + `Naltrexone` *(Off-Patent Generic)* → `SOD1` (`G85R` ALS-Mutant Homodimer, `2VR8`)
- **Structure & Topology:** `RCSB 2VR8` (`1.36 Å` drug-free **`G85R` ALS-mutant** human Cu,Zn SOD1 homodimer, chains A+F, `MUTATION: YES`; `DUAL_CHAIN_SEAM`, `399 Å³`, `r_inscribed = 4.86 Å`, `46/54% A/B`, `5D_z = +6.42`).
- **Docking & Bridge Evidence:** **`Samidorphan`** wedges symmetrically across the dimer interface (`-9.20 ± 0.00 kcal/mol` on the dimer vs. `-5.72 / -5.74` on isolated monomers → **`ΔΔG_bridge = -3.46 kcal/mol`**, `LE = 0.346`, `100%` 4D jitter pass, `PAINS = 0`, `Brenk = 0`). It contacts **5/5 canonical ALS cavity residues on BOTH chains** (`Val7, Lys9, Asn53, Gly147, Val148`) with bilateral `Asn53` H-bonds, beating all `3` non-CYP decoys (`COX2 -4.26`, `EGFR -7.59`, `HIVPR -7.88`) while scoring `-9.68` on `CYP3A4` (consistent with its known clinical CYP3A4 metabolism).
- **Off-Patent Morphinan SAR vs. Published Benchmarks (`2VR8`, `exh=16`, 3 seeds):**
  - **`Samidorphan`** *(On-patent in `Lybalvi`, BBB+, `3-CONH2`)*: **`-9.20`** (`ΔΔG_bridge -3.46`; beats `3` non-CYP decoys; `CYP3A4 -9.68`) · [`poses/2VR8_Samidorphan.pdbqt`](poses/2VR8_Samidorphan.pdbqt)
  - **`Naltrexone`** *(Standalone off-patent oral generic, BBB+, `3-OH`)*: **`-8.95`** (`ΔΔG_bridge -3.04`; beats `HIVPR -7.76`, `EGFR -7.63`, `COX2 -7.21`; `CYP3A4 -9.42`) · [`poses/2VR8_Naltrexone.pdbqt`](poses/2VR8_Naltrexone.pdbqt)
  - **`Naloxone`** *(FDA generic SAR control, low oral bioavailability)*: **`-8.68`** (`ΔΔG_bridge -3.02`; beats `HIVPR -7.77`, `EGFR -7.16`, `COX2 -7.09`; `CYP3A4 -9.20`) · [`poses/2VR8_Naloxone.pdbqt`](poses/2VR8_Naloxone.pdbqt)
  - *Published SOD1/TTR stabilizer references (same box):* `Tafamidis` (`-8.09 / -1.94`), `Hesperetin` (`-7.79 / -1.84`), `Diflunisal` (`-7.69 / -2.02`), `Isoproterenol` (`-6.34 / -1.50`), `5-FU` (`-4.81 / -1.09`).
- **Honest Caveats & Wet-Lab Next Step:** `2VR8` is the **`G85R` familial ALS mutant** (not WT apo SOD1), and `Samidorphan` is clinically approved only in fixed-combination `Lybalvi` (`olanzapine + samidorphan`, unbound steady-state `Cmax ≈ 82–94 nM`). **Immediate bench test:** evaluate `Samidorphan` + standalone off-patent `Naltrexone` side-by-side against `Tafamidis` on recombinant **WT, `G85R`, and `A4V`** human `SOD1` via `DSF ΔTm` and `SPR`.

### 2. 💎 Autoimmune (`TYK2` FERM-F1/SH2 Allosteric Site, `4PO6`) — `Levorphanol` (+ Non-Opioid `Dextrorphan` Chiral SAR)
- **Structure & Topology (Single-Chain Allosteric Pocket, NOT a Dual-Chain PPI Glue):** `RCSB 4PO6` (`1.99 Å` human `TYK2 FERM–SH2` bound to an `IFNAR1` peptide, `res 475–507`). This site (`SINGLE_CHAIN_ALLOSTERIC`, `frac_A/B = 100/0%`, `pose_ctB = 0`, `ΔΔG_bridge = -0.01 to -0.02 kcal/mol`) sits exclusively inside **`TYK2`** (`9.6 Å` behind **`Trp475`** in the `His474–Trp475–Ser476–Thr477` wall anchoring `IFNAR1 Glu497`). These leads are therefore **single-chain TYK2 allosteric binder candidates**, not interfacial PPI glues.
- **Transparent Static-3D vs. 4D Ablation:** Although our exterior solvent flood-fill grid measured `0.0 Å³` in static `4PO6` vs. `401.0 Å³` in `4D_ANM_M6-` (`r_inscribed = 4.86 Å`, `5D_z = +5.47`), flexible `AutoDock Vina` (`16×16×16 Å` box) **already fits every tested analog into static 3D `4PO6` with slightly stronger scores than the 4D frame** (`Δ4D−3D = +0.03 to +0.17 kcal/mol`):
  - `Levorphanol`: **`-9.18`** (Static 3D) vs. **`-9.11 ± 0.01`** (4D)
  - `Levomethorphan`: **`-9.18`** (Static 3D) vs. **`-9.15 ± 0.01`** (4D)
  - `Dextrorphan`: **`-8.67`** (Static 3D) vs. **`-8.64 ± 0.01`** (4D)
  - `Dextromethorphan`: **`-8.67`** (Static 3D) vs. **`-8.58 ± 0.01`** (4D)
  - `Vindolinine`: **`-10.52`** (Static 3D) vs. **`-10.45 ± 0.00`** (4D)
  - `Samidorphan` *(cross-target control)*: **`-8.82`** (Static 3D) vs. **`-8.65`** (4D)
  - Both [`receptors/4PO6_TYK2_STATIC3D.pdbqt`](receptors/4PO6_TYK2_STATIC3D.pdbqt) and [`receptors/4PO6_TYK2_4D_ANM_M6m.pdbqt`](receptors/4PO6_TYK2_4D_ANM_M6m.pdbqt) are deposited so the static-accessible binding mode can be inspected directly.
- **2×2 Chiral Morphinan SAR (`4PO6`, `exh=16`, 3 seeds):**
  - **`Levorphanol`** *(L-isomer, `3-OH`, Schedule II μ-opioid)*: **`-9.11`** (4D) / **`-9.18`** (3D), `LE 0.479`, **beats all 4 decoys including `CYP3A4`** (`COX2 -6.00`, `EGFR -7.18`, `HIVPR -7.49`, `CYP3A4 -8.65`; `dPPI = -2.29`), H-bonding `Arg442.NH1` while packing against `Trp475` · [`poses/4PO6_4D_Levorphanol.pdbqt`](poses/4PO6_4D_Levorphanol.pdbqt) · [`poses/4PO6_3D_Levorphanol.pdbqt`](poses/4PO6_3D_Levorphanol.pdbqt)
  - **`Levomethorphan`** *(L-isomer, `3-OMe`)*: **`-9.15`** (4D) / **`-9.18`** (3D), `LE 0.458`, **beats all 4 decoys including `CYP3A4`** (`CYP3A4 -8.96`) · [`poses/4PO6_4D_Levomethorphan.pdbqt`](poses/4PO6_4D_Levomethorphan.pdbqt)
  - **`Dextrorphan`** *(Exact D-enantiomer, `3-OH` — **non-opioid** active metabolite of OTC cough medicine, `0` TYK2 papers)*: **`-8.64`** (4D) / **`-8.67`** (3D), `LE 0.455`, beats all `3` non-CYP decoys (`HIVPR -7.54`, `EGFR -7.12`, `COX2 -7.02`; `CYP3A4 -9.03`; `+0.47 kcal/mol` L-over-D shift) · [`poses/4PO6_4D_Dextrorphan.pdbqt`](poses/4PO6_4D_Dextrorphan.pdbqt) · [`poses/4PO6_3D_Dextrorphan.pdbqt`](poses/4PO6_3D_Dextrorphan.pdbqt)
  - **`Dextromethorphan`** *(D-isomer, `3-OMe`, OTC parent)*: **`-8.58`** (4D) / **`-8.67`** (3D), `LE 0.429`, beats all `3` non-CYP decoys (`HIVPR -7.78`, `EGFR -7.05`, `COX2 -6.78`; `CYP3A4 -8.84`) · [`poses/4PO6_4D_Dextromethorphan.pdbqt`](poses/4PO6_4D_Dextromethorphan.pdbqt)
- **Honest Clinical/PK Caveat:** `Levorphanol` is a Schedule II opioid (`Cmax ≈ 20–40 nM`) and is not a repurposing candidate; the immediate bench experiment is testing non-opioid **`Dextrorphan`** alongside `Levorphanol` in recombinant human `TYK2 FERM–SH2` + `IFNAR1` `DSF` / `TR-FRET` to test allosteric modulation near `Trp475`.

### 3. 💎 Autoimmune (`TYK2` FERM-F1/SH2 Allosteric Site, `4PO6`) — `Vindolinine` (Natural Product, `5.64 kcal/mol` Cliff)
- Monomeric *Catharanthus roseus* indole alkaloid (`MW 336.4`, `rot = 1`, `PAINS = 0` — distinct from dimeric cytotoxic vincristine/vinblastine): **`-10.45 ± 0.00 kcal/mol`** (4D) / **`-10.52`** (Static 3D), `LE = 0.418`, **beats all 4 decoys including `CYP3A4`** (`COX2 -2.87`, `HIVPR -4.77`, `EGFR -7.68`, `CYP3A4 -9.50`; `dPPI = -3.49`, `jit = 100%`), forms `4` direct H-bonds (`Trp475.NE1`, `Arg442.O`, `Ser430.O`, `Ser446.OG`), and exhibits a sharp **`5.64 kcal/mol` steric cliff** vs. bulky analog `Vindoline (-4.81, LE 0.137)`. Single-chain TYK2 allosteric binder (`pose_ctB = 0`, `ΔΔG_bridge = -0.01`); requires empirical cytotoxicity & `TYK2–IFNAR1` TR-FRET testing · [`poses/4PO6_4D_Vindolinine.pdbqt`](poses/4PO6_4D_Vindolinine.pdbqt) · [`poses/4PO6_3D_Vindolinine.pdbqt`](poses/4PO6_3D_Vindolinine.pdbqt).

### 4. 💎 ALS `SOD1 G85R` Dimer (`2VR8`) — `7-Oxokaurenolide` (Natural Product, `0 / 0` Prior Papers)
- Rigid plant-derived *ent*-kaurene lactone (`CAS 19794-40-2`, `MW 314.4`, `rot = 0`, predicted `BBB+`): **`-10.12 ± 0.02 kcal/mol`**, **`ΔΔG_bridge = -4.10 kcal/mol`**, `LE = 0.439`, beats all `3` non-CYP decoys (`HIVPR -8.44`, `EGFR -8.13`, `COX2 -8.12`) and ties `CYP3A4 (-10.14)`. Requires mammalian cytotoxicity counter-screening · [`poses/2VR8_7Oxokaurenolide.pdbqt`](poses/2VR8_7Oxokaurenolide.pdbqt).

### 5. 💎 Oncology / RAS–RhoA Signaling (`14-3-3σ + ARHGEF2 pS887`, `31UY`) — `guidongnin A` (Phospho-Seam Glue, `0 / 0` Papers)
- High-resolution (`1.20 Å` apo) `14-3-3σ + ARHGEF2/GEF-H1 pS887` composite seam (`DUAL_CHAIN_SEAM`, `374 Å³`, `60/40% A/B`, `5D_z = +4.64`). Rigid *Isodon rubescens* 6,7-seco-*ent*-kaurane spirolactone (`MW 362.4`, `rot = 0`, `PAINS = 0`, unconjugated allylic alcohol with no α,β-unsaturated Michael acceptor): **`-8.64 ± 0.00 kcal/mol`**, **`ΔΔG_bridge = -1.78 kcal/mol`** (`LE = 0.332`, `jit = 100%`), beats all `3` non-CYP decoys (`COX2 -2.09`, `HIVPR -6.79`, `EGFR -7.73`) while scoring `-9.81` on `CYP3A4`, and **directly H-bonds BOTH `14-3-3σ Arg56.NH1` AND client `pSer887` phosphate (`SEP887.O3P`) + `Arg884/Arg885`**. *Honest caveat:* *Isodon* diterpenoids carry literature cancer-cell cytotoxicity — exploratory tool scaffold only · [`poses/31UY_guidongninA.pdbqt`](poses/31UY_guidongninA.pdbqt).

### 6. 💎 Autoimmune / Inflammation (`14-3-3σ + NF-κB p65`, `6QHL`, 4D `242 → 316 Å³`) — *Lendenfeldia* Scalarane Tool Scaffold (`0 / 0` Papers)
- Clash-free 4D breathing expanded the `14-3-3σ` molecular-glue groove opposite `RELA Ile128–Arg132` (`242 → 316 Å³`, `DUAL_CHAIN_SEAM`, `61/39% A/B`, `5D_z = +4.22`). Rigid marine scalarane lactone (`MW 418.6`, `rot = 0`, `PAINS = 0`, `Brenk = 0`; `1/11` stereocentres unassigned in deposited SMILES): **`-9.71 ± 0.00 kcal/mol`** (`ΔΔG_bridge = -2.30`), beats all `3` non-CYP decoys (`COX2 -3.16`, `HIVPR -8.50`, `EGFR -8.91`) while scoring tighter on `CYP3A4 (-11.52)`. *Honest caveat:* marine scalaranes carry general cytotoxicity liability and no direct H-bond to `RELA` — strictly an exploratory tool scaffold · [`poses/6QHL_Scalarane.pdbqt`](poses/6QHL_Scalarane.pdbqt).

---

## High-Value Unsolved Seams (Open Wet-Lab / Ultra-Large Screen Wishlist — `v3.0` Target List)

Across the `73` swept native human disease pairs, these verified roomy seams (`r_inscribed ≥ 3.3 Å`, high `5D_z`) had **`0` off-the-shelf FDA survivors** and are our primary targets for the upcoming `v3.0` multi-million compound drop (and external Enamine REAL / DEL / covalent fragment screens):

| Disease Area | Complex (`PDB`) | State & 3D→4D Volume | `r_ins` · `A/B` · `5D z` | Why Unsolved by Off-Patent Pills · Best Next Screen |
| :--- | :--- | :---: | :---: | :--- |
| **Gout / Heart / Neuro-Inflammation** | **`NLRP3 + NEK7`** ([`6NPY`](https://www.rcsb.org/structure/6NPY)) | `4D_ANM_M3-` · `591 → 799 Å³` | `4.64 Å` · `70/30%` · `+9.24σ` | `0` FDA pills survived decoys; exposes rare **`NEK7 Cys298`** (`~0.5%` kinome; `Trp309` in `NEK6`) → **Covalent `Cys298` fragment library** |
| **Parkinson's Disease** | **`PARK7 / DJ-1` Dimer** ([`2OR3`](https://www.rcsb.org/structure/2OR3)) | `STATIC` `508 Å³` (+4D `0 → 388`) | `4.73 Å` · `63/37%` · `+7.04σ` | Lines familial **`Leu166` (`L166P`)**; `0/7` FDA/NP hits cleared decoys+BBB → **`1M+` BBB+ Enamine REAL screen** |
| **Parkinson's Mitophagy** | **`Parkin + Ub / NEDD8`** ([`6GLC`](https://www.rcsb.org/structure/6GLC) / [`8WZN`](https://www.rcsb.org/structure/8WZN)) | `STATIC` · `411` / `357 Å³` | `5.77 Å` · `46/54%` · `+7.70σ` | `Efavirenz` killed on decoy margin (`+0.24`) → **`BBB+` Enamine dimer glue** |
| **Cystic Fibrosis** | **`14-3-3ζ + CFTR`** ([`5D2D`](https://www.rcsb.org/structure/5D2D)) | `STATIC` `340 Å³` (+4D `174→222`) | `5.52 Å` · `67/33%` · `+3.80σ` | Phospho-groove; `Tamibarotene` killed on bridge/decoys → **Phospho-seam glue library** |
| **Parkinson's / Cancer / Alzheimer's** | **`14-3-3σ` + `LRRK2`** ([`5MYC`](https://www.rcsb.org/structure/5MYC)), **`Myc`** ([`9QNH`](https://www.rcsb.org/structure/9QNH)), **`Tau`** ([`4FL5`](https://www.rcsb.org/structure/4FL5)) | `299` / `231→323` / `423 Å³` | `5.45–5.84 Å` · `+4.55–8.07σ` | Canonical phospho-glue seams untouched by FDA pills → **Phospho-seam glue library** |
| **Oxidative / Cancer Stress** | **`KEAP1 + Nrf2`** ([`2FLU`](https://www.rcsb.org/structure/2FLU)) | `4D_CHI1` · `159 → 582 Å³` | `5.97 Å` · `69/31%` · `+5.55σ` | Roomy 4D seam (`+12.83σ` breaker site also verified) → **Bespoke macrocycle / DEL screen** |
| **Immuno-Oncology** | **`CD47 + SIRPα`** ([`4CMM`](https://www.rcsb.org/structure/4CMM)) · **`PD-1 + PD-L1`** ([`4ZQK`](https://www.rcsb.org/structure/4ZQK)) | `STATIC` · `293` / `252 Å³` | `5.93` / `5.49 Å` · `+4.89σ` | Flat checkpoint seams beat off-the-shelf pills → **Bespoke macrocycle / DEL screen** |
| **Hypoxia / E3 Ligase** | **`VHL + HIF-1α`** ([`4AJY`](https://www.rcsb.org/structure/4AJY)) | `4D_CHI1` · `161 → 327 Å³` | `5.68 Å` · `59/41%` · `+2.92σ` | `0` clean FDA survivors → **Bespoke macrocycle / DEL / glue screen** |
| **RAS Oncology** | **`KRAS + RAF1`** ([`6XI7`](https://www.rcsb.org/structure/6XI7) / [`9YGS`](https://www.rcsb.org/structure/9YGS)) | `STATIC` `299` (`9YGS`: `0→254`) | `5.62–5.75 Å` · `+5.45–5.99σ` | `9YGS` invisible in static 3D; `0` clean FDA pills → **Bespoke macrocycle / DEL screen** |

> **⚠️ Downgraded Shape-Only Near-Misses (Audited in [`AUDIT_KILL_LOG.md`](AUDIT_KILL_LOG.md)):** Four high-scoring docking shapes were excluded from Tier-1 due to severe PK, toxicity, or decoy liabilities: **`Etonogestrel`** (`-9.82`, beats all `4` decoys on `TYK2 4PO6` — sub-nM contraceptive hormone), **`Finetianine`** (`-9.60`, beats all `4` decoys on `SOD1 G85R 2VR8` — *Aconitum* cardiotoxin), **`Tibolone` metabolites** (`-8.57` to `-8.70` on `2VR8` — parent lost to `EGFR`/`CYP3A4` + systemic steroid risk), and **`stemphyperylenol`** (`-9.18` on `DJ-1 2OR3` — tied `HIVPR -9.16`, `CYP3A4 -9.57`, `TPSA 115` poor BBB).

---

## Stage 0 — Complete Blind Controls (Including Failures)

### Track 0-A: True Drug-Free APO Breathing Discovery (`8/8` Positive Controls + `1/1` True Negative)
| Drug-Free Apo Target (`Apo → Holo GT`) | Static 3D | 4D Clash-Free (+χ1, ≤1 Å) | 5D Leverage (`z`) | Verdict |
| :--- | :---: | :---: | :---: | :---: |
| **`NEK7` (`2WQN → 6NPY` NLRP3 iface)** | `0 Å³` *(closed)* | **`286 → 334 Å³`** | `+6.08` | **PASS** |
| **`MDM2` (`1Z1M m1 → 4HG7` Nutlin)** | `168 Å³` *(< 220)* | **`233 → 283 Å³`** | `+0.93` | **PASS** |
| **`IL-2` (`1M47 → 1M48` cryptic groove)** | `119 Å³` *(< 220)* | **`199 → 230 Å³`** *(flipped `Met39/Lys35/Phe42`)* | `+6.17` | **PASS** |
| **`TTR` Native Dimer (`1F41 → 3TCT`)** | `379 Å³` *(monomer `0`)* | **`468 → 512 Å³`** (`A/B = 43/57%`) | `+9.04` | **PASS** |
| **`14-3-3 + PMA2` (`1O9D → 2O98`)** | `474 Å³` | **`474 → 516 Å³`** | `+3.09` | **PASS** |
| **`KRAS` SwII (`4OBE → 6OIM`)** | `293 Å³` | **`366 → 384 Å³`** | `+8.32` | **PASS** |
| **`KRAS–RAF` (`6XI7 → 6GJ5`)** | `377 Å³` | **`422 → 430 Å³`** | `+4.03` | **PASS** |
| **`PD-1–PD-L1` (`4ZQK → 5J89` site)** | `242 Å³` | **`382 → 401 Å³`** | `+3.06` | **PASS** |
| *Boundary Negative:* **`PD-L1` Monomer (`5C3T`)** | `105 Å³` | `164 Å³` *(stays `< 220 Å³`)* | `+5.21` | **TRUE NEGATIVE** |

### Track 0-B: Complete Blind Pre-Screen & Flexible Vina Controls (All 6 Pockets Reported Verbatim from [`data/stage0_blind_controls.json`](data/stage0_blind_controls.json))

| Control Pocket (`PDB`) | Pass-1 `18k` Drug-Like (`AUROC_z` / `EF1%`) | Pass-1 `1,162` `FDA_CLEAN` (`AUROC_z` / `dZ` / `EF1%`) | Pass-2 `2,630` 20-Conf (`AUROC_z` / `dZ` / `s1` / `EF1%`) | Stage-2 Flexible Vina Outcome (`Top-200`) |
| :--- | :---: | :---: | :---: | :--- |
| **`CRBN–CK1α` (`5FQD`)** | `0.9705` / `0.0×` | `0.9203` / **`0.9882`** / **`32.3×`** | `0.8845` / **`0.9636`** / `0.9338` / `0.0×` | **PASS:** Pass-1 `Thalidomide #9 (-9.58, 0.48 Å)`, `Lenalidomide #11 (-9.48, 0.69 Å)`, `Pomalidomide #17 (-9.19, 0.83 Å)`; Pass-2 `Thalidomide #22`, `Lenalidomide #30 (-9.44, 0.95 Å)` |
| **`TTR` Dimer (`3TCT`)** | **`0.9419`** / **`33.3×`** | `0.7903` / `0.8315` / `0.0×` | `0.7564` / `0.7044` / `0.7349` / `0.0×` | **PASS:** Pass-1 `Tafamidis #9 (-8.51, 1.03 Å)` & `2',4'-dichloro-Diflunisal` `#3`; Pass-2 `Tafamidis #6 / 2,630 (-8.51, 1.03 Å)` (`Acoramidis`/`Diflunisal` outside Top-200) |
| **`ARF1–Sec7` (`1R8Q`)** | *(not in Pass-1)* | *(not in Pass-1)* | `0.7368` / `0.7238` / `0.7372` / `0.0×` | **PARTIAL / STAGE-2 NOT RUN:** `Brefeldin A` ranked `#692 / 2,630` in Stage-1 (`null_wrong_cplx = 0.733`) |
| **`DCAF15–RBM39` (`6UD7`)** | `0.2845` / `0.0×` | *(not in FDA)* | `0.6815` / `0.2327` / `0.4053` / `0.0×` | **FAIL (Pre-screen):** `Indisulam` (`s1_rk 1,287`) and `Tasisulam` (`1,842`) missed Top-200 (`in_top200: false`); diagnostic Vina `-8.887` (hypothetical `#18/200`, `2.27 Å` symRMSD) & `-8.563` (`0.78 Å` symRMSD) |
| **`DCAF15–RBM39` (`6Q0R`)** | `0.3501` / `0.0×` | *(not in FDA)* | `0.4001` / `0.1225` / `0.2154` / `0.0×` | **FAIL (Pre-screen):** `Indisulam` (`s1_rk 1,767`, diag Vina `-8.230`, `2.03 Å`) and `Tasisulam` (`2,360`, diag Vina `-8.321`, `1.56 Å`) both missed Top-200 |
| **`Tubulin α/β` (`4O2B`)** | `0.4719` / `0.0×` | `0.2308` / `0.2705` / `0.0×` | `0.5190` / `0.5801` / `0.5514` / `0.0×` | **FAIL (Pre-screen):** `Colchicine` (`s1_rk 267`) & `Mebendazole` (`2,094`); Stage-2 not run |

> **Honest Control Takeaway:** Rigid-receptor pre-screening performed strongly on deep, well-defined pockets (`CRBN 5FQD`, `TTR 3TCT`), moderately on `ARF1 1R8Q` (`0.737`), and failed to enrich narrow or induced-fit sites (`DCAF15 6UD7/6Q0R`, `Tubulin 4O2B`). Note also that Pass-2 `EF1% = 0.0` across all pockets because `N = 2,630` contains only `1–3` actives per pocket and Stage-1 ranks fell outside the Top-26 (`1%`) window prior to flexible Vina re-scoring.

---

## Open Data & Reproducibility Bundle

- [`index.html`](index.html) — Self-contained interactive 3D+4D browser viewer (`11` disease/control complexes, exact docked poses for all featured leads, searchable `140`-cavity clean native table)
- [`receptors/`](receptors/) + [`receptors/box_coordinates.json`](receptors/box_coordinates.json) — All **`19` prepared receptor `.pdbqt` structures** (`2VR8` dimer + monomers, `4PO6` 4D + Static 3D + monomers, `31UY` + monomers, `6QHL` + monomers, `6NPY`, `2OR3`, and all `4` off-target decoys `1HSG`, `3LN1`, `6LUD`, `3NXU`) with exact `16×16×16 Å` Vina boxes, `exhaustiveness = 16`, and seeds `42, 137, 2026`
- [`poses/`](poses/) — **`14` exact `AutoDock Vina exh=16` docked `.pdbqt` poses** (with `REMARK VINA RESULT`) for all `6` Tier-1 leads, off-patent SAR analogs (`Naltrexone`, `Naloxone`, `Dextrorphan`, `Dextromethorphan`, `Levomethorphan`), and `4PO6` static-3D ablation checks
- [`AUDIT_KILL_LOG.md`](AUDIT_KILL_LOG.md) — Transparent ledger of all `140 / 146` disqualified/downgraded leads, `445+` rejected voids, and `19` excluded non-native/duplicate PDBs
- [`data/stage0_blind_controls.json`](data/stage0_blind_controls.json) — Complete Track 0-A (apo) & Track 0-B (holo, all `6` pockets) blind control receipts
- [`data/stage1_tier1_verified.json`](data/stage1_tier1_verified.json) — Complete Pass-2 + Stage-2 `exh=16` 3-seed Vina receipts (`28` entries), H-bonds, decoys, `2VR8` morphinan SAR, and `4PO6` chiral + static-3D vs. 4D ablation data
- [`data/stage1_apo_3d_vs_4d_all_native.csv.gz`](data/stage1_apo_3d_vs_4d_all_native.csv.gz) — Complete **`343`-row** clean native drug-free apo cavity denominator (`88` PDBs; backs `176 / 343 = 51.3%` static `< 220 Å³`, `75` at `0 Å³`, and `203` planar slits rejected)
- [`data/stage1_spacious_apo_seams.csv.gz`](data/stage1_spacious_apo_seams.csv.gz) — Cleaned **`140`-row** roomy native human apo cavity table (`80` PDBs; `132` `DUAL_CHAIN_SEAM` + `8` `SINGLE_CHAIN_ALLOSTERIC`, `19` excluded PDBs removed)

## Honest Limits & License

- **Reproducibility Scope:** All final `AutoDock Vina exh=16` target, monomer, static-3D ablation, and off-target decoy scores are directly reproducible from `receptors/`, `receptors/box_coordinates.json`, `poses/`, and the SMILES in `data/stage1_tier1_verified.json`. Upstream Stage-1 pre-screening code and binaries are not distributed in this repository.
- **Method Limits:** `AutoDock Vina` does not explicitly model structural water bridges, keeps receptor side-chains rigid during final scoring, and ligands were prepared in standard neutral RDKit/Meeko states. All candidates are strictly in-silico hypotheses requiring experimental confirmation (`DSF`, `SPR`, `TR-FRET`, `co-IP`, cryo-EM).
- **License:** **CC BY-NC 4.0** (free for academic, personal, and non-profit wet-lab research; commercial licensing via [github.com/void0labs](https://github.com/void0labs)). Upstream PDB, AlphaFold DB, ChEMBL (`CC BY-SA 3.0`), `e-Drug3D`, and `COCONUT` licenses remain unchanged (see [`LICENSE`](LICENSE)).
