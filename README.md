# Quora Duplicate Question Pair Detection

This project implements an end-to-end NLP pipeline to identify duplicate question pairs from the Quora Question Pairs dataset. The system determines whether two questions have the same underlying intent using advanced text preprocessing, feature engineering, and Machine Learning.

## 🚀 Project Overview
Platforms like Quora face the challenge of multiple users asking the same question in slightly different ways. This project solves that problem by building a binary classifier that predicts if a pair of questions are duplicates (`is_duplicate = 1`) or not (`is_duplicate = 0`).

## 🛠️ Data Preprocessing Pipeline
The notebook performs rigorous text cleaning to normalize the data before modeling:
- **Standardization**: Conversion to lowercase and whitespace stripping.
- **Symbol Replacement**: Converting symbols like `%`, `$`, `₹`, and `@` into text equivalents (e.g., "percent", "dollar").
- **Contraction Expansion**: Expanding English contractions (e.g., "I've" → "I have", "can't" → "can not").
- **HTML Removal**: Stripping HTML tags using `BeautifulSoup`.
- **Punctuation Removal**: Using regex to remove non-alphanumeric characters.

## 📊 Feature Engineering
To improve model accuracy, I engineered several custom features to capture the relationship between question pairs:
- **Basic Features**:
  - `q1_len`, `q2_len`: Character length of each question.
  - `q1_num_words`, `q2_num_words`: Number of words in each question.
- **Relational Features**:
  - `word_common`: Count of unique common words between the two questions.
  - `word_total`: Combined count of unique words in both questions.
  - `word_share`: The ratio of common words to total words.

## 🤖 Machine Learning Model
- **Algorithm**: Random Forest Classifier.
- **Vectorization**: Bag of Words (CountVectorizer) used to convert cleaned text into numerical format.
- **Optimization**: The model is trained on a sample of 30,000 question pairs to balance performance and computational efficiency.

## 📂 Project Structure
- `test.ipynb`: The primary Jupyter Notebook containing the data analysis and model building.
- `train.csv`: The raw dataset (ensure this is placed in your local directory).
