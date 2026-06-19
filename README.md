<p align="center">
  <img src="assets/ProbeHarbour_logo.png" alt="ProbeHarbour" width="340">
</p>

<p align="center">
  <em>Isoform-resolved spatial transcriptomics probe design</em>
</p>

<p align="center">
  <a href="#installation">Installation</a> &middot;
  <a href="#quick-start">Quick start</a> &middot;
  <a href="#tutorials">Tutorials</a> &middot;
  <a href="#modules">Modules</a> &middot;
  <a href="#license">License</a>
</p>

---

ProbeHarbour designs, scores, filters, and annotates split-ligation probes for
isoform-specific exon-exon junctions. It is built for 10x Genomics Xenium
spatial transcriptomics but the core design engine is chemistry-agnostic.

**Key capabilities:**

- **Isoform-specific junction design** &mdash; automatically identify isoform-specific exon-exon junctions and design probe candidates with configurable arm length and slide window
- **Multi-tier scoring** &mdash; Tm balance, folding energy, GC content, ligation dinucleotide preference, and BLAST specificity rolled into a single composite score
- **Panel-aware spacing** &mdash; respect existing Xenium panel probe positions when adding new isoform probes
- **ProbeStore** &mdash; persistent, rescoreable probe storage with merging across panels and chemistries
- **Publication-quality visualisation** &mdash; gene structure maps, probe radar charts, and thermodynamic distribution plots

## Installation

```bash
pip install -e .
```

**Dependencies:** `numpy`, `pandas`, `primer3-py`, `pysam`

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

# Export to BED
save_probes_bed(ranked, 'isoform_probes.bed')
```

### Merge and rescore stores

```python
# Merge stores across panels
merged = store_mouse.merge(store_human)
merged.save('all_5k')

# Rescore with a different config
merged.rescore(new_config)
```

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
| `config` | Load and manage JSON configuration presets |
| `thermodynamics` | Tm calculation, folding energy, structural QC, sequence-quality filters |
| `probe` | `ProbeCandidate` dataclass and BED export |
| `coordinates` | Genomic ↔ spliced coordinate mapping |
| `design` | `IsoformProbeDesigner`, `score_probe`, junction design helpers |
| `filters` | Quality filtering, spacing, ranking |
| `loaders` | BED parsing, panel/external probe loading, probe matching |
| `blast` | Three-tier BLAST specificity annotation |
| `characterize` | Thermodynamic and sequence-quality characterization |
| `viz` | Publication-quality plotting (Nature style) |
| `store` | `ProbeStore` — persistent, rescoreable probe storage with spacing-aware selection |

## Supported panels

ProbeHarbour has been validated on:

| Panel | Probes | Genes | Junction-spanning |
|-------|--------|-------|-------------------|
| Xenium Prime 5K Mouse | 10,534 | 4,981 | 1,513 (14.4%) |
| Xenium Prime 5K Human | 14,846 | 4,978 | 1,815 (12.2%) |
| Xenium V1 Mouse (combined) | 4,902 | 609 | 870 (17.7%) |
| Xenium V1 Human (combined) | 16,181 | 1,370 | 2,346 (14.5%) |

Designer recovery rate: **100%** on Xenium panel junction probes (200 tested), **97%** on a 96-probe custom isoform panel.

## License

Apache 2.0
