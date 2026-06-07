# Text Preprocessing Toolkit

This repository contains a simple Python script for basic text preprocessing tasks, including normalization, stopword removal, tokenization, stemming, and lemmatization. It is designed for educational purposes and small-scale natural language processing (NLP) experiments.

## Features

- **Normalization**  
  - Convert text to lowercase  
  - Remove punctuation (`.,!?;:'\"()-[]{}`)  
  - Convert digits (`0`–`9`) to their word equivalents (e.g., `4` → `four`)  
  - Return a list of words

- **Stopword Removal**  
  - Remove common stopwords like *i, am, is, are, the, and, in, on, at, it, its, a, an, to, of, for*

- **Tokenization**  
  - Split a string into a list of words by whitespace

- **Simple Stemming**  
  - Remove suffixes: `ing`, `ed`, `ly`, `es`, `s` (only if the remaining word is longer than 2 characters)

- **Simple Lemmatization**  
  - Map a few irregular words to their base form using a hard‑coded dictionary

## Functions

| Function | Description |
|----------|-------------|
| `normalize(text)` | Returns a list of cleaned, lowercased words with digits replaced by words. |
| `remove_stopwords(words)` | Filters out stopwords from a list of words. |
| `tokenize(text)` | Splits text on whitespace and returns the list of tokens. |
| `simple_stem(word)` | Removes known suffixes (e.g., `"learning"` → `"learn"`). |
| `lemmatize(word)` | Looks up irregular words in a small dictionary (e.g., `"better"` → `"good"`). |

## Usage

Run the script directly to see example outputs:

```bash
python3 text_preprocessing.py
