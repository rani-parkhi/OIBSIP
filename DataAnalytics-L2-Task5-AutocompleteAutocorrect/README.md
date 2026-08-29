# Level 2 Task 5 – Autocomplete and Autocorrect Data Analytics

## 📌 Project Overview

This project analyzes and demonstrates basic autocomplete and autocorrect techniques using Natural Language Processing (NLP).

A text corpus from Project Gutenberg was used to preprocess English text, build frequency-based n-gram models, and evaluate spelling correction performance.

## 🎯 Objectives

- Perform NLP preprocessing on a text corpus
- Build a frequency-based Bigram autocomplete model
- Build a Trigram autocomplete model for comparison
- Test autocomplete on 10 input words
- Generate the top 3 predictions for each input
- Implement edit-distance-based autocorrection using PySpellChecker
- Test autocorrection on 20 deliberately misspelled words
- Calculate accuracy, precision, and recall
- Compare Bigram and Trigram approaches
- Visualize frequent words and autocorrection results
- Discuss limitations compared with production keyboard systems

## 🛠️ Tech Stack

- Python
- Pandas
- NumPy
- NLTK
- PySpellChecker
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 📂 Project Structure

```text
DataAnalytics-L2-Task5-AutocompleteAutocorrect/
│
├── Autocomplete_Autocorrect_Analysis.ipynb
├── README.md
│
└── dataset/
    └── corpus.txt

🔄 NLP Preprocessing

The text corpus was processed using:

Lowercasing
Punctuation removal
Tokenization
Stopword removal
Removal of non-alphabetic tokens
Corpus Statistics
Original tokens: 135,819
Tokens after preprocessing: 59,322
⌨️ Autocomplete

A frequency-based Bigram model was implemented to predict the next word based on the previous word.

The model was tested on 10 input words and generated the top 3 predictions for each input.

A Trigram model was also implemented using the previous two words to provide additional context.

Example

For the input:

good

Top predictions included:

opinion
deal
spirits
✏️ Autocorrect

PySpellChecker was used for edit-distance-based spelling correction.

The system was evaluated using 20 deliberately misspelled words.

Result
Correctly corrected: 19
Incorrectly corrected: 1
Accuracy: 95%

The word adress was incorrectly corrected to dress instead of address, demonstrating a limitation of edit-distance-based correction.

📊 Performance Metrics
Autocomplete
Precision: 0.90
Recall: 0.90
Autocorrect
Precision: 0.95
Recall: 1.00
Accuracy: 95%

The precision and recall calculations are based on small evaluation sets and should therefore be interpreted as demonstration metrics rather than production-level benchmarks.

📈 Visualizations

The project includes:

Top 20 most frequent words bar chart
Autocorrect confusion matrix
Bigram vs Trigram prediction comparison
🔍 Algorithm Comparison
Bigram Model

Uses one previous word to predict the next word.

Advantages:

Simple
Fast
Easy to interpret

Limitations:

Limited context
Cannot understand complete sentence meaning
Struggles with unseen combinations
Trigram Model

Uses two previous words to predict the next word.

Advantages:

More contextual information
Can produce more relevant predictions

Limitations:

Requires more data
More sparse combinations
Still does not understand semantic meaning like modern language models
⚠️ Limitations Compared with Production Systems

Production systems such as Google Keyboard are considerably more advanced.

They can use:

Large-scale language models
Context-aware prediction
User personalization
Search and language statistics
Real-time learning
Multiple candidate ranking
More sophisticated spelling correction

The implementation in this project is a traditional NLP demonstration and is not intended to replicate a production keyboard system.

💡 Key Insights
Trigram models can provide more context than Bigram models because they consider two preceding words.
Frequently occurring words strongly influence predictions in frequency-based autocomplete.
The autocorrect system achieved 95% accuracy on the test set, but the incorrect adress → dress correction demonstrates that spelling correction can fail when several words are plausible.
✅ Conclusion

This project demonstrates how traditional NLP techniques can be used to develop basic autocomplete and autocorrect systems.

Frequency-based n-gram models provide an efficient and interpretable approach to word prediction, while edit-distance-based spelling correction can successfully handle many common spelling mistakes.

However, production-grade systems require much larger datasets, contextual language models, personalization, and more sophisticated evaluation techniques.