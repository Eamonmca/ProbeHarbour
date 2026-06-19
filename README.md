<p align="center">
  <img src="assets/ProbeHarbour_logo.png" alt="ProbeHarbour" width="340">
</p>

<p align="center">
  <em>Isoform-resolved spatial transcriptomics probe design</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/python-%E2%89%A53.9-3776AB?logo=python&logoColor=white" alt="Python 3.9+">
  <img src="https://img.shields.io/badge/license-Apache%202.0-blue" alt="License">
  <img src="https://img.shields.io/badge/built%20with-nbdev-4B8BBE" alt="nbdev">
  <img src="https://img.shields.io/badge/platform-Xenium-00A86B" alt="Xenium">
</p>

<p align="center">
  <a href="#installation">Installation</a> &middot;
  <a href="#overview">Overview</a> &middot;
  <a href="#quick-start">Quick start</a> &middot;
  <a href="#how-it-works">How it works</a> &middot;
  <a href="#tutorials">Tutorials</a> &middot;
  <a href="#modules">Modules</a> &middot;
  <a href="#license">License</a>
</p>

---

ProbeHarbour is a Python API for the design, scoring, characterisation, and
storage of split-ligation probes targeting isoform-specific exon-exon junctions
for spatial transcriptomics. It is built for 10x Genomics Xenium but the core
design engine is chemistry-agnostic.

By placing each probe in transcript, genomic, and splice-graph context,
ProbeHarbour distinguishes probes that primarily measure gene-level abundance
from probes capable of resolving alternative isoform structure. This enables:

- **Characterisation** of existing commercial panels &mdash; reverse-engineer the biological target of every probe in a published Xenium panel
- **Rational design** of add-on probes for isoform-discriminating junction events
- **Prioritisation** of candidates according to empirical Xenium-like design constraints

## Installation

```bash
pip install -e .
```

**Dependencies:** `numpy`, `pandas`, `primer3-py`, `pysam`

## Overview

```
                         ┌─────────────────┐
                         │   GTF + FASTA    │
                         └────────┬────────┘
                                  │
                                  ▼
┌──────────┐          ┌──────────────────────┐
│ BED file │─────────▶│   TranscriptData     │
│ (panel)  │          │   junction mapping   │
└──────────┘          └──────────┬───────────┘
                                 │
                    ┌────────────┴────────────┐
                    ▼                         ▼
          ┌─────────────────┐      ┌─────────────────────┐
          │ IsoformProbe    │      │ characterize_probe   │
          │ Designer        │      │ _set                 │
          │ (de novo)       │      │ (existing probes)    │
          └────────┬────────┘      └──────────┬───────────┘
                   │                          │
                   └────────────┬─────────────┘
                                ▼
                     ┌─────────────────────┐
                     │     ProbeStore      │
                     │  score · filter ·   │
                     │  merge · export     │
                     └─────────────────────┘
```

ProbeHarbour takes two paths to the same destination: **reverse-engineer** an
existing panel from BED12 probe-location files, or **design new** isoform-specific
junction probes de novo. Both converge into a `ProbeStore`.

### Reverse engineering and characterisation

Given a published probe panel, ProbeHarbour reconstructs the biological target
of every probe. The pipeline ingests 10x BED12 files where junction-spanning
probes have two exon blocks. The block sum (not the genomic span, which includes
the intron) gives the true probe length; arm length is `sum(block_sizes) // 2`,
yielding **16 nt** arms for Prime 5K and **20 nt** arms for V1. Each binder is
aligned against an annotated cDNA index built from a compressed GTF and reference
FASTA to classify probes as junction-spanning or non-junction-spanning.

Junction-spanning probes are assigned a junction identity, genomic coordinates,
supporting transcript set, and an isoform-specificity class:

| Class | Definition |
|-------|------------|
| **Constitutive** | Present in all annotated transcripts of the gene |
| **Isoform-specific** | Present in exactly one annotated transcript |
| **Partially specific** | Present in more than one but not all transcripts |

Isoform-specific and partially specific junctions sit on bubbles in the splice
graph and can distinguish transcript isoforms, cell types, or cell states.

### Probe design

For each junction, the designer locates the exon-exon boundary in the spliced
transcript and generates candidates at offsets around the cut position:

```
rbd5 = spliced_seq[cut - arm_len : cut]
rbd3 = spliced_seq[cut : cut + arm_len]
lig_dinuc = rbd5[-1] + rbd3[0]
```

