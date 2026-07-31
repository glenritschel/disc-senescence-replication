# Consensus senescent signature + reversal shortlist

Genes concordant in direction across **both** cohorts' senescent-state contrast
(GSE244889 and GSE165722), and the LINCS L1000 reversal shortlist for that consensus
signature. Regenerate with `notebooks/Disc_degeneration_replication.ipynb` (Section 8).

## Cross-cohort replication (DE rank-correlation, Spearman)

| Contrast | ρ | p | shared genes |
|---|---|---|---|
| Grade (severe vs mild) | +0.015 | 0.25 (n.s.) | 5,937 |
| Senescent-state (high vs low) | +0.287 | 1.9×10⁻¹²³ | 6,508 |

## Consensus signature

**UP in senescent (senescence + SASP):** CDKN1A (p21), TP53, GLB1 (SA-β-gal), SERPINE1,
IGFBP3, IGFBP7, CCL2, CXCL2, CXCL8/IL-8, MMP3, ADAMTS5, PTX3, ICAM1, CSF1, SOD2, BIRC3,
NFKBIA, TNFAIP3, GBP1, COL4A1, TFPI, B2M.

**DOWN in senescent (chondrogenic NP identity):** ACAN, COL2A1, COL9A2, COL11A1, COL11A2,
COL27A1, VCAN, FRZB, FGFR3, IGF2, FN1, MKX, NKX3-2, CNMD.

## Reversal shortlist (L1000CDS2 on the consensus signature; class-level read)

| Mechanism class | Compounds |
|---|---|
| NF-κB / IKK (senomorphic) | TPCA-1, caffeic acid phenethyl ester, auranofin, 16-hydroxytriptolide |
| HSP90 inhibitors (senolytic) | geldanamycin, radicicol, NVP-AUY922 |
| Statins | fluvastatin, rosuvastatin |
| PI3K/AKT (senolytic node) | A443654 |

Cytotoxic/antineoplastic hits (e.g. BI-2536, brefeldin A) are flagged out as a viability
guard. L1000CDS2 scores are coarse (limited overlap of disc-matrix genes with the L1000
space) — interpret by mechanism class, not exact rank. Illustrative, in-silico; not validated.
