# Why Do Emotion Models Trained on Tweets Fail on Song Lyrics?

Emotion classifiers trained on social media do worse on song lyrics, to which I measure that drop and diagnose why, with a blind hand-coded error analysis of the song lyrics.

Data

- Training: TweetEval emotion subset (Barbieri et al., 2020), mapped to three mood quadrants: happy (joy, optimism), angry/tense (anger), sad (sadness).
- Lyrics: MERGE Lyrics Complete (Louro et al., 2026), Russell quadrants Q1 to Q3, MERGE's official 40/30/30 split (779 train, 576 validation, 576 test).
  - Lyrics are copyrighted so they are not included. notebook 01 downloads them from the original source.

Models

- Baselines: B0 majority class; B1 TF-IDF + logistic regression on tweets; B2 the same on MERGE train lyrics.
- M1: roberta-base fine-tuned on tweets. M2: M1 reading songs in stanza chunks (max pooling).
- M3: M1 trained further on the 779 lyric songs. R-lyrics: roberta-base trained on lyrics only.
- Metric: macro-F1; confidence interval and p-value

This notebook table briefly describes the following

| Notebook | Stage          | Contains                                                           |
| -------- | -------------- | ------------------------------------------------------------------ |
| 01       | Data           | Downloads MERGE and TweetEval, quick inspection                    |
| 02       | Baselines      | B0, B1, B2                                                         |
| 03       | Model          | M1 (RoBERTa on tweets)                                             |
| 04       | Model          | M2 (chunked reading); picks the 120 songs to hand code             |
| 05       | Error analysis | What my hand coding process shows about M1's mistakes              |
| 06       | Model          | M3 and R-lyrics (training on lyrics)                               |
| 07       | Check          | Determine effectiveness on 100, 200, 400 songs samples            |
| 08       | Check          | Inspecting common words based on moods in both tweets and in songs |
| 09       | Test           | The one-time test run of every model                               |
