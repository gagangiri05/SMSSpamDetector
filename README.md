# SMS Spam Detector

A command-line SMS spam classifier written in pure Python. It uses a Naive Bayes-style word-count model trained on the 5,574-message SMS Spam Collection, and labels each message `spam` or `ham` (not spam).

- **No dependencies:** uses only the Python standard library.
- **Ready to run:** a trained model is included in the repository.
- **Easy to retrain:** one command rebuilds the model in a few seconds.

## Contents

- [Quick start](#quick-start)
- [Usage](#usage)
- [How it works](#how-it-works)
- [Performance](#performance)
- [Project structure](#project-structure)
- [Limitations](#limitations)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [Acknowledgements](#acknowledgements)

## Quick start

You need Python 3 and Git.

```bash
git clone https://github.com/gagangiri05/SMSSpamDetector.git
cd SMSSpamDetector
python3 main.py
```

Enter a message when prompted:

```text
Enter txt message:Congratulations! You have won a free prize. Call now to claim
Message is most likely:  spam
```

```text
Enter txt message:Hey, are we still meeting for lunch today?
Message is most likely:  ham
```

## Usage

Run all commands from the repository root, because the scripts load their data and model files by relative path.

### Classify a message

```bash
python3 main.py
```

### Use it from Python

```python
from train import predict

predict("Congratulations! You have won a free prize. Call now to claim")  # 'spam'
```

Import `predict` from `train`, not `main`: importing `main` starts the interactive prompt.

### Retrain the model

```bash
python3 train.py
```

This overwrites `probab.pickle` and `word_count.pickle`, then prints the number of correct predictions, the total, and the accuracy on the training data:

```text
(5456, 5574) 0.9788302834589164
```

To train on your own data, replace `SMSSpamCollection` with a UTF-8 file that has one message per line, with the label and text separated by a single tab:

```text
ham<TAB>Ok lar... Joking wif u oni...
spam<TAB>Free entry in 2 a wkly comp to win FA Cup final tkts
```

## How it works

1. **Preprocess:** remove punctuation, convert to lowercase, split on whitespace, and drop English stopwords.
2. **Train:** count how often each word appears in each class, and compute each class's share of the messages (its prior).
3. **Predict:** start from each class's prior, multiply by that class's count for every known word, and return the class with the highest score.

The scoring is a simplified form of multinomial Naive Bayes. It uses raw word counts instead of normalized word probabilities, and skips words a class has never seen instead of applying smoothing.

## Performance

| Evaluation | Accuracy | Spam precision | Spam recall |
| --- | --- | --- | --- |
| Training data (what `train.py` reports) | 97.9% | 98.8% | 85.3% |
| Held-out data (mean of five random 80/20 splits) | 97.3% | 97.3% | 82.5% |

The held-out row is the better guide to performance on new messages. It was measured separately; `train.py` does not create a test split.

The dataset is imbalanced (4,827 ham and 747 spam), so always answering `ham` would already score 86.6% accuracy. Precision and recall say more: the model rarely flags legitimate messages, but misses roughly one spam message in six.

## Project structure

```text
SMSSpamDetector/
├── main.py              # Interactive command-line classifier
├── train.py             # Preprocessing, training, prediction and accuracy check
├── SMSSpamCollection    # Labelled dataset (tab-separated)
├── stopwords-en.txt     # English stopword list
├── probab.pickle        # Trained model: class priors
└── word_count.pickle    # Trained model: word counts per class
```

## Limitations

- **English only:** the stopword list is English, and so is the training data.
- **Dated training data:** the dataset was published in 2011, so newer kinds of spam may be missed.
- **Long messages:** scores are multiplied directly, not summed as logarithms, so very long inputs can overflow and give unreliable results.
- **Pickle files:** the model is loaded with `pickle`, which can execute code. Only load model files you trust.

## Roadmap

- [ ] Use log probabilities with Laplace smoothing
- [ ] Add a train/test split and report precision and recall in `train.py`
- [ ] Add stemming or lemmatization
- [ ] Remove the duplicate `predict` function in `main.py` and load the model once
- [ ] Add automated tests

## Contributing

Issues and pull requests are welcome. For a code change:

1. Fork the repository and create a branch.
2. Make your change, then run `python3 train.py` to check its effect on accuracy.
3. Open a pull request that describes the change and gives the accuracy before and after.

## Acknowledgements

- **Dataset:** [SMS Spam Collection](https://archive.ics.uci.edu/ml/datasets/sms+spam+collection), UCI Machine Learning Repository, by Tiago A. Almeida and José María Gómez Hidalgo.
- **Stopwords:** [stopwords-iso/stopwords-en](https://github.com/stopwords-iso/stopwords-en).
