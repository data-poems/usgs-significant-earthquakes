---
license: cc0-1.0
task_categories:
  - feature-extraction
language:
  - en
tags:
  - earthquakes
  - usgs
  - seismology
  - geospatial
  - natural-disasters
  - north-america
  - earth-science
  - geology
pretty_name: USGS M4.5+ North American Earthquakes (2000-2025)
size_categories:
  - 1K<n<10K
---

# USGS M4.5+ North American Earthquakes (2000-2025)

3,741 unique USGS seismic event records (magnitude 4.5+) within North American geographic bounds from 2000-2025.

USGS Earthquake Hazards Program data with a magnitude cutoff of 4.5. The snapshot contains 3,738 earthquakes, two explosions, and one landslide.

## Dataset Structure

See `demo_notebook.ipynb` for data exploration examples. It requires a Jupyter-compatible environment with Python 3, pandas, NumPy, and Matplotlib with the `seaborn-v0_8-whitegrid` style. Run its cells in order from the repository directory. Dependency versions are not pinned; the analysis includes all three event types.

## Provenance & Limits

The documented selection is magnitude 4.5 or greater, dates in 2000-2025, latitude 20 to 70 degrees north, and longitude -170 to -65 degrees. The tracked files and Git history contain no original extraction query or retrieval date. The initial commit is dated February 14, 2026, which does not establish when the data was retrieved. Events range from January 1, 2000, to December 21, 2025; complete coverage through the end of 2025 is not established.

The earlier 92.5% filtering claim has no recorded source count or calculation and cannot be verified. "Significant" refers to this dataset's magnitude cutoff; no USGS significance selection is documented. USGS event IDs are absent from both the snapshot and available history, so they cannot be restored reliably offline. A future source export should retain them for traceability. See the repository README for record fields and date corrections.

## Usage

The hosted example requires the `datasets` package. The local example uses only Python's standard library; run it from the repository directory.

```python
from datasets import load_dataset

# Load the dataset
dataset = load_dataset("lukeslp/usgs-significant-earthquakes")

```

Or load the local file:

```python
import json
with open('usgs_significant_earthquakes.json') as f:
    data = json.load(f)
```

## Citation

```bibtex
@dataset{usgs_significant_earthquakes_2026,
  title = {USGS M4.5+ North American Earthquakes (2000-2025)},
  author = {Steuber, Luke},
  year = {2026},
  url = {https://huggingface.co/datasets/lukeslp/usgs-significant-earthquakes}
}
```


## Distribution

- **GitHub**: [data-poems/usgs-significant-earthquakes](https://github.com/data-poems/usgs-significant-earthquakes)

## License

CC0-1.0; see [LICENSE.md](LICENSE.md). Source: [USGS Earthquake Hazards Program](https://earthquake.usgs.gov/earthquakes/).
