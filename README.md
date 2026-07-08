# FAQ Chatbot (TF-IDF + Cosine Similarity)

A simple rule-based FAQ chatbot that matches a user's question to the most similar question in a predefined FAQ dataset using **TF-IDF** vectorization and **cosine similarity**, then returns the corresponding answer.

## How It Works

1. **Load Data** — reads FAQ pairs (question/answer) from a CSV file.
2. **Inspect Data** — previews the data, checks column types, and looks for missing values.
3. **Preprocess Text** — lowercases text and strips punctuation from the `question` and `answer` columns to normalize them for matching.
4. **Feature Extraction (TF-IDF)** — converts the preprocessed questions into numerical TF-IDF vectors so they can be compared mathematically.
5. **Similarity Matching** — for a new user query, computes cosine similarity between the query's TF-IDF vector and every FAQ question's vector, then picks the best match.
   - If the best match's similarity score is below `0.2`, the chatbot responds that no relevant FAQ was found instead of returning a poor match.
6. **Interactive Chat Loop** — a console-style loop where you can type questions and get answers until you type `quit`.

## Requirements

- Python 3
- Jupyter Notebook, JupyterLab, or Google Colab
- Packages:
  - `pandas`
  - `scikit-learn` (`sklearn.feature_extraction.text.TfidfVectorizer`, `sklearn.metrics.pairwise.cosine_similarity`)
  - `re` (standard library)

## Data

- The notebook expects a CSV file at **`/content/faqs.csv`** (this path is Colab-specific — adjust it to your local path if running elsewhere, e.g. `./faqs.csv`).
- The CSV must contain at least two columns:
  - `question` — the FAQ question text
  - `answer` — the corresponding answer text

## How to Use

1. Place your `faqs.csv` file where the notebook expects it (update the path in the first code cell if needed).
2. Open `Task_2_ipynb.ipynb` in Jupyter or Colab.
3. Run the cells **in order, from top to bottom**:
   1. Load and inspect the FAQ data.
   2. Preprocess the `question` and `answer` text.
   3. Build the TF-IDF matrix from the processed questions.
   4. Define the `get_most_similar_faq` matching function (includes an example query).
   5. Run the interactive chat loop.
4. In the chat loop, type a question and press Enter to get the chatbot's best-matching answer along with a similarity score. Type `quit` to exit.

## Notes

- The similarity threshold (`0.2`) is adjustable in the `get_most_similar_faq` function — lower it to make the bot more lenient in matching, or raise it to make it stricter.
- Since this uses TF-IDF (a bag-of-words technique), it matches based on shared vocabulary rather than deeper semantic meaning — phrasing very differently from any FAQ entry may not match well.
- The interactive loop uses Python's built-in `input()`, so it works in a standard notebook cell but will run indefinitely until `quit` is typed.

## License

For educational/demo purposes.
