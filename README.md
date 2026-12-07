# Espresso Machine & Coffee Grinder Specifications Dataset (634 Models)

Open, structured specification dataset of **634 espresso machines and coffee grinders** compiled from published manufacturer specification sheets, manuals, and official product documentation by [Coffee-Review.com](https://coffee-review.com/).

## Live Tools & Interactive Reference

- **Full Equipment Catalog (634 models):** https://coffee-review.com/gear/catalog/
- **Head-to-Head Comparisons (79 matchups):** https://coffee-review.com/compare/
- **Kitchen Cabinet Clearance Calculator:** https://coffee-review.com/clearance/
- **Interactive Equipment Finder:** https://coffee-review.com/finder/
- **Spec Score Methodology:** https://coffee-review.com/methodology/spec-score/
- **Kaggle Dataset (Usability 10.00):** https://www.kaggle.com/datasets/oreldm/espresso-machine-and-grinder-specs-627-models

## What's Inside (`coffee-review-espresso-grinder-specs.csv`)

- **634 models** across major home and prosumer makers (Breville/Sage, De'Longhi, Gaggia, Rancilio, Lelit, Profitec, ECM, Rocket, La Marzocco, Baratza, Eureka, Fellow, Niche, Mazzer, Timemore, Flair, Cafelat, and more).
- **Physical dimensions:** `width_cm`, `depth_cm`, `height_cm`, and weight (`weight_kg`).
- **Core architecture:** boiler/heating system, PID temperature control, portafilter size (`mm`), water tank capacity, pre-infusion, pump type, burr geometry & diameter (for grinders).
- **Deterministic Spec Scores:** `spec_score_overall` plus sensitivity intervals (`spec_score_low`, `spec_score_high`) for all 31 fully profiled models, computed transparently from published specs.
- **Source traceability:** Every profiled model links back to its specification page on [Coffee-Review.com](https://coffee-review.com/gear/).

## Quick Start (Python)

```python
import pandas as pd

df = pd.read_csv("coffee-review-espresso-grinder-specs.csv")
print(f"Total models: {len(df)}")
print(df["maker"].value_counts().head(10))

# Filter compact machines under 25 cm wide
compact = df[(df["width_cm"].notna()) & (df["width_cm"] <= 25)]
print(compact[["maker", "model", "width_cm", "height_cm"]].head(10))
```

## License & Attribution

This dataset is released under **CC BY 4.0**. If you use this dataset in an analysis, notebook, or project, please attribute **Coffee-Review.com** (https://coffee-review.com/).
