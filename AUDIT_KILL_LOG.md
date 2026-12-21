# Transparent Hostile-Audit Kill & Downgrade Log (`140 / 146` Leads Disqualified Across `73` Unique Disease Pairs)

> **Why publish our kills?** In computational drug discovery, false positives are the norm. Any pipeline that only shows its winners is hiding its failure modes. Across **Pass 2 (`10` flagship pairs, `61` Vina finalists)** and **Stage 2 (`63` remaining unique human pairs, `85` Vina finalists)**, **`140 / 146` (`95.9%`)** audited finalists were openly killed or downgraded — leaving **`6` clean Tier-1 exploratory leads** + **`2` validated structural-only targets**.

---

## 1. Geometric & Biological Authenticity Filters (`Stage 1A` + `Stage 2 Deduplication`)
- **`445+` Sealed Internal Core Voids Killed:** Rejected automatically by bulk-water exterior solvent flood-fill (`r_mouth >= 2.50 Å`) across `149` human disease `A+B` complexes (plus `34` killed in Stage 0 controls).
- **`4` Complexes Killed (`NO_NATIVE_CONTACT`):** `145 / 149` complexes passed native inter-chain contact verification.
- **`19` Non-Native / Synthetic / Chimera / Duplicate PDBs Excluded (`27` Raw Spacious Rows Removed From `stage1_spacious_apo_seams.csv.gz`):**
  - *Synthetic cyclic/stapled/engineered binders (`10`):* `8PKX` (`KEAP1+CP11`), `8PKU` (`KEAP1+CP3`), `6WGN` (`KRAS+KD2`), `22IZ` (`MDM2+St3-R`), `3BX7` (`CTLA4+anticalin`), `8DY5` (`IL-17A+spFv CAT2200`), `4KJY` (`CD47+engineered SIRPα FD6`; native human `4CMM` retained), `3L9J` (`TNFα+engineered tetranectin antagonist`), `9O16` (`BCL-2+stapled BAD`), `4BPK` (`BCL-XL+α/β-PUMA`).
  - *Non-human chimeras & viral peptides (`3`):* `6ISC` (mouse `CD226`), `3SBW` (mouse `PD-1`; native human `4ZQK` retained), `7BCY` (viral KSHV `ORF73`).
  - *Stage-0 control (`1`) & duplicate WDR5 Win-motif crystals (`5`):* `6KGB` (`TTR E61K`), `4ERZ`, `4EWR`, `4ERY`, `6OI3`, `9UK3` (`4ESG` WDR5–MLL1 & `4CY1` WDR5–KANSL1 retained).
- **Planar "Pancake-Slit" Trap Killed (`203 / 343` Clean Native Apo Pockets Filtered):** Starting from all **`343` clean native drug-free apo pockets across `88` PDBs** (deposited in [`data/stage1_apo_3d_vs_4d_all_native.csv.gz`](data/stage1_apo_3d_vs_4d_all_native.csv.gz); before excluding the `19` PDBs above, the raw pool was `416` pockets across `107` PDBs), enforcing an exact 3D inscribed-sphere thickness gate (`r_inscribed >= 3.3 Å`, `core30 >= 25 Å³`) eliminated `203` flat planar slits and isolated **`140` genuinely roomy cavities across `80` native human apo complexes** ([`data/stage1_spacious_apo_seams.csv.gz`](data/stage1_spacious_apo_seams.csv.gz)): **`132` dual-chain composite seams** (`frac_A > 0` and `frac_B > 0`) plus **`8` single-chain interface-adjacent allosteric pockets** (`frac_A = 100%, frac_B = 0%`, explicitly tagged `SINGLE_CHAIN_ALLOSTERIC`, including `4PO6`).
- **`15 / 63` Stage-2 Pairs Rejected by Physical Pre-Screen Gate (`p1 > -10.0` or `n<=-10 < 10`):** `6XI7` (`KRAS–RAF`), `4ZQK` (`PD-1–PD-L1`), `8RS8` (`BRCA1–RIF1`), `4ESG` (`WDR5–MLL1`), `4CY1` (`WDR5–KANSL1`), `3KJ0` (`MCL-1–BIM`), `4QVF` (`BCL-XL–BIM`), `5VAU` (`BCL-2–Beclin1`), `5MHC` (`14-3-3–p53`), `6ROY`/`9MQ5`/`9EIK` (`SHP2`), `2B23` (`ERα–NCOA2`), `6Y3O`, `6Y8D`.
- **`19 / 48` Stage-2 Complexes Yielded `0` Flexible-Vina Hits Passing `<= -7.5` & `LE >= 0.29`:** `4EOJ` (`CDK2–CyclinA2`), `5MYC` (`14-3-3–LRRK2`), `3HCT` (`TRAF6–Ubc13`), `3IQJ` (`14-3-3–CRAF`), `8C40` (`14-3-3–ERα`), `9QNJ` (`14-3-3–Tau pS198`), `6SEN`, `8BFC`, `6ZCJ`, `8BI7`, `6A33`, `6FCP`, `8ANC`, `7AOG`, `8C2Y`, `8P0D`, `8VSL`, `30TP`, `6YIA`.

