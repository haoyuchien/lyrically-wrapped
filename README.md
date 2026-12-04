# Lyrically Wrapped

Final project for DTU 02807 Computational Tools for Data Science.

We ask two questions:

1. Do Spotify playlists have a consistent **lyrical mood**?
2. Can lyrical mood improve **playlist recommendations**?


## Data

### Raw data (not in the repository)

Raw data is git-ignored. Download it and place it as follows:

```
data/raw/
├── spotify/                            # required for step 0
│   └── spotifydbdumpshare.sql          # Spotify playlist dump (MySQL, 10.7 GB)
├── wasabi/                             # required for step 0
│   └── json/
│       ├── song.json                   # WASABI 2.0 songs (13 GB)
│       └── emotion-tags.json           # Last.fm emotion tags (only for validating the scores)
└── lexicons/                           # required for step 1 & 4
    ├── NRC-VAD/unigrams-NRC-VAD-Lexicon-v2.1.txt
    └── NRC-EIL/NRC-Emotion-Intensity-Lexicon-v1.txt
```

| Source | Used for | Link to Download |
|---|---|---|
| Pplaylist2vec (Spotify playlist)) | playlists, tracks, artists | https://zenodo.org/records/5002584 |
| WASABI Lyric Corpus 2.0 | lyrics, genres, emotion tags | https://zenodo.org/records/5603369 |
| NRC VAD Lexicon v2.1 (NRC-VAD) | valence, arousal, dominance | https://saifmohammad.com/WebPages/nrc-vad.html |
| NRC Emotion Intensity Lexicon v1 (NRC-EIL) | eight emotion intensities | https://saifmohammad.com/WebPages/AffectIntensity.htm |

### Processed data (in the repository)

The tables in `data/processed/*.parquet` are stored with **Git LFS**, so steps 1–4 can run without the raw data. Steps 1 and 4 additionally need the lexicons from `data/raw/` (see below). After cloning, run:

```bash
git lfs install
git lfs pull
```

Without this, the parquet files are ~130-byte pointer files. Step 2 detects this and runs on fake data instead, with a warning.



## Pipeline

Run the notebooks in order from the repository root. Each one reads the previous notebooks' outputs from `data/processed/`. 

| Step | Notebook | What it does | Writes |
|---|---|---|---|
| 0 | `0_preprocessing.ipynb` | Streams the WASABI songs (English, with lyrics) and the Spotify SQL dump, cleans the lyrics, links Spotify tracks to WASABI songs (Spotify ID, then normalised title + artist) and computes playlist coverage | `tracks`, `songs`, `artists`, `track_artists`, `playlists`, `playlist_tracks`, `playlist_coverage` (+ intermediate `wasabi_songs`) |
| 1 | `1_emotion_scores.ipynb` | Scores every song's lyrics with NRC-VAD (valence, arousal, dominance) and the NRC Emotion Intensity Lexicon (8 emotions), with lemma fallback and clause-bounded negation, then validates the scores | `song_emotions` |
| 2 | `2_clustering_final.ipynb` | k-means on the mood features (own implementation and scikit-learn), chooses k with Davies–Bouldin and silhouette, and runs a permutation test of playlist mood consistency | `clusters`, `playlist_mood_profiles`, figures |
| 3 | `3_frequent_itemsets.ipynb` | Apriori and PCY for frequent song pairs, association rules, and the mood similarity of frequent vs random pairs | `mood_similarity.pdf` |
| 4 | `4_recommender_wrapped.ipynb` | Association-rule recommender with mood and cluster reranking (λ tuned on validation playlists, evaluated on test playlists), plus "wrapped" summary figures for example playlists | figures |

All steps select the same playlists: at least 10 tracks with lyrics, at least 50% of tracks with lyrics, and at most 500 tracks (264,024 playlists). Steps 2 and 4 use the same train/validation/test split (seed 42), and step 4 checks this when it runs.

## Setup

Install packages

```bash
pip install pandas numpy pyarrow scipy scikit-learn matplotlib nltk jupyter
python -c "import nltk; nltk.download('wordnet')"
```

## Runtime and memory

Measured on a 48 GB laptop:

| Step | Time | Peak memory |
|---|---|---|
| 0 preprocessing | ~12 min | ~20 GB |
| 1 emotion scores | ~3 min | a few GB |
| 2 clustering | ~5 min | a few GB |
| 3 frequent itemsets | ~4 min | ~13 GB |
| 4 recommender | ~7 min | ~15 GB |

Steps 3 and 4 count tens of millions of song pairs. Their thresholds (`MIN_SUPPORT` = 0.1% of playlists in step 3, 20 playlists in step 4) keep memory within these limits, so lowering them increases memory quickly.

## Repository layout

```
├── 0_preprocessing.ipynb 
├── 1_emotion_scores.ipynb
├── 2_clustering_final.ipynb
├── 3_frequent_itemsets.ipynb
├── 4_recommender_wrapped.ipynb
├── data/
│   ├── processed/      # parquet tables (Git LFS)
│   └── raw/            # downloaded data (git-ignored)
└── figures/            # figures written by steps 2 to 4
```
