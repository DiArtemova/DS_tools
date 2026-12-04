# "Rows with names, cells with holes"

Materials for a presentation in the course *Tools for Data Science*
(Bachelor's programme Mathematical Foundations of Data Science).

The presentation has two parts:

1. **Pandas indexes**: how labels keep your data aligned (Gapminder data).
2. **Missing values**: how to detect, understand, handle and verify (AI usage data).

## What you will learn

- How pandas indexes keep your data aligned.
- How to detect, understand and handle missing values.
- How to check that your fix did not distort the results.

## Repository contents

| File | Description |
|------|-------------|
| `Dataset_1.ipynb` | Part 1: indexes, MultiIndex, `xs`, label alignment (Gapminder) |
| `Dataset_2.ipynb` | Part 2: missing values (AI usage dataset) |
| `Dataset_1.csv` | Gapminder data, 1,704 rows x 6 columns |
| `Dataset_2.csv` | AI usage data, 300 rows x 19 columns |
| `Presentation_Index_Gaps.pdf` | Presentation slides |

## Part 1: Pandas indexes (Gapminder)

- Data: 1,704 rows, 142 countries, years 1952-2007 (every five years).
- Columns: `country`, `year`, `pop`, `continent`, `lifeExp`, `gdpPercap`.
- Main ideas:
  - An index works like a name tag for each row.
  - pandas matches data by label, not by position.
  - If a label is missing on one side, the result is `NaN`.

## Part 2: Missing values (AI usage dataset)

Workflow: **Detect -> Understand -> Handle -> Verify**

- Data: 300 rows, 19 columns. After removing 12 exact duplicates, 288 rows remain.
- Main ideas:
  - Missing is not zero. Zero is a value; `NaN` means "I don't know".
  - There is no magic fix. The right method depends on the data.
  - Always check the effect of your fix. Example: `dropna()` leaves 141 rows
    (about 51% lost) and changes the mean of `Monthly_Income` from 2,343 to 3,203.
- The data is cross-sectional, so time-based methods (`ffill`, `bfill`,
  interpolation) are not suitable for these rows.

## How to run

Requirements: Python 3, pandas 2.2.3, Jupyter.

```bash
pip install pandas==2.2.3 jupyter
jupyter notebook
```

Load the AI dataset like this. The file comes from Excel, so it uses semicolons,
decimal commas and a UTF-8 BOM:

```python
import pandas as pd
df = pd.read_csv("AI_dataset.csv", sep=";", decimal=",", encoding="utf-8-sig")
```

## Data sources

- **Gapminder:** [describe how you loaded it, e.g. the `gapminder` package by
  Jennifer Bryan, or the Gapminder website]
- **AI usage dataset:** [(https://www.kaggle.com/datasets/eishatuzzuhra/ai-usage-and-impact-on-students-and-professionals)]

## References

- pandas documentation
-- Indexing and selecting data https://pandas.pydata.org/docs/user_guide/indexing.html.
-- MultiIndex / advanced indexing https://pandas.pydata.org/docs/user_guide/advanced.html.
-- Working with missing data https://pandas.pydata.org/pandas-docs/stable/user_guide/missing_data.html.

- Books
-- McKinney, W. Python for Data Analysis, 3rd ed., O'Reilly. https://wesmckinney.com/book.
-- Géron, A. Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow.
-- Little, R. J. A. and Rubin, D. B. Statistical Analysis with Missing Data.
-- van Buuren, S. Flexible Imputation of Missing Data. A practical guide to multiple imputation. 

- For going further
-- scikit-learn: Imputation of missing values (covers SimpleImputer, IterativeImputer and KNNImputer, and marking imputed values) https://scikit-learn.org/stable/modules/impute.html


## Author

Diana Artemova, Bachelor's programme Mathematical Foundations of Data Science, 3d semester, Universität Wien

