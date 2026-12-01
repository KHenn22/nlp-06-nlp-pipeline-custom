# ATC Abstract Analysis: Abbreviation Standardization

**Author:** Kevin Hennelly

**Course:** Web Mining and Applied NLP, Project 06

**Date:** December 2026

## Overview

This project examines how standardizing abbreviations changes the vocabulary
measurements of an air traffic control research abstract. It adapts Denise Case's
Extract, Validate, Transform, Analyze, Load (EVTAL) pipeline.

The main question is: **How does abbreviation standardization change token
frequencies, token counts, type-token ratio, and average token length?**

The custom pipeline processes the same abstract twice: once using baseline
cleaning and once with additional abbreviation standardization rules. It saves
separate CSVs and visualizations for each version, plus a combined comparison CSV.

## Data

The source is the arXiv abstract page for
[Data-driven prediction of Air Traffic Controllers reactions to resolving conflicts](https://arxiv.org/abs/2205.09539)
by Alevizos Bastas and George A. Vouros.

The analysis uses one abstract and its bibliographic metadata. It does not
analyze the full paper, aircraft trajectories, or operational ATC records.
The saved abstract contains 148 words before cleaning, measured by splitting
the raw text on whitespace.

The source HTML is preserved in `data/raw/d3_hennelly_raw.html`.

## Methods

### Pipeline Stages

| Stage | Implementation |
| --- | --- |
| Extract | Requests retrieves the arXiv page and saves the raw HTML. |
| Validate | BeautifulSoup parses the HTML and checks the expected structure. |
| Transform | Extract metadata and abstract text, clean and tokenize the text, and calculate vocabulary measurements. |
| Analyze | Count token frequencies and create a top-20 token chart and word cloud for each version. |
| Load | Save separate result CSVs and a combined CSV containing both versions. |

Python orchestrates the pipeline. spaCy's `en_core_web_sm` model supports text
processing, Pandas organizes the results, and Matplotlib and WordCloud create
the visualizations.

### Baseline and Standardized Versions

Both versions lowercase the text and remove spaCy stopwords, punctuation tokens,
and whitespace tokens. Neither version applies stemming or lemmatization.

The standardized version also applies these replacements before tokenization:

| Full term and abbreviation | Shared label |
| --- | --- |
| Air Traffic Controller(s); ATCO(s) | `air_traffic_controller` |
| Deep learning; DL | `deep_learning` |
| Conflict detection and resolution; CD&R | `conflict_detection_resolution` |

Underscores keep each replacement together as one token. Only the
standardization setting changes between the two versions.

### Measurements

- **Token count:** number of tokens remaining after cleaning.
- **Unique token count:** number of distinct cleaned tokens.
- **Type-token ratio:** unique token count divided by total token count.
- **Average token length:** total characters in the cleaned tokens divided by
  token count, including underscores in standardized labels.
- **Token frequencies:** occurrence counts used in the top-token charts.

## Results

The combined CSV contains these results:

| Measurement | Baseline | Standardized |
| --- | ---: | ---: |
| Cleaned token count | 88 | 83 |
| Unique token count | 62 | 59 |
| Type-token ratio | 0.7045 | 0.7108 |
| Average token length, characters | 6.8182 | 9.2289 |

### Baseline Token Frequencies

![Top 20 tokens in the baseline ATC abstract.](images/d3_baseline_top_tokens.png)

The baseline keeps abbreviated and expanded forms separate. For example,
`atco` appears five times, while `air`, `traffic`, and `controllers` also
appear as separate tokens.

### Standardized Token Frequencies

![Top 20 tokens in the standardized ATC abstract.](images/d3_standardized_top_tokens.png)

After standardization, `air_traffic_controller` appears six times,
`deep_learning` appears three times, and `conflict_detection_resolution`
appears three times.

### Word Clouds

![Word cloud of the baseline ATC abstract.](images/d3_baseline_wordcloud.png)

![Word cloud of the standardized ATC abstract.](images/d3_standardized_wordcloud.png)

The word clouds provide an overview of the vocabulary in each version.
The bar charts and CSV measurements provide more precise evidence for comparison.

## Interpretation

Standardization reduced the cleaned token count by five and the unique token
count by three. Multiword terms became single labels, and abbreviated and
expanded forms were grouped together.

Type-token ratio increased slightly, from 0.7045 to 0.7108, because total token
count decreased proportionally more than unique token count. This does not
establish that the abstract became more complex or informative.

Average token length increased from 6.8182 to 9.2289 characters. A short acronym
or several words became one longer label, with underscores counted as characters.

These results demonstrate how preprocessing choices affect descriptive text
statistics. This project does not train a prediction model or test whether
standardization improves predictive accuracy.

## D2: Average Token Length Experiment

Before the D3 comparison, I added `average_token_length` to a separate copy of
the Transform stage. D2 uses the instructor's example abstract,
[Agents of Chaos](https://arxiv.org/abs/2602.20021).

I expected a relatively high average because the abstract contains technical
terms, while the existing counts and frequencies would remain unchanged.

The saved D2 result contains:

| Measurement | D2 result |
| --- | ---: |
| Cleaned token count | 130 |
| Unique token count | 118 |
| Type-token ratio | 0.9077 |
| Average token length, characters | 7.9769 |

The added measurement describes existing cleaned tokens without changing them.
D3 reuses that measurement to examine the effect of abbreviation standardization.

D2 and D3 use different abstracts, so their values are not a controlled
comparison of preprocessing methods.

## Limitations and Next Steps

- The D3 comparison uses one short abstract. Its results do not establish
  how the rules would perform across a larger collection of ATC documents.
- The three rules are specific to this vocabulary. Abbreviations can have
  different meanings in other contexts.
- An expanded term followed by its acronym produces two occurrences of the
  shared label. These are literal text matches rather than independent
  concept references.
- Standardized labels affect token boundaries and character counts.
- A live rerun depends on access to arXiv and the expected HTML structure.
  The repository includes saved source data and results for inspection.

A useful next step would be to apply the comparison to several ATC abstracts,
inspect ambiguous abbreviations, and examine whether retaining both an
expanded term and its acronym inflates concept frequencies.

## Run and Review the Project

Install Git and uv using the
[Professional Python Workflow Guide](https://denisecase.github.io/pro-analytics-02/).

The repository uses Python 3.14. Its dependencies, including the spaCy model,
are declared in `pyproject.toml`.

Run these commands in PowerShell:

```powershell
git clone https://github.com/KHenn22/nlp-06-nlp-pipeline-custom.git
cd nlp-06-nlp-pipeline-custom
uv python install
uv sync --frozen
uv run python -m nlp.pipeline_web_html_d3_hennelly
```

If you already cloned or forked the project, open that copy and run the last
three commands from its root folder, where `pyproject.toml` is located.

A successful run ends with `Pipeline executed successfully!`.

Inspect the combined results with:

```powershell
Import-Csv .\data\processed\d3_hennelly_processed.csv |
    Format-Table preprocessing, token_count, unique_token_count, type_token_ratio, average_token_length -AutoSize
```

The combined CSV should contain two rows, labeled `baseline` and `standardized`.
Compare their measurements with the results table above.

### Output Files

| Path | Contents |
| --- | --- |
| `data/raw/d3_hennelly_raw.html` | Retrieved source HTML |
| `data/processed/d3_hennelly_baseline.csv` | One baseline result row |
| `data/processed/d3_hennelly_standardized.csv` | One standardized result row |
| `data/processed/d3_hennelly_processed.csv` | Both result rows for comparison |
| `data/processed/d3_hennelly_baseline/` | Baseline frequency chart and word cloud |
| `data/processed/d3_hennelly_standardized/` | Standardized frequency chart and word cloud |
| `docs/images/d3_*.png` | Chart copies displayed in this report |

Chart copies in `docs/images/` are updated separately after a rerun. The
[README](https://github.com/KHenn22/nlp-06-nlp-pipeline-custom/blob/main/README.md)
provides the copy commands and full development workflow.

### Preview the Documentation

```powershell
uv run python -m zensical build
uv run python -m zensical serve --open
```

Press `Ctrl+C` to stop the preview.

## Project Links

- [GitHub repository](https://github.com/KHenn22/nlp-06-nlp-pipeline-custom)
- [README and setup instructions](https://github.com/KHenn22/nlp-06-nlp-pipeline-custom/blob/main/README.md)
- [D3 comparison pipeline](https://github.com/KHenn22/nlp-06-nlp-pipeline-custom/blob/main/src/nlp/pipeline_web_html_d3_hennelly.py)
- [D3 configuration](https://github.com/KHenn22/nlp-06-nlp-pipeline-custom/blob/main/src/nlp/config_d3_hennelly.py)
- [D3 Transform stage](https://github.com/KHenn22/nlp-06-nlp-pipeline-custom/blob/main/src/nlp/stage03_transform_d3_hennelly.py)
- [D3 Analyze stage](https://github.com/KHenn22/nlp-06-nlp-pipeline-custom/blob/main/src/nlp/stage04_analyze_d3_hennelly.py)
- [Combined comparison CSV](https://github.com/KHenn22/nlp-06-nlp-pipeline-custom/blob/main/data/processed/d3_hennelly_processed.csv)
- [GitHub Actions](https://github.com/KHenn22/nlp-06-nlp-pipeline-custom/actions)
- [Original pipeline adapted from Denise Case](https://github.com/denisecase/nlp-06-nlp-pipeline)

## Documentation Resources

- [Project Instructions](project-instructions.md)
- [Glossary](glossary.md)
- [NLP Evolution](nlp-evolution.md)
- [Professional Python Workflow Guide](https://denisecase.github.io/pro-analytics-02/)
