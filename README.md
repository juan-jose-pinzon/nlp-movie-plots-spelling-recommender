# Movie Plot Analysis and Spelling Recommender with NLTK

Natural Language Processing project built with NLTK. It combines an exploratory text analysis of a large corpus of movie plot summaries with three spelling recommenders based on different string distance metrics.

> **Academic context:** This project was developed within the academic framework of the *Applied Text Mining in Python* course by the **University of Michigan**, offered through **Coursera**. The problem statement and dataset were provided by the course; the implementation and analysis in this repository are my own work.

## Overview

**Part 1: Text analysis of movie plot summaries**

- Tokenization and corpus size
- Vocabulary size, verb lemmatization, and lexical diversity
- Word frequency analysis (most frequent tokens, long and frequent words, longest token)
- Sentence segmentation and average sentence length
- Part-of-speech tagging and tag frequencies

**Part 2: Spelling recommender**

For each misspelled word, the recommender returns the word from the NLTK English word list that starts with the same letter and has the smallest distance to it. Three distance metrics are compared:

- Jaccard distance on character trigrams
- Jaccard distance on character 4-grams
- Edit distance with transpositions (Damerau-Levenshtein)

## Key Results

**Corpus statistics**

| Metric | Value |
|---|---|
| Total tokens | 374,714 |
| Unique tokens | 25,782 |
| Unique tokens after verb lemmatization | 21,648 |
| Lexical diversity | 0.0688 |
| Share of tokens equal to "love" / "Love" | 0.124% |
| Average tokens per sentence | 22.24 |
| Longest token | `live-for-today-for-tomorrow-we-die` (34 characters) |

**Most frequent parts of speech:** `NN` (51,468), `IN` (39,235), `NNP` (38,393), `DT` (34,489), `VBZ` (23,809).

**Spelling recommendations**

| Misspelled word | Trigram Jaccard | 4-gram Jaccard | Edit distance |
|---|---|---|---|
| `cormulent` | corpulent | cormus | corpulent |
| `incendenece` | indecence | incendiary | intendence |
| `validrate` | validate | valid | validate |

The three metrics often disagree: 4-grams are more sensitive to local character order and tend to favor words sharing a long prefix, while edit distance and trigram overlap favor words of similar length and composition.

## Repository Structure

```
nlp-movie-plots-spelling-recommender/
├── nlp_plots_spelling.ipynb   # Main notebook (analysis and recommenders)
├── plots.txt                  # Movie plot summaries corpus
├── requirements.txt           # Python dependencies
├── .gitignore
└── README.md
```

## Dataset

`plots.txt` contains plot summaries from the [CMU Movie Summary Corpus](http://www.cs.cmu.edu/~ark/personas/), one summary per line. The corpus is released under a [Creative Commons Attribution-ShareAlike 3.0 License](https://creativecommons.org/licenses/by-sa/3.0/us/legalcode) and is included here for reproducibility, with attribution to its creators.

The spelling recommenders use the English word list from `nltk.corpus.words`, which is downloaded automatically by the notebook.

## How to Reproduce

1. **Clone the repository**
   ```bash
   git clone https://github.com/juan-jose-pinzon/nlp-movie-plots-spelling-recommender.git
   cd nlp-movie-plots-spelling-recommender
   ```

2. **Create a virtual environment and install dependencies**
   ```bash
   python -m venv .venv
   source .venv/bin/activate      # On Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. **Check the dataset location.** `plots.txt` must be in the **same folder as the notebook** (the repository root). The notebook reads it with `open('plots.txt')`, so no `assets/` folder is needed.

4. **Launch the notebook**
   ```bash
   jupyter notebook nlp_plots_spelling.ipynb
   ```
   Run all cells (*Kernel > Restart & Run All*). The first cell downloads the required NLTK resources (tokenizer models, WordNet, POS tagger, and word list), so an internet connection is needed the first time. The full notebook runs in about 30 seconds.

## Tech Stack

Python, NLTK, pandas, NumPy, Jupyter.

## Acknowledgments

- University of Michigan and Coursera for the course framework and problem statement.
- The creators of the CMU Movie Summary Corpus (Bamman, O'Connor, and Smith, Carnegie Mellon University).
