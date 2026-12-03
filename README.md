# DATA100 Final Project: Movies and Awards

Data preprocessing and exploratory analysis combining TMDB movie metadata, IMDb ratings and title classifications, and Academy Awards records for releases from 1980 to 2016.

## Project files

- `movies_awards_preprocessing_revised.ipynb`: preprocessing, documented financial-data corrections, validation, data dictionary, and exploratory visualizations. Existing notebook outputs are included.
- `movies_preprocessed.csv`: the exported analysis dataset (4,744 movies and 35 columns), included so the results can be inspected without downloading the raw inputs or rerunning preprocessing.

## Running the notebook

Use Python with `pandas`, `numpy`, `matplotlib`, `seaborn`, and Jupyter installed. Open the notebook from the project root and run its cells in order.

Before rerunning, restore the following input files at these paths:

```text
data/raw/tmdb/movies_metadata.csv
data/raw/imdb/title.ratings.tsv
data/raw/imdb/title.basics.tsv
data/raw/oscars/full_data.csv
```

The notebook identifies these inputs as the Kaggle TMDB Movies Dataset (releases through mid-2017), IMDb Non-Commercial Datasets, and Academy Awards records. The Oscars file uses tab separators despite its `.csv` extension and must match the schema expected by the notebook. Use the original local snapshots to reproduce the saved results; replacing inputs with newer snapshots can change the results.

Raw datasets are excluded from Git to keep the repository manageable. In particular, the local `title.basics.tsv` file is approximately 1.1 GB. These files remain in the original local project folder. Notebook checkpoints, Python caches, virtual environments, and credentials are also ignored.

Running the notebook writes `movies_preprocessed.csv` in the project root.
