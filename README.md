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
dataset_info:
  features:
    - name: latitude
      dtype: float64
    - name: longitude
      dtype: float64
    - name: name
      dtype: string
    - name: description
      dtype: string
    - name: category
      dtype: string
    - name: date
      dtype: string
    - name: time_utc
      dtype: string
    - name: country
      dtype: string
    - name: magnitude
      dtype: float64
    - name: depth_km
      dtype: float64
    - name: place
      dtype: string
    - name: earthquake_type
      dtype: string
  splits:
    - name: train
      num_examples: 3741
---

# USGS M4.5+ North American Earthquakes (2000-2025)

3,741 unique USGS seismic event records (magnitude 4.5+) within North American geographic bounds from 2000-2025.

## What's Inside

- 3,741 unique events dated January 1, 2000, through December 21, 2025
- Magnitude 4.5+ only (felt regionally)
- North American coverage (20°N-70°N, 170°W-65°W)
- Complete coordinates for mapping

## Geographic Coverage

| Region | Latitude | Longitude |
|--------|----------|-----------|
| North | 70°N | - |
| South | 20°N | - |
| West | - | 170°W |
| East | - | 65°W |

Covers continental US, Canada, Mexico, Alaska, and Caribbean.

## Record Structure

```json
{
  "latitude": 35.7695,
  "longitude": -117.5993333,
  "name": "Ridgecrest Earthquake Sequence",
  "description": "Magnitude 7.1 earthquake - Ridgecrest Earthquake Sequence. Depth: 8km.",
  "category": "significant_earthquakes",
  "date": "2019-07-06",
  "time_utc": "2019-07-06T03:19:53.040Z",
  "country": null,
  "magnitude": 7.1,
  "depth_km": 8.0,
  "place": "Ridgecrest Earthquake Sequence",
  "earthquake_type": "earthquake"
}
```

- `date` is the UTC calendar day. `time_utc` is the exact origin time in ISO 8601.
- `country` is empty in every record.
- `earthquake_type` is `earthquake` for 3,738 records, `explosion` for 2 and `landslide` for 1. The snapshot includes all three event types.

Until November 2026 the `date` field was broken: it held a millisecond timestamp with `-01-01` appended. That is fixed, and `time_utc` was added at the same time.

## Usage

The example below requires Python 3 and pandas. Run it from the repository directory.

```python
import json
import pandas as pd

with open('usgs_significant_earthquakes.json') as f:
    quakes = json.load(f)

df = pd.DataFrame(quakes)
print(f"Total events: {len(df):,}")

# Find major earthquakes (M6+)
major = df[df['magnitude'] >= 6.0]

# Group by year
df['year'] = pd.to_datetime(df['date']).dt.year
yearly = df.groupby('year').size()
```

## Notebook

Open `demo_notebook.ipynb` in a Jupyter-compatible environment with a Python 3 kernel. Its imports require pandas, NumPy, and Matplotlib; Matplotlib must provide the `seaborn-v0_8-whitegrid` style. Run the cells in order with the repository directory as the working directory so the local JSON file is available. Dependency versions are not pinned. The notebook analyzes all event types, including the two explosions and one landslide.

## Source, Provenance & Limits

The source is the [USGS Earthquake Hazards Program](https://earthquake.usgs.gov/earthquakes/). The documented selection is magnitude 4.5 or greater, dates in 2000-2025, latitude 20 to 70 degrees north, and longitude -170 to -65 degrees. The original extraction query and retrieval date are not recorded in the tracked files or Git history. The initial dataset commit is dated February 14, 2026; that is not a verified retrieval date. The latest event in this snapshot is December 21, 2025, so it does not establish complete coverage through the end of 2025.

The earlier 92.5% filtering claim has no recorded source count or calculation and cannot be verified from this snapshot. The magnitude cutoff alone does not establish a percentage of events removed. Here, "significant" refers to the dataset's magnitude cutoff; no USGS significance selection is documented.

USGS event IDs were not retained in the original committed records and are absent from the available history. Exact origin times, coordinates, and event details remain available for matching, but IDs cannot be restored reliably offline. A future source export should retain USGS event IDs for traceability.

## License

CC0-1.0; see [LICENSE.md](LICENSE.md). The underlying USGS data is a U.S. government work in the public domain.

## Distribution

- **HuggingFace**: [lukeslp/usgs-significant-earthquakes](https://huggingface.co/datasets/lukeslp/usgs-significant-earthquakes)
- **GitHub Gist**: [Demo Notebook](https://gist.github.com/lukeslp/98c82e896ad688a4fc0407a3b76e59f7)

## Structured Data (JSON-LD)

```json
{
  "@context": "https://schema.org",
  "@type": "Dataset",
  "name": "USGS M4.5+ North American Earthquakes (2000-2025)",
  "description": "3,741 unique USGS seismic event records (magnitude 4.5+) within North American geographic bounds from 2000-2025, including 3,738 earthquakes, two explosions, and one landslide.",
  "url": "https://huggingface.co/datasets/lukeslp/usgs-significant-earthquakes",
  "license": "https://creativecommons.org/publicdomain/zero/1.0/",
  "creator": {
    "@type": "Person",
    "name": "Luke Steuber",
    "url": "https://lukesteuber.com"
  },
  "keywords": ["earthquakes", "USGS", "seismology", "natural disasters", "geospatial", "North America"],
  "temporalCoverage": "2000/2025",
  "spatialCoverage": {
    "@type": "Place",
    "name": "North America"
  },
  "distribution": [
    {
      "@type": "DataDownload",
      "encodingFormat": "application/json",
      "contentUrl": "https://huggingface.co/datasets/lukeslp/usgs-significant-earthquakes"
    }
  ]
}
```