---

## 2. Pass-2 (`Stage 1C + 1D exh=16`) Kills & Downgrades (`58 / 61` Rejected)

| Disqualified / Downgraded Candidate | Target Complex (`PDB`) | Primary Reason Killed / Downgraded |
| :--- | :--- | :--- |
| **`Olaparib`** | `NLRP3–NEK7` (`6NPY`) | `459` existing NLRP3 literature co-mentions + nanomolar PARP1 oncology toxicity + thin `exh=16` decoy margin (`HIVPR -9.88`, `CYP3A4 -11.26`). |
| **`Capmatinib`** | `NLRP3–NEK7` (`6NPY`) | Lost to `HIVPR (-9.67)` & `CYP3A4 (-11.59)` off-target decoys at `exh=16` + potent primary `MET` kinase oncology pharmacology. |
| **`Erysubin D`** | `NLRP3–NEK7` (`6NPY`) | Lost to `HIVPR (-10.03)` & `CYP3A4 (-11.63)` off-target decoys at `exh=16`. |
| **`Efavirenz`** | `Parkin–Ubiquitin` (`6GLC`) | Strong initial bridge (`-8.46`, `ΔΔG_bridge -2.41`, oral BBB+ `5.35 µM`), but failed strict off-target decoy selectivity (`dDec = +0.24`). |
| **`Ganaxolone`** | `14-3-3σ–RELA` (`6QHL`) | Failed strict off-target decoy selectivity (`dDec = +0.27`). |
| **`Perampanel`** | `Parkin–Ub` (`6GLC`), `14-3-3σ–Tau` (`4FL5`) | Promiscuous across multiple unrelated complexes + failed decoy selectivity (`dDec = +0.91` to `+1.08`) + FDA black-box warning. |
| **`Tibolone`** *(Prodrug)* | `SOD1 G85R` Dimer (`2VR8`) | All 3 active human metabolites (`3α-OH`, `3β-OH`, `Δ4`) docked clash-free (`-8.57` to `-8.70`, `ΔΔG_bridge -1.87` to `-2.54`), but downgraded because parent lost to `EGFR (-9.28)` & `CYP3A4 (-10.00)` alongside systemic steroid stroke risk. |
| **`methyl N-[5-...]-carbamate`** | `SOD1 G85R` Dimer (`2VR8`) | Downgraded: `TPSA 107.6` (poor BBB), benzimidazole-carbamate tubulin-binding liability, loses to `CYP3A4 (-10.72)`. |
| **`Donghaecyclinone C`** | `14-3-3σ–Amot` (`7NP2`) | Directly H-bonded `AMOT pSer175.O1P`, but `-8.04` lost to `HIVPR (-8.38)` and `CYP3A4 (-9.03)` at `exh=16`. |
| **`Finetianine`** | `SOD1 G85R` Dimer (`2VR8`) | Downgraded despite strong `-9.60` (`ΔΔG_bridge -3.32`) beating all 4 decoys — *Aconitum* diterpenoid alkaloid carries severe `Nav`-channel cardiotoxicity class liability. |
| **`Veralkamine`** | `NLRP3–NEK7` (`6NPY`) | *Veratrum* steroidal alkaloid — cardiotoxin & teratogen class liability. |
| ***Bufo bufo* Bufadienolide** | `14-3-3σ–RELA` (`6QHL`) | Toad-venom cardiac glycoside (`Na+/K+-ATPase` toxin) + failed decoy margin (`HIVPR -9.75`, `EGFR -9.54`). |
| ***Hyrtios* Scalarane** | `14-3-3σ–RELA` (`6QHL`) | `-8.78` lost to `HIVPR (-9.09)` and `CYP3A4 (-10.56)` at `exh=16`. |
| **`Fluoroestradiol`** | `NLRP3–NEK7` (`6NPY`) | Radioactive PET imaging radiotracer — not a therapeutic oral pill. |
| **`Pyrantel Pamoate`** | `SOD1 G85R` (`2VR8`), `14-3-3σ–RELA` (`6QHL`) | Gut-restricted anthelmintic with negligible systemic/brain absorption. |
| **`Trospium`** | `Parkin–Ub` (`6GLC`), `Menin–MLL1` (`9C4S`) | Non-BBB-penetrant quaternary amine (`8.9 nM` plasma `Cmax`). |
| **`Brexanolone`** | `14-3-3σ–RELA` (`6QHL`) | 60-hour IV-only infusion + failed off-target decoy selectivity (`dDec = +0.80`). |
| **`Estrone`, `Dicumarol`, `Trichlormethiazide`, `Lomefloxacin`** | Multiple | Discontinued / withdrawn clinical status or severe anticoagulation/phototoxicity liabilities. |
| **`36` Additional Stage-1C Finalists** | Top-10 Complexes | Automatically rejected by Stage-1C gates: weak `A+B` bridge (`ΔΔG_bridge > -0.8`), weak cross-PPI selectivity (`ΔVina`), 4D jitter instability, low `LE < 0.30`, or PAH / reactive alerts. |

