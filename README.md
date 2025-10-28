Drug Reviews EDA & Insights

Mining 161k real-world patient reviews to rank drugs by effectiveness & usefulness

🚀 Why this project matters (executive summary)

Problem: Patient-written reviews are noisy (slang, stopwords, punctuation, long rants) yet contain valuable signals about drug effectiveness and real-world outcomes across conditions (e.g., Birth Control, Depression).

What I built: A reproducible NLP + analytics pipeline over 161,297 reviews / 3,436 drugs / 884 conditions to:

Clean and normalize text at scale (punctuation, stop-words, digits).

Score sentiment (VADER) and engineer interpretable metrics:

Effective Score (eff_score): rating → scaled → binary effectiveness.

Usefulness: rating × usefulCount × eff_score to surface drugs that are both well-rated and broadly helpful.

Reveal top drugs per condition, trends, and gaps with rich visuals and interactive widgets.

Business value: Provides a prioritized short-list of drugs by condition for stakeholders (clinicians, product, pharmaco-vigilance teams) and a foundation for a future review-to-rating prediction model.

🧠 Key takeaways (results)

Ratings are right-skewed (strong mode at 10); usefulCount is long-tailed (few reviews help thousands).

899 missing conditions were handled (dropped/imputed), preserving dataset integrity.

Sentiment vs. rating shows weak practical correlation—lengthy/negative narratives can still lead to positive ratings, so I dropped sentiment for ranking but kept it for EDA.

Engineered Usefulness surfaced widely trusted drugs:

Depression: Zoloft (Sertraline) dominate usefulness (high rating × many helpful votes).

Birth Control: Levonorgestrel, Mirena lead usefulness.

Weight Loss: Phentermine, Adipex-P appear in top-usefulness lists.

Built condition-wise dashboards + interactive selectors to show Top/Bottom drugs efficiently.

🧱 Tech & skills demonstrated

Python, Pandas, NumPy, NLTK (VADER), Regex, Matplotlib/Seaborn, ipywidgets

Data cleaning & feature engineering (custom stop-word list, punctuation stripping, number filtering, tokenization)

Scalable EDA on a 160k+ row dataset

Reproducibility & clarity (deterministic pipeline, clear run steps)

Communicating insights for non-technical stakeholders (effective/usefulness metrics)

🗂️ Repository structure
.
├── data/
│   └── drug.csv                # source dataset (not committed if large)
├── notebooks/
│   └── 01_eda_pipeline.ipynb   # full, ordered analysis
├── src/
│   ├── preprocess.py           # cleaning & normalization utilities
│   ├── sentiment.py            # optional VADER scoring
│   ├── features.py             # eff_score & usefulness engineering
│   └── viz.py                  # plotting helpers (dist, bars, condition views)
├── images/
│   ├── distribution.png
│   ├── rating_vs_usefulness.png
│   └── conditions_effective.png
├── requirements.txt
└── README.md

🔧 Quickstart (run locally)

Works on Python 3.9+.

Clone & create env

git clone <your-repo-url>
cd <your-repo>
python -m venv .venv && source .venv/bin/activate    # (Windows) .venv\Scripts\activate


Install deps

pip install -r requirements.txt
python -c "import nltk; nltk.download('vader_lexicon')"


Add data

Place drug.csv in data/ (columns: uniqueID, drugName, condition, review, rating, date, usefulCount).

Run the notebook

jupyter lab  # or jupyter notebook
# open notebooks/01_eda_pipeline.ipynb and run all cells


Prefer scripts?

python -m src.preprocess --in data/drug.csv --out data/clean.parquet
python -m src.sentiment --in data/clean.parquet --out data/sentiment.parquet   # optional
python -m src.features --in data/clean.parquet --out data/feats.parquet
python -m src.viz --in data/feats.parquet --out images/

📐 Methodology (what I did)
1) Data audit

Shape: (161,297 × 7)

Unique drugs: 3,436; conditions: 884

Date span: Apr-2008 → Sep-2017

Missingness: condition (899); others complete

2) Cleaning & normalization

Removed punctuation, standardized case, filtered digits.

Custom stop-words (added contractions like i'm → im).

Tokenize → detokenize to normalized text for optional NLP tasks.

3) Sentiment (EDA only)

VADER compound scores per review; summarized per rating.

Decision: weak alignment with explicit ratings → drop from ranking, keep for context.

4) Feature engineering

Effective Score (eff_score)

Scale rating to 5-point, round, then binarize (0–2 → 0 ineffective, 3–5 → 1 effective).

Usefulness metric (usefulness)

rating × usefulCount × eff_score

Rewards drugs that are effective and widely validated by the community.

5) Analytics & visualization

Distributions for rating and usefulCount (skew/long tail).

Condition vs Effective Drugs (stacked/hue bar).

Top/Bottom drugs by condition (interactive @interact selector).

Top global drugs by usefulness.

📊 Example visuals

images/distribution.png — Rating & Useful Count distributions (skew + long tail).

images/rating_vs_usefulness.png — Average usefulness by rating.

images/conditions_effective.png — Conditions vs Effective Number of Drugs (grouped bars).

Replace with your actual filenames or re-save from the notebook:

In the plotting cell, add plt.savefig('images/distribution.png', dpi=200, bbox_inches='tight').

📦 Requirements
pandas
numpy
matplotlib
seaborn
nltk
ipywidgets
wordcloud   # optional
jupyter.
