# Hotel Review Text Analysis

A text-mining project that analyses customer feedback for the **Britannia International Hotel Canary Wharf**. The project combines text preprocessing, semantic co-occurrence networks, centrality measures, BERTopic topic modelling, and weighted topic-score networks to identify the main drivers of positive and negative hotel reviews.

## Repository structure

```text
hotel-review-text-analysis/
├── hotel_review_text_analysis.ipynb
├── report.pdf
├── requirements.txt
├── README.md
└── data/
    └── README.md
```

## Main methods

- Text cleaning, stop-word removal, and lemmatisation
- Positive and negative review separation
- Semantic word co-occurrence networks with NetworkX
- Degree centrality and weighted degree analysis
- BERTopic using `all-MiniLM-L6-v2`
- Weighted bipartite topic-score network visualisation

## Dataset

The notebook expects the original file at:

```text
data/Hotel_Reviews.csv
```

The dataset is not included because the source CSV is approximately 228 MB, which is above GitHub's normal 100 MB file limit. Download the `Hotel_Reviews.csv` dataset from its original Kaggle source and place it inside the `data` folder.

## Installation

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m nltk.downloader wordnet omw-1.4
```

## Run the analysis

```bash
jupyter notebook hotel_review_text_analysis.ipynb
```

Run the notebook from the repository's root folder so the relative dataset path works correctly.

## Main findings

The analysis identifies room quality, staff service, location, cleanliness, comfort, facilities, internet access, and temperature control as important themes shaping customer satisfaction and dissatisfaction. Full methodology and results are available in `report.pdf`.

## Author

Zhaojun Yao  
MSc Data Science, University of Exeter