---

## 3. Stage-2 Full-Atlas (`Stage 2C + 2D exh=16`) Kills & Downgrades (`82 / 85` Rejected)

### Stage-2D `exh=16` (3-Seed) Kills & Downgrades (`12 / 15` Rejected)
| Disqualified / Downgraded Candidate | Target Site (`PDB`) | Primary Reason Killed / Downgraded |
| :--- | :--- | :--- |
| **`Desogestrel` / `Etonogestrel`** *(Prodrug)* | `TYK2` Allosteric (`4PO6`), `14-3-3σ–FOXO3` (`9QNG`) | Active metabolite `Etonogestrel` retained `-9.82` on `4PO6` (beating all 4 decoys), but **downgraded** because it is a sub-nM progesterone-receptor agonist (`>90%` PPB → `< 1 nM` unbound `Cmax`) with zero polar H-bonds; on `9QNG` (`-7.76`) it lost to `EGFR (-8.73)` & `CYP3A4 (-9.75)`. |
| **`Fluorescein`** | `TYK2` Allosteric (`4PO6`) | Diagnostic ophthalmic/angiography dye (`513` TYK2 assay fluorophore co-mentions) — not a systemic drug. |
| **`Estradiol`** | `TYK2` Allosteric (`4PO6`) | Endogenous picomolar sex hormone (`Cmax = 640 pM`, `314` co-mentions). |
| **`Pityriacitrin B`** | `TYK2` Allosteric (`4PO6`) | Promiscuous planar β-carboline with razor-thin `exh=16` decoy margin (`-10.99` vs `COX2 -10.74`, `CYP3A4 -10.94`). |
| **`2'-methylspiro...nonadeca-octaenediol`** | `TYK2` Allosteric (`4PO6`) | Triggered `Brenk Polycyclic_aromatic_hydrocarbon_3` fused-ring alert + narrow `HIVPR (-9.89)` / `COX2 (-9.60)` margin. |
| **`Tiaprofenic Acid`** | `14-3-3σ–IκBα` (`6Y1J`) | Primary COX-1/2 NSAID scoring stronger on `COX2 (-8.31)` & `CYP3A4 (-8.26)` than on `6Y1J (-7.76)` (despite `ΔΔG_bridge -2.01`); non-US approved + cystitis toxicity. |
| **`M Gemcitabine`** *(Diphosphate)* | `14-3-3σ–ARHGEF2` (`31UY`) | Cell-impermeable phosphorylated chemotherapy metabolite (`LogP -2.95`, `TPSA 212`, `Brenk phosphor`) + lost to `COX2 (-8.22)` vs `-7.91`. |
| **`Tryptoquivaline H`** | `PARK7/DJ-1` Dimer (`2OR3`) | *Aspergillus* mycotoxin that lost sharply to `HIVPR (-11.72)` and `CYP3A4 (-11.01)` vs `-10.28` at `exh=16` (despite `-3.93` bridge across `Leu166`). |
| **`stemphyperylenol`** | `PARK7/DJ-1` Dimer (`2OR3`) | Downgraded despite `-9.18` (`ΔΔG_bridge -2.79`, `0/0` papers) across `Leu166/Glu163`: razor-thin `-0.02` margin over `HIVPR (-9.16)`, `CYP3A4 -9.57`, and high `TPSA 115.1` (poor predicted BBB for Parkinson's). |
| **`Trichodin A`** | `PARK7/DJ-1` Dimer (`2OR3`) | Fungal pyridone (`-8.90`, `ΔΔG_bridge -2.85`) lost to `HIVPR (-9.18)`, `EGFR (-9.04)`, and `CYP3A4 (-9.54)` at `exh=16`. |
| **`203737-93-3`** | `14-3-3ζ–USP8` (`6F09`) | Oxime-ether steroid (`-8.18`, `ΔΔG_bridge -1.50`) lost to `HIVPR (-8.47)` & `CYP3A4 (-9.38)` + `3` Brenk alerts (`imine_1`, `O-N` bond, `Aliphatic_long_chain`). |

### Highlighted Stage-2C Automated Hostile-Audit Kills (`70` Total Rejected)
- **`PARK7 / DJ-1` (`2OR3`, Parkinson's):** All `4` FDA finalists — `Olaparib` (`-9.34`, `ddG -2.89`), `Carbamazepine` (`-8.57`, `ddG -2.36`), `Chlorthalidone` (`-8.43`, `ddG -2.34`), and `Palonosetron` (`-8.41`, `ddG -2.88`) — achieved strong dimer bridges yet were **killed by strict decoy selectivity (`dDec = +0.03` to `+0.45`)**.
- **`14-3-3ζ–CFTR` (`5D2D`, Cystic Fibrosis):** `Tamibarotene` (`-8.07`) killed for weak bridge (`ddG -0.51`), weak `dPPI (-0.68)`, and `dDec (+0.45)`.
- **`CD47–SIRPα` (`4CMM`):** `Roxadustat`, `Clozapine`, `Chlorthalidone` killed (`dPPI > -0.50`, `dDec = +0.50` to `+0.98`).
- **`PD-1–PD-L2` (`6UMT`):** `Lecanindole D` (`-8.25`, `ddG -2.99`), `Metolazone`, `Dicumarol` killed (`dPPI > -0.80`, `dDec > 0`, discontinued).
- **`KEAP1–Nrf2` (`2FLU`):** `Delcarduchol` (`-8.52`) killed for weak bridge (`ddG -0.31` — bound KEAP1 alone).
- **`VHL–HIF1α` (`4AJY`) & `VHL–ElonginB` (`6I7Q`):** `Palmarumycin CE3`, `Phanginin F`, `Ganaxolone` killed (`dPPI > -0.84`, `dDec > +0.21`).
- **`MCL-1–HRK` (`9UGP`), `BCL-XL–BAK` (`5FMK`), `KRAS4A–SIN1` (`7VVB`), `HIF-1α–ARNT` (`4H6J`), `Parkin–NEDD8` (`8WZN`), `14-3-3–MYC` (`9QNH`), `14-3-3–YAP1` (`7O07`), `14-3-3–BRAF` (`9EW6`):** All `50+` remaining Stage-2C finalists killed by strict `ΔΔG_bridge`, `ΔVina_PPI <= -1.0`, `dDec <= 0.0`, `4D` thermal jitter `< 75%` (e.g. `Zaleplon 25%`), discontinued (`Mestranol`, `Norethynodrel`, `Mazindol`), ophthalmic-only (`Epinastine`), or topical-only (`Benzoyl Peroxide`) gates.
