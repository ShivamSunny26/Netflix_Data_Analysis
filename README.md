# Netflix Titles — Exploratory Data Analysis

An exploratory data analysis project using Python, Pandas, Matplotlib, Seaborn, and the Netflix Titles catalog dataset.

The notebook focuses on data quality, reproducible cleaning, and clear analysis of catalog metadata. It distinguishes Movie runtimes from TV Show season counts and documents how multi-valued fields affect category counts.

## Project goals

- Inspect and validate a real-world CSV dataset.
- Handle missing, inconsistent, and misplaced values safely.
- Analyze the distribution of Movies and TV Shows.
- Explore catalog additions by year, country associations, genres, content ratings, movie runtimes, and TV Show seasons.
- Present results with readable visualizations and clear metric definitions.

## Dataset

- File: `netflix_titles.csv`
- Source: Netflix Titles dataset commonly distributed through Kaggle.
- Expected shape in the included snapshot: 8,807 rows and 12 columns.
- Fields include title ID, type, title, director, cast, country, date added, release year, rating, duration, genres, and description.

This is catalog metadata. It does **not** contain viewership, revenue, subscriber behavior, user review scores, or popularity metrics. Therefore, the notebook does not make claims about the most-watched or highest-revenue titles.

## Data cleaning and validation

The notebook:

1. Normalizes column names and trims whitespace in text fields.
2. Checks required columns, valid content types, duplicate rows, and unique `show_id` values.
3. Parses `date_added` as a datetime and derives `year_added`.
4. Detects complete runtime values incorrectly stored in `rating`, moves them to `duration`, and refuses to overwrite an existing duration.
5. Parses duration into separate numeric and unit columns.
6. Keeps Movie runtimes in minutes and TV Show durations in seasons; it never calculates a combined statistic across these incompatible units.
7. Preserves missing source values. Placeholders such as `Unrated` are applied only for the relevant visualization.

## Analysis included

- Catalog composition: Movies vs TV Shows.
- Titles added by year, based on `date_added`.
- Top countries by title-country associations.
- Movie runtime distribution in minutes.
- TV Shows by number of seasons.
- Most common genres by title-genre associations.
- Content rating distribution.

### Important interpretation notes

- `release_year` is the original release year; `date_added` is when a title entered the Netflix catalog. They answer different questions.
- A title can list multiple countries and genres. Those charts count title-country or title-genre associations, so category totals can exceed the number of unique titles.
- Missing country values are excluded from country rankings rather than presented as a country named “Unknown”.
- Rows with missing or invalid `date_added` are excluded from the year-added chart and explicitly counted.
- Movie minutes and TV seasons are different units and are summarized separately.

## Repository structure

```
Netflix_Data_Analysis/
├── netflix.ipynb
├── netflix_titles.csv
├── requirements.txt
├── LICENSE
└── README.md
```

## Run locally

Use Python 3.10 or newer.

```bash
git clone https://github.com/ShivamSunny26/Netflix_Data_Analysis.git
cd Netflix_Data_Analysis
python -m venv .venv
```

Activate the virtual environment:

**Windows**
```bash
.venv\\Scripts\\activate
```

**macOS / Linux**
```bash
source .venv/bin/activate
```

Install dependencies and launch Jupyter:

```bash
python -m pip install -r requirements.txt
jupyter notebook netflix.ipynb
```

Run the notebook from the repository root so it can find `netflix_titles.csv`. The notebook includes a clear error message if the dataset is missing or required columns are absent.

## Tools

- Python
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook

## Limitations

The dataset is a snapshot of catalog metadata and may not represent the current Netflix catalog. Country and genre fields are multi-valued, and missing metadata can affect category comparisons. Findings should be interpreted as descriptive catalog analysis, not causal conclusions or measures of audience engagement.

## Contact

**Shivam Kumar**  
[LinkedIn](https://www.linkedin.com/in/shivamkumar2607/)
