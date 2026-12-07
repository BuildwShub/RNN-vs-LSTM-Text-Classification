# RNN vs LSTM for Text Classification

How much do LSTM gates actually buy over a plain recurrent layer, under identical settings?

## Results

| Test accuracy | SimpleRNN | LSTM |
|:--|:--|:--|
| IMDB sentiment (2 classes, 5,000 reviews) | 76.2% | **80.2%** |
| Reuters topics (8 classes, 1,814 articles) | 57.7% | **75.5%** |

## Approach

- Same embedding, dropout, optimiser and early stopping for both models, so only the recurrent layer differs.
- Per-class reports, confusion matrices and inspection of the most confident mistakes.

## Outputs

**IMDB training history**

![IMDB training history](images/01-imdb-training-history.png)

**IMDB confusion matrices**

![IMDB confusion matrices](images/02-imdb-confusion-matrices.png)

**Reuters accuracy curves**

![Reuters accuracy curves](images/03-reuters-accuracy-curves.png)

**Reuters confusion matrices**

![Reuters confusion matrices](images/04-reuters-confusion-matrices.png)

## What I learned and limits

- The LSTM gain is far larger on the longer-tailed Reuters task.
- Rare Reuters topics still have very low recall: class imbalance is the next thing to fix.

## Run it

Data: Keras built-in IMDB and Reuters datasets (downloaded automatically).

```bash
pip install -r requirements.txt
jupyter notebook
```

Notebooks: [`imdb_sentiment_rnn_lstm.ipynb`](imdb_sentiment_rnn_lstm.ipynb), [`reuters_topics_rnn_lstm.ipynb`](reuters_topics_rnn_lstm.ipynb)

---

Built by [Shubham Kanauji](https://github.com/BuildwShub) during the Executive PG Programme in Data Science & AI. [Portfolio](https://shubham-kanauji-pm.vercel.app)