All candidates are retained with thermodynamic metrics, filter flags, genomic
coordinates, junction class, and scores. Hard filtering is deferred to
post-processing, so the same candidate pool can be rescored and re-filtered
without repeating the compute-intensive design step.

### Scoring

The ligation dinucleotide &mdash; the terminal nucleotide of rbd5 plus the first
nucleotide of rbd3 &mdash; directly affects nick-ligation efficiency, so scoring
penalises unfavourable dinucleotides. ProbeHarbour supports multiple scoring
systems specified in JSON configs:

| Config | Approach | Description |
|--------|----------|-------------|
| `10x_score` | **LIGBASE** | Per-dinucleotide weights calibrated against 10x 5K panel data. `score = LIGBASE[dinuc] / (1 + n_flags)`. Max score of 1.0 requires a preferred dinucleotide and zero flags. |
| `10x_score_v1` | **LIGBASE (V1)** | Weights derived from empirical dinucleotide frequency of quality-filtered V1 panel probes, normalised to max = 1. |
| `10x_guide_v1` | **Tier-based** | Dinucleotides grouped into preferred / neutral / non-preferred tiers with hard/soft Tm gates, per 10x CG000683 Rev B. |
| `xenium_prime_5k_*` | **Weighted multi-component** | Panel-calibrated percentile thresholds with tunable weights across Tm, fold, dinuc, GC, BLAST, repeats. |

Active flags include: full-binder Tm outside the configured range, simple tandem
repeats, C-runs of five or more nucleotides, and predicted homodimer below
threshold. Multiple scores per probe can be saved, and rescoring can be performed
at any later stage.

### Thermodynamics and QC

Tm is calculated using SantaLucia nearest-neighbour parameters via Primer3
(80 mM monovalent salt, 5 mM divalent salt, 0 mM dNTPs, 1500 nM DNA).
Secondary structure is assessed with ViennaRNA (hairpins, homodimers,
heterodimers). Additional flags cover GC content, simple repeats, and
homopolymer runs.

### BLAST specificity

Nucleotide BLAST is run separately on the full binder, the rbd5 arm, and the
rbd3 arm against the respective species transcriptome. An individual arm can have
partial matches elsewhere, especially for 16 nt arms, while the combined 32 nt
or 40 nt binder should be specific to the intended target.

### Validation

**Custom panel recovery:** The designer was run for all annotated junctions of a
45-gene, 96-probe custom isoform panel. At a sliding window of 6 nt, the designer
recovered **93 of 96 probes** (96.9%). The three unrecovered probes target
junctions annotated in human but absent from the GRCm38.102 mouse build.

**Panel overlap:** For each of the four published Xenium panel stores, the designer
was run across all annotated junctions of genes carrying junction-spanning probes.
Overlap is **near-complete**, confirming the designer reaches the same sequence
space as the manufacturer.

**Genome-wide coverage:** At a score threshold of &ge; 0.5, the design pool covers
~69&ndash;71% of 5K junctions and ~81&ndash;83% of V1 junctions. Isoform-specific
junctions are not depleted for high-scoring candidates relative to constitutive
junctions, indicating they are not intrinsically harder to target.

## Quick start

### Design isoform probes for a gene

```python
from probeharbour.config import load_preset
from probeharbour.thermodynamics import set_chemistry
from probeharbour.design import IsoformProbeDesigner
from probeharbour.store import ProbeStore
from allos.transcript_data import TranscriptData

# Load references and configure chemistry
td = TranscriptData(gtf_file="annotation.gtf.gz", reference_fasta="genome.fa.gz")
set_chemistry('5k')
cfg = load_preset('10x_score')

# Design probes for all isoform-specific junctions
designer = IsoformProbeDesigner(td, arm_len=16, slide=5)
probes = designer.design_gene('Snap25', n_best=3)

# Score and store
store = ProbeStore.from_design(probes, config=cfg, name='Snap25_isoform', td=td)
store.summary()
```

```
ProbeStore  : Snap25_isoform
Config      : 10x_score
Probes      : 12  (candidates)
Genes       : 1
Junc-span   : 12 / 12  (100.0%)
raw_design_score  : median=0.8033  p25=0.4673  p75=1.0000
```

### Characterize an existing probe set

