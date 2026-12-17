# Metascience: How Journal Articles Have Changed

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Python 3](https://img.shields.io/badge/python-3-blue.svg)

A bibliometric study of how scientific articles have changed over time: how long they are, how
many authors they have, and whether that differs by field and by journal prestige (SCImago
Journal Rank, SJR). It collects article and author metadata by scraping and through the PubMed,
CrossRef and OpenAlex APIs, groups journals into SJR tiers with K-Means and KNN, and includes
scripts to estimate author gender and ethnicity from names.

## Results

### Exploratory analysis across six fields

From [`notebooks/initial-eda.pdf`](notebooks/initial-eda.pdf). Values are approximate, read
from the charts. The dataset behind these charts (computer science, data science,
environmental science, pharmacology, political science and public health, 2010 to 2024) is not
committed; the PubMed script searches by topic over the same years.

- **Articles got shorter.** Mean length fell from about 14 pages in 2010 to about 10.6 in 2024,
  with most of the drop after 2021.
- **Author teams grew, then fell back.** Mean authors per article went from about 3.7 (2014) to
  a peak of about 6.7 in 2021, then dropped to about 4.6 in 2024.
- **Fields differ a lot.** Political science stayed at about 1.5 to 2.4 authors per article;
  pharmacology and public health peaked at about 12 and 11.5 in 2021.
- **Higher-SJR journals publish bigger teams and longer papers.** In 2020 and 2021, articles in
  the High SJR tier averaged about 11.7 authors against about 4 to 5.7 in the Low tier, and High
  tier articles were longer than Low tier ones in most years.

### Committed data

Computed from the CSVs in `data/`.

| Dataset | Rows | What it is |
|---|---|---|
| `data/raw/articles.csv` | 55,519 articles | Every article scraped from *International Journal of Molecular Sciences* (IJMS), 2015 to 2024 |
| `data/raw/authors.csv` | 287,005 | Unique (last name, first name) pairs from those articles |
| `data/raw/scimagojr_df.csv` | 29,165 sources | SCImago Journal Rank 2023 table |
| `data/processed/primary_df.csv` | 400 articles | 20 per year, 2015 to 2024, from IJMS and *IEEE Access* |
| `data/processed/author_df.csv` | 2,446 authors | Authors of those 400 articles, with ORCID (2,011 have one) and affiliation |
| `data/processed/journals_df.csv` | 2 journals | SJR, H index and subject areas for the two journals |

In the full IJMS scrape, articles moved the other way from the cross-field sample: mean length
rose from 14.2 pages (2016) to 17.4 (2024), and mean authors per article from 7.2 to 7.7.

| IJMS year | Articles | Mean pages | Mean authors |
|---|---|---|---|
| 2016 | 1,413 | 14.2 | 7.2 |
| 2018 | 2,639 | 16.0 | 7.3 |
| 2020 | 6,127 | 17.1 | 7.4 |
| 2022 | 11,109 | 16.8 | 7.7 |
| 2024 | 8,671 | 17.4 | 7.7 |

In the 400-article API sample, IEEE Access articles averaged 19.8 pages and 4.8 authors; IJMS
articles averaged 17.9 pages and 7.4 authors.

## Method

1. **Collection** (`src/scrape/`)
   - `Main Scraping File.py`: Selenium walks every IJMS volume and issue on
     [mdpi.com](https://www.mdpi.com/1422-0067) and records title, date, DOI, page count and
     author names.
   - `IJMS Page Scraping.py`: fills in missing page counts by opening each article's PDF.
   - `PubMed API Script.py`, `CrossRef API Testing.py`, `OpenAlex API Testing.py`: pull article
     and author metadata (ORCID, affiliation) from [PubMed E-utilities](https://www.ncbi.nlm.nih.gov/books/NBK25501/),
     [CrossRef](https://api.crossref.org) and [OpenAlex](https://openalex.org), use CrossRef to
     fill page counts, and join each journal to the
     [SCImago Journal Rank](https://www.scimagojr.com) table by ISSN.
2. **SJR tiers** (`src/models/`): K-Means (k=3) on SJR for journals inside 1.5 IQR, labelled
   Low, Medium and High by cluster centre; a 3-nearest-neighbour classifier assigns the outlier
   journals to those clusters. `src/features/SJR_IF to Primary_df.py` joins the tier onto each
   article.
3. **Plots** (`src/visualize/`): mean pages and mean authors per year, overall, by field and by
   SJR tier.

### Gender and ethnicity labels

These are estimated from names, not reported by the authors.

- **Gender** (`src/features/Gender Identification.py`): the first token of the first name is
  looked up with [gender-guesser](https://pypi.org/project/gender-guesser/). "male" and
  "mostly_male" map to male, "female" and "mostly_female" to female, and androgynous or unknown
  names to unknown.
- **Ethnicity** (`src/features/Ethinicity Identification.py`):
  [ethnicolr](https://github.com/appeler/ethnicolr)'s `pred_fl_reg_name`, a model trained on
  Florida voter registration data, predicts one of asian, hispanic, black or white from first
  and last name.

Both methods are imprecise for individuals and are biased by the data they were built from
(name lists and a single US state's voter rolls). They are only suitable for aggregate trends,
and the committed data files contain no inferred gender or ethnicity columns.

## Repository layout

```text
data/raw/          scraped IJMS articles and authors, SCImago 2023 table
data/processed/    400-article API sample, its authors, and journal metrics
notebooks/         initial-eda.pdf (charts from the exploratory analysis)
src/scrape/        web scraping and PubMed / CrossRef / OpenAlex collection
src/features/      SJR cleanup and join, gender and ethnicity estimation
src/models/        K-Means + KNN journal tiers
src/visualize/     pages and authors per year plots
```

## Running the scripts

These are standalone research scripts, not a package. Each one reads and writes CSV files in
the current working directory, so run it from the folder that holds its input.

```bash
git clone https://github.com/grffn9/metascience-research.git
cd metascience-research
python -m venv .venv
source .venv/bin/activate         # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env              # PUBMED_API_KEY, OPENALEX_MAILTO

# Example: plot mean pages per year for the processed sample
cd data/processed
python "../../src/visualize/Number of Pages by Year.py"
```

Notes:

- The API scripts read `scimagojr_df.csv` and write `primary_df.csv`, `author_df.csv` and
  `journals_df.csv`, so run them from `data/raw` and move the outputs into `data/processed`.
  They read `.env` from the repo root.
- The "by SJR IF" plots need the `SJR IF` column added by `SJR_IF to Primary_df.py`, which needs
  the `SJR_Category` column written by the K-Means script. The "by Field" plots need a `term`
  column that none of the committed files have.
- The K-Means step needs at least three journals, so it does not run on the two-journal
  `journals_df.csv` committed here.
- The Selenium scrapers need Google Chrome.

## Data sources

Article metadata comes from MDPI, PubMed, CrossRef and OpenAlex, and journal metrics from
SCImago. The data files remain under those sources' terms; the MIT license covers the code.

## License

[MIT](LICENSE)
