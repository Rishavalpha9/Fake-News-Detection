## Fake News Detection (Machine Learning + Streamlit)

**Fake News Detection** is a machine learning project that trains a Logistic Regression classifier on a labeled news dataset to distinguish between **real** and **fake** news.  
The project exposes an interactive **Streamlit web app** where users can paste a news headline or short article and get a prediction.

---

### Features

- **End‑to‑end ML pipeline**: text preprocessing, TF‑IDF feature extraction, and Logistic Regression classification.
- **Interactive UI with Streamlit**: paste or type in news text and get an instant prediction.
- **Cached training**: model and vectorizer are trained once and cached for subsequent requests.
- **Clean preprocessing**: tokenization, stopword removal, and stemming using NLTK.

---

### Project Structure

- `app.py` – Streamlit application; trains and serves the fake news classifier.
- `Face News Prediction Model.ipynb` – notebook with the end‑to‑end model development workflow.
- `Fake News Detector.ipynb` – exploratory / prototype notebook for the detector.
- `Scam Detection.ipynb` – additional experimentation (e.g., scam / text classification).
- `requirements.txt` – Python dependencies for the project.
- `.gitignore` – ignores virtualenvs, checkpoints, OS files, and large data (e.g., `train.csv`).
- `LICENSE` – MIT license for open-source usage.

> **Note**: The training dataset (`train.csv`) is **not committed** to the repository.  
> You must download it separately and place it in the project root.

---

### Dataset

The project expects a Kaggle-style fake news dataset with at least the following columns:

- `id` – unique id for a news article
- `title` – title of the news article
- `author` – author name
- `text` – full article text (may be incomplete)
- `label` – `1` for fake news, `0` for real news

Download a fake news dataset (for example, “Fake News” from Kaggle) and save it as:

- `train.csv` in the project root (same folder as `app.py`).

---

### Installation

1. **Clone the repository**

   ```bash
   git clone <your-repo-url>.git
   cd Fake-News-Detection-main
   ```

2. **Create and activate a virtual environment (recommended)**

   ```bash
   python -m venv .venv
   source .venv/bin/activate  # on macOS / Linux
   # .venv\Scripts\activate   # on Windows
   ```

3. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

4. **Download NLTK resources (if prompted)**

   The app will automatically download the `stopwords` corpus on first run if it is missing.
   You can also download it manually in a Python shell:

   ```python
   import nltk
   nltk.download("stopwords")
   ```

5. **Place the dataset**

   - Download the fake news dataset as described above.
   - Save it as `train.csv` in the project root.

---

### Running the App (Local Development)

From the project root:

```bash
streamlit run app.py
```

This will start a local Streamlit server (typically at `http://localhost:8501`). Open the URL in your browser.

---

### Usage

1. Open the Streamlit app in your browser.
2. Paste a news headline or a short article into the text area.
3. Click **“Analyze”**.
4. The app displays whether the news is predicted to be:
   - **Real News** (green success message), or
   - **Fake News** (red warning message).

---

### Technologies Used

- **Python 3**
- **Streamlit** – interactive web UI.
- **Pandas** – data loading and manipulation.
- **NumPy** – numerical utilities.
- **Scikit-learn** – TF‑IDF vectorization and Logistic Regression model.
- **NLTK** – stopwords and stemming.

---

### Environment & Configuration

- Core settings (such as dataset path) are currently configured directly in `app.py` via `DATA_PATH = Path("train.csv")`.
- You can customize this by:
  - Changing `DATA_PATH` to point to your dataset.
  - Or reading from an environment variable (e.g., `os.getenv("FAKE_NEWS_DATASET")`).

No sensitive secrets (API keys, passwords) are used in this project.

---

### Deployment

You can deploy this Streamlit app using several options:

- **Streamlit Community Cloud**
  - Push the project to GitHub.
  - Connect the repository on Streamlit Cloud.
  - Configure a build step: `pip install -r requirements.txt`.
  - Ensure your dataset is available (e.g., uploaded as `train.csv` or fetched in your code).

- **Custom Server / Docker**
  - Build an image that installs `requirements.txt`.
  - Run `streamlit run app.py --server.port 8501 --server.address 0.0.0.0`.
  - Mount or copy `train.csv` into the container.

For production, make sure the dataset location and size are appropriate for your hosting platform.

---

### API Endpoints

This project is currently **UI-only** (Streamlit). There is no formal REST API exposed.  
If needed, you can refactor `predict_news` in `app.py` into a separate service and expose it via:

- **FastAPI / Flask** for an HTTP API.
- A background service consumed by the Streamlit app.

---

### Contributing

Contributions are welcome. Suggested improvements:

- Experiment with alternative models (e.g., Linear SVM, Random Forests, or transformers).
- Add unit tests for preprocessing and prediction logic.
- Expose a simple HTTP API in addition to the Streamlit UI.
- Add model evaluation and visualizations to the UI (e.g., accuracy, confusion matrix).

---

### License

This project is licensed under the **MIT License** – see the `LICENSE` file for details.

