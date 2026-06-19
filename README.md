# ProbeHarbour

> Isoform-resolved spatial transcriptomics probe design.

ProbeHarbour designs, scores, filters, and annotates split-ligation probes for
isoform-specific exon-exon junctions. It is built for Xenium spatial
transcriptomics but the core design engine is chemistry-agnostic.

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

## Install

```sh
pip install -e .
```

## Quick start

```python
from probeharbour.config import load_preset, list_presets
from probeharbour.thermodynamics import set_chemistry
from probeharbour.design import IsoformProbeDesigner

# Load a chemistry preset
cfg = load_preset('xenium_prime_5k_human')
set_chemistry('5k')

# Design probes for a gene
designer = IsoformProbeDesigner(td, arm_len=20, config=cfg)
probes = designer.design_gene('MYL6')
```
