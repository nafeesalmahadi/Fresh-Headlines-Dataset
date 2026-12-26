# FreshHeadlines: A Time-Split Dataset of English Headlines and Fact-Checked Claims (2024–2026)

FreshHeadlines is a balanced dataset for **binary fake news headline classification** (REAL or FAKE). It contains **25,478** short English items from **January 2024 to October 2026**. Every item keeps its **source and publisher** so that results can be checked per source. The test set comes **only from 2026**.

This dataset accompanies the paper:

> *HeadSift: A Source-Controlled and Time-Split Evaluation Framework for Transformer-Based Fake News Headline Detection on FreshHeadlines* (under review).

---

## Authors

| Name | Role | Email |
|---|---|---|
| **Mohammed Riachat Rahat** | Built the dataset (collection, cleaning, labelling and checking) | riachatrahat@gmail.com |
| **Nafees Al Mahadi** | Helped refine and finalize the dataset | nafeesalmahadi007@gmail.com |

---

## Why this dataset

Many headline datasets take REAL items from newspapers and FAKE items from fact-checking sites. In such data the source almost decides the label. A model can then score well by learning who wrote the text instead of whether the claim is true. FreshHeadlines keeps the source of every item so that you can:

- compare your model with a **source-only baseline** that reads no text
- score it on **source-controlled subsets** where both labels come from the same source
- run a **leave-one-publisher-out (LOPO)** test

We recommend reporting all three next to plain accuracy.

---

## Files

| File | What it holds |
|---|---|
| `fresh_headlines_2024_2026.csv` | The full dataset (25,478 rows) with the split column |
| `train.csv` / `validation.csv` / `test.csv` | The same rows split by date |
| `stats/by_source.csv` | Row counts per label, source and publisher |
| `stats/by_year.csv` | REAL and FAKE counts per year |
| `stats/by_split.csv` | REAL and FAKE counts per split |
| `manual_check.csv` | The 146 rows checked by hand against their source pages |
| `LICENSE` | Terms of use |

---

## Columns

| Column | Type | Description |
|---|---|---|
| `id` | integer | Unique row id |
| `headline` | text | The headline or the fact-checked claim |
| `label` | text | `REAL` or `FAKE` |
| `split` | text | `train`, `validation` or `test` |
| `date` | date | Publication or review date (YYYY-MM-DD) |
| `source` | text | Collection source: New York Times, The Guardian, RSS or Google Fact Check |
| `publisher` | text | The outlet or fact-checker (56 publishers in total) |
| `rating` | text | Original rating text from the fact-checker (or `published` for newspaper items) |
| `type` | text | `newspaper` or `fact-check` |
| `url` | text | Link to the original page |
| `words` | integer | Number of words in the headline |

---

## Splits

The data are split **by date** so that the test set holds only later events.

| Split | Dates | Rows | REAL | FAKE |
|---|---|---:|---:|---:|
| Train | Jan 2024 – Dec 2025 | 17,090 | 8,506 | 8,584 |
| Validation | Jan 2024 – Dec 2025 | 3,016 | 1,547 | 1,469 |
| Test | Jan 2026 – Oct 2026 | 5,372 | 2,686 | 2,686 |
| **Total** | | **25,478** | **12,739** | **12,739** |

Any training or validation item whose normalized text also appears in the test set was removed.

**Useful test subsets**

- **Mixed-source rows:** the 2,913 fact-checker test rows (227 REAL). Only this source holds both labels.
- **Snopes rows:** 504 test rows (208 REAL).
- **LOPO (Snopes held out):** remove every Snopes row and its exact text matches from train and validation (leaving 16,008 and 2,827 rows). Then test on all 1,775 Snopes rows and on the 4,868 test rows of other publishers as a control.

---

## How the data were built

1. **Collection (61,574 rows).** REAL items are headlines from The New York Times, The Guardian and a few RSS feeds. Fact-checked claims were collected through Google Fact Check.
2. **Labels.** A claim rated "True" by a fact-checker is labelled REAL. A claim rated false, altered or misleading is labelled FAKE. Newspaper headlines are labelled REAL.
3. **Cleaning (50,750 unique rows).** We filtered by language, length and date and removed duplicates and items with conflicting labels.
4. **Balancing (25,478 rows).** We sampled equal REAL and FAKE counts (12,739 each).
5. **Time split.** Train and validation from 2024–2025 and test from 2026 only.
6. **Label check.** We compared 146 rows by hand with their source pages. All 146 agreed with their labels.

---

## Known limits

- **The source almost decides the label.** Every newspaper item is REAL and about 94% of fact-checker items are FAKE (Cramér's V = 0.94). This is the reason the dataset keeps the source column. Please do not report plain accuracy alone.
- **Few REAL fact-checker claims.** Only 227 REAL fact-checker claims are in the test set and Snopes supplies most of them.
- **English only** and **headline text only** with no article body or evidence.
- Labels follow the fact-checkers' ratings. They can contain errors.

---

## How to load

```python
import pandas as pd

df = pd.read_csv("fresh_headlines_2024_2026.csv")
train = df[df.split == "train"]
test = df[df.split == "test"]

# source-controlled subset: fact-checker rows only
mixed_test = test[test.type == "fact-check"]
```

---

## Terms of use

- **Permission is required.** This dataset may not be used, copied or shared without written permission from the authors. To ask for permission, please email both authors with your name, your institution and how you plan to use the data.
- **Reviewers** of the paper above may download and use the data only to check the paper's results.
- **Headline text and URLs** belong to their original publishers and fact-checkers. Any permitted use must also follow each publisher's terms.
- If you are a rights holder and want an item removed, please open an issue.

See `LICENSE` for the full terms.

---

## Citation

If you use FreshHeadlines with permission, please cite:

```bibtex
@misc{freshheadlines2027,
  title  = {HeadSift: A Source-Controlled and Time-Split Evaluation Framework for Transformer-Based Fake News Headline Detection on FreshHeadlines},
  author = {Rahat, Mohammed Riachat and Al Mahadi, Nafees},
  year   = {2027},
  note   = {Under review}
}
```

---

## Contact

- Mohammed Riachat Rahat: riachatrahat@gmail.com
- Nafees Al Mahadi: nafeesalmahadi007@gmail.com
