# ELEVATE-AIML-Task-3: Movie Review Sentiment Analysis

Deep learning and Transformer models for movie review sentiment classification, compared against the Task 2 baseline on the same 2,000-review test split.

## Saved Models
Large model files are hosted outside GitHub on Google Drive:
- Folder: https://drive.google.com/drive/folders/1gYMLrLJ6exQP3gAuOYJppox3ZZZipfXH
  - `distilbert_sentiment_model.zip` (fine-tuned `distilbert-base-uncased` + tokenizer)
  - `lstm_sentiment_model.keras` (Bidirectional LSTM)
  - `lstm_tokenizer.pkl`

## Model Comparison
| Model | Accuracy | F1-Score | Train Time (s) | Size (MB) | Pred Time (ms/review) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Task 2 (Best ML) | 0.0000 | 0.0000 | 0.0 | 0.00 | 0.000 |
| BiLSTM (Keras) | 0.8115 | 0.8153 | 20.1 | 30.52 | 0.668 |
| DistilBERT | 0.9045 | 0.9050 | 550.5 | 256.10 | 6.589 |

### Which model for a real product?
- **DistilBERT** is the best choice when accuracy and nuance matter most (0.9045 accuracy / 0.9050 F1).
- **Task 2 ML / BiLSTM** are better fits if you need ultra-low latency, small memory footprint, or CPU-only serving at high traffic.

## Training Curves
![LSTM Training Curves](lstm_training_curves.png)

## Error Analysis (10 Misclassified DistilBERT Reviews)
Total errors: **191 / 2000**.

1. **Review #3 (True: Positive, Pred: Negative)** — Plot-heavy setup with crime/war context that reads gloomy early on.
2. **Review #4 (True: Positive, Pred: Negative)** — Sarcastic/ironic praise ("worst movie I've ever seen, yet... best movie").
3. **Review #16 (True: Positive, Pred: Negative)** — Mixed/edgy descriptors ("bitchy perfection") in a campy horror summary.
4. **Review #18 (True: Positive, Pred: Negative)** — Starts with criticism and spoiler framing before any payoff.
5. **Review #19 (True: Negative, Pred: Positive)** — Qualifiers and nostalgia ("not really that much wrong", "if you like...") muddled polarity.
6. **Review #23 (True: Positive, Pred: Negative)** — Heavy focus on derivative/borrowed elements reads negatively.
7. **Review #34 (True: Negative, Pred: Positive)** — Warm opening setup followed by violent/tragic plot summary.
8. **Review #39 (True: Positive, Pred: Negative)** — Informal/typos and acknowledging "cheesy parts" pulled sentiment down.
9. **Review #50 (True: Positive, Pred: Negative)** — Mild, understated praise with low-key framing.
10. **Review #70 (True: Positive, Pred: Negative)** — Cult/meta commentary ("lost my mind", "Don't watch... expecting another Darko") confused stance.