```python
from probeharbour.characterize import characterize_probe_set
from probeharbour.store import ProbeStore
from probeharbour.thermodynamics import set_chemistry
import pandas as pd

probes = pd.read_csv('my_probes.csv')  # columns: probe_name, rbd5, rbd3
set_chemistry('5k')

stats = characterize_probe_set(probes)
store = ProbeStore.from_stats(stats, config={}, name='my_panel')
store.summary()
```

### Load a Xenium panel from BED

```python
from probeharbour.store import build_store_from_bed

store = build_store_from_bed(
    name='xenium_prime_5k_human',
    bed='panel_probe_locations.bed',
    gtf='Homo_sapiens.GRCh38.110.gtf.gz',
    fasta='Homo_sapiens.GRCh38.dna.primary_assembly.fa.gz',
    preset='xenium_prime_5k_human',
)
```

### Filter, rank, and export

```python
from probeharbour.filters import filter_probes, rank_candidates
from probeharbour.probe import save_probes_bed

passing, failing = filter_probes(store.candidates)
ranked = rank_candidates(passing)

# Export to BED or FASTA
save_probes_bed(ranked, 'isoform_probes.bed')
```

### Merge and rescore stores

```python
# Merge stores across panels
merged = store_mouse.merge(store_human)
merged.save('all_5k')

# Rescore with a different config at any time
merged.rescore(new_config)
```

## Supported panels

| Panel group | Store name | 10x panel manifest(s) | Reference | Arm |
|-------------|------------|----------------------|-----------|-----|
| Xenium Prime 5K Mouse | `xenium_prime_5k_mouse` | Pan Tissue & Pathways | GRCm38.102 | 16 nt |
| Xenium Prime 5K Human | `xenium_prime_5k_human` | Pan Tissue & Pathways | GRCh38.110 | 16 nt |
| Xenium V1 Mouse | `xenium_v1_mouse_combined` | Brain; Tissue Atlassing | GRCm38.102 | 20 nt |
| Xenium V1 Human | `xenium_v1_human_combined` | Brain; Breast; Colon; Immuno-Oncology; Lung; Multi-Tissue & Cancer; Skin | GRCh38.98 | 20 nt |

| Panel | Probes | Genes | Junction-spanning |
|-------|--------|-------|-------------------|
| Prime 5K Mouse | 10,534 | 4,981 | 1,513 (14.4%) |
| Prime 5K Human | 14,846 | 4,978 | 1,815 (12.2%) |
| V1 Mouse (combined) | 4,902 | 609 | 870 (17.7%) |
| V1 Human (combined) | 16,181 | 1,370 | 2,346 (14.5%) |

## Tutorials

End-to-end tutorials are in [`tutorial_notebooks/`](tutorial_notebooks/):

| # | Tutorial | Description |
|---|----------|-------------|
| 01 | [BED to ProbeStore](tutorial_notebooks/tutorial_01_loading_panels.ipynb) | Load Xenium panels from BED, map probes to transcripts, build ProbeStores |
| 02 | [ProbeStore statistics](tutorial_notebooks/tutorial_02_probestore_statistics.ipynb) | Explore thermodynamic, sequence-quality, and BLAST statistics across panels |
| 03 | [Custom isoform panel](tutorial_notebooks/tutorial_03_custom_isoform_panel.ipynb) | Characterize a custom 96-probe isoform panel and build a ProbeStore |
| 04 | [Designer validation](tutorial_notebooks/tutorial_04_designer.ipynb) | Validate the designer reproduces panel probes and compare scoring |
| 05 | [Design a gene](tutorial_notebooks/tutorial_05_design_gene.ipynb) | Full workflow: explore junctions, design probes, filter, visualise, export |

## Modules

| Module | Description |
|--------|-------------|
| `config` | Load and manage JSON scoring configurations and chemistry presets |
| `thermodynamics` | Tm calculation, folding energy, structural QC, sequence-quality filters |
| `probe` | `ProbeCandidate` dataclass and BED export |
| `coordinates` | Genomic ↔ spliced coordinate mapping |
| `design` | `IsoformProbeDesigner`, `score_probe`, junction design helpers |
| `filters` | Quality filtering, spacing, ranking |
| `loaders` | BED parsing, panel/external probe loading, probe matching |
| `blast` | Three-tier BLAST specificity annotation (full binder, rbd5, rbd3) |
| `characterize` | Thermodynamic and sequence-quality characterization |
| `viz` | Gene structure maps, probe radar charts, distribution plots |
| `store` | `ProbeStore` — persistent, rescoreable probe storage with spacing-aware selection |

## License

Apache 2.0
