# NLP Sentiment Analysis

A collection of methods for performing sentiment analysis on text data using Natural Language Processing (NLP) techniques.

## Overview

This project provides multiple approaches to sentiment analysis, ranging from rule-based methods to machine learning models. It is designed as a practical toolkit for classifying text into positive, negative, or neutral sentiments.

### Planned Methods

- **Lexicon-Based (Rule-Based)**: Uses sentiment dictionaries (e.g., VADER, TextBlob) to score text without training data.
- **Traditional Machine Learning**: Trains classifiers (e.g., Naive Bayes, Logistic Regression, SVM) on labeled text features such as TF-IDF or Bag-of-Words.
- **Deep Learning**: Leverages neural network architectures (e.g., LSTM, Transformer-based models) for context-aware sentiment classification.
- **Pre-trained Transformers**: Fine-tunes models like BERT or DistilBERT from Hugging Face for high-accuracy sentiment prediction.

## Project Structure

```
nlp_sentiment_analysis/
├── README.md            # Project documentation
├── requirements.txt     # Python dependencies (to be added)
├── data/                # Datasets for training and evaluation (to be added)
├── notebooks/           # Jupyter notebooks for exploration (to be added)
├── src/                 # Source code for sentiment analysis methods (to be added)
│   ├── preprocessing.py # Text cleaning and tokenization
│   ├── lexicon.py       # Lexicon-based sentiment analysis
│   ├── ml_models.py     # Traditional ML classifiers
│   └── deep_learning.py # Deep learning models
└── tests/               # Unit tests (to be added)
```

## Getting Started

### Prerequisites

- Python 3.8 or higher
- pip

### Installation

```bash
git clone https://github.com/gmorenomello/nlp_sentiment_analysis.git
cd nlp_sentiment_analysis
pip install -r requirements.txt
```

## Common Libraries Used

| Library | Purpose |
|---------|---------|
| NLTK | Tokenization, stopword removal, VADER sentiment |
| TextBlob | Simple rule-based sentiment scoring |
| scikit-learn | ML classifiers, TF-IDF vectorization, evaluation metrics |
| Hugging Face Transformers | Pre-trained transformer models (BERT, DistilBERT) |
| PyTorch / TensorFlow | Backend for deep learning models |
| pandas | Data manipulation and analysis |
| matplotlib / seaborn | Visualization of results |

## Usage Example

```python
# Lexicon-based approach using VADER
from nltk.sentiment.vader import SentimentIntensityAnalyzer

analyzer = SentimentIntensityAnalyzer()
scores = analyzer.polarity_scores("This movie was absolutely fantastic!")
print(scores)
# {'neg': 0.0, 'neu': 0.299, 'pos': 0.701, 'compound': 0.7184}
```

## Contributing

Contributions are welcome! Feel free to open an issue or submit a pull request with new sentiment analysis methods, bug fixes, or documentation improvements.

## License

This project is open source and available under the [MIT License](LICENSE).
