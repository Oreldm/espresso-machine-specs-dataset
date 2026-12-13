# Espresso Machine & Coffee Grinder Specifications Dataset (645 Models)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25091282.svg)](https://doi.org/10.5281/zenodo.25091282)

Open, structured specification dataset of **645 espresso machines and coffee grinders** (614 espresso machines and 31 coffee grinders, including **317 deterministically scored models**) compiled from published manufacturer specification sheets, manuals, and official product documentation by [Coffee-Review.com](https://coffee-review.com/).

## Live Interactive Tools & Data Studies

- **2026 Espresso Machine Specs Data Study (645 Models):** https://coffee-review.com/guides/espresso-machine-specs-data-study/
- **Espresso Portafilter Size Chart (51 mm, 53 mm, 54 mm, 58 mm):** https://coffee-review.com/guides/portafilter-size-chart/
- **Espresso Grinder Comparison Chart (All Burr Sizes):** https://coffee-review.com/guides/espresso-grinder-comparison-chart/
- **Full Equipment Catalog (645 models):** https://coffee-review.com/gear/catalog/
- **Head-to-Head Comparisons (227 EN + 208 localized UK/DE/CA/FR/IT/ES/NL/PL/SE/AU/JP/KR matchups):** https://coffee-review.com/compare/
- **Espresso Accessory Compatibility Finder (650+ models):** https://coffee-review.com/accessories/
- **Interactive Espresso Brew Ratio & Dial-In Calculator:** https://coffee-review.com/espresso-ratio/
- **Interactive Water Hardness & Descaling Calculator:** https://coffee-review.com/water-hardness/
- **Interactive Espresso Grinder Pairing Finder:** https://coffee-review.com/grinder-pairing/
- **Interactive Espresso & Coffee Caffeine Calculator:** https://coffee-review.com/caffeine-calculator/
- **Kitchen Cabinet Clearance Calculator:** https://coffee-review.com/clearance/
- **Interactive Equipment Finder:** https://coffee-review.com/finder/
- **Spec Score Methodology:** https://coffee-review.com/methodology/spec-score/
- **Kaggle Open Dataset (DR 92, Usability 10.00/10):** https://www.kaggle.com/datasets/oreldm/espresso-machine-and-grinder-specs-647-models
- **Kaggle Python EDA Notebook (647 Models & Charts):** https://www.kaggle.com/code/oreldm/espresso-machine-grinder-specs-eda-647-models
- **Hugging Face Dataset (DR 90+):** https://huggingface.co/datasets/oreldm/espresso-machine-specs
- **Zenodo / CERN Permanent DOI:** https://zenodo.org/records/25091282

## What's Inside

- `coffee-review-espresso-grinder-specs.csv` — flat tabular CSV ready for pandas, R, Excel, or SQL.
- `coffee-review-espresso-grinder-specs.json` — structured JSON with dataset metadata and all 645 records.

### Key Columns

- **Coverage:** **645 models** across major home, prosumer, and commercial makers (Breville/Sage, De'Longhi, Ninja, Philips, Gaggia, Rancilio, Lelit, Profitec, ECM, Rocket, La Marzocco, Baratza, Eureka, Fellow, KINGrinder, Niche, Mazzer, Timemore, Turin, Flair, Cafelat, and more).
- **Deterministic Spec Scores:** `spec_score_status`, `spec_score_overall`, sensitivity interval (`spec_score_low`, `spec_score_high`), and `spec_coverage_pct` populated for **296 scored home machines and 21 scored grinders** (317 total scored records).
- **Hardware specs:** `heating`, `temperature_control`, `pump`, `portafilter`, `water_tank`, `water_supply`, `power`, `dimensions_wdh`, `weight`, plus grinder-specific `burr_type`, `burr_diameter`, `adjustment`, and `dosing`.
- **Source traceability:** Every record includes its `profile_url` on [Coffee-Review.com](https://coffee-review.com/gear/) and manufacturer `source_url` where verified.

## Quick Start (Python)

```python
import pandas as pd

df = pd.read_csv("coffee-review-espresso-grinder-specs.csv")
print("Total models:", len(df), "| Scored:", (df["spec_score_status"] == "scored").sum())

# Top 10 highest Spec Score home machines
top = df[(df["kind"] == "machine") & (df["spec_score_status"] == "scored")].sort_values(
    "spec_score_overall", ascending=False
)
print(top[["brand", "name", "heating", "portafilter", "spec_score_overall"]].head(10))
```

## License & Attribution

This dataset is released under **CC BY 4.0**. If you use this dataset in an analysis, notebook, or project, please attribute **Coffee-Review.com** (https://coffee-review.com/).
