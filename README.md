# Disc senescence replication

Code and data behind the preprint **"A senescent-cell transcriptional program in
intervertebral disc degeneration replicates across cohorts and platforms, whereas
the degeneration-grade contrast does not"** (`docs/Disc_senescence_replication_preprint.pdf`).

## The finding, in one figure

![cross-cohort rank-correlation](results/rho_figure.png)

Two independent human nucleus-pulposus (NP) single-cell datasets, different platforms
(GSE244889, 10x; GSE165722, BD Rhapsody). We compared two differential-expression
contrasts within the disc-cell population and measured how well each **replicates across
cohorts** (Spearman rank-correlation of per-gene log-fold-changes over the shared gene
universe):

- **Degeneration-grade contrast (severe vs mild): does *not* replicate** — ρ = +0.015
  (p = 0.25). The collagen/matrix axis even reverses direction between cohorts.
- **Senescent-state contrast (senescence-high vs -low NP cells): replicates** — ρ = +0.287
  (p = 1.9×10⁻¹²³), giving a consensus senescence/SASP signature (CDKN1A, TP53, GLB1,
  SERPINE1, IGFBP3/7, CCL2, CXCL2, MMP3, ADAMTS5 up; ACAN, COL2A1, VCAN, FRZB down).

Querying the consensus signature against LINCS L1000 returns a reversal shortlist dominated
by **NF-κB/IKK inhibitors** and **HSP90 inhibitors** (see the preprint, Table 2).

## Why this matters (and what it is *not*)

The contribution is **methodological**: a binary disease-*stage* contrast is an unreliable
basis for cross-cohort single-cell signature analysis when the disease trajectory is
non-monotonic (as disc degeneration is); a within-cell *state* contrast is portable. Verify
replication with a rank-correlation over shared genes, not top-N gene-set overlap.

This is **not** a therapeutic-novelty claim. Senotherapeutic approaches to disc degeneration
are already well established (dasatinib+quercetin, senotherapeutics for human IVDD, local
NF-κB inhibition; β-galactosidase-activated senolytics in joint degeneration). This repo is
a computational validation of that known biology, released openly. See `PRIOR_ART.md`.

## Reproduce

Notebooks run on Google Colab (they need internet to GEO and the L1000CDS2 API; CPU is fine).

- `notebooks/Disc_degeneration_repurposing_pipeline_v2.ipynb` — single-dataset pipeline
  (disc-cell isolation, gene-space cleanup, within-disc contrast, L1000 reversal, guardrails).
- `notebooks/Disc_degeneration_replication.ipynb` — two-dataset replication: grade and
  senescent-state contrasts on GSE244889 + GSE165722, DE rank-correlation, and the consensus
  senescent signature → replication-backed reversal shortlist.

Open in Colab → run the install cell → Restart session → run top to bottom.

## Data

Public GEO: **GSE244889** (human NP, mild vs severe), **GSE165722** (human NP, 8 donors,
Grade I–IV; Tu et al. 2022).

## License

MIT — see `LICENSE`. Built by Glen Ritschel (Ritschel Research) in collaboration with
Claude (Anthropic), 2026. Discovery-stage, in-silico; not medical advice.
