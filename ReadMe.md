### Steps to Reproduce the Project

1. **Clone the repository** or download the project files.

2. **Navigate to the project directory:**

```bash
cd Spam-detection-main
```

3. **Create and activate a virtual environment:**

```bash
# Create the virtual environment
python -m venv env

# Activate on Windows (PowerShell/CMD)
env\Scripts\activate

# Activate on macOS / Linux
source env/bin/activate
```

4. **Install dependencies:**

```bash
pip install -r requirements.txt
```

5. **Run the web application (Flask):**

```bash
python app.py
```

The app serves a simple UI at `http://127.0.0.1:5000/` and exposes a JSON endpoint `/classify`.

6. **Quick command-line prediction:**

You can use the packaged model via the `sms_classifier` module. Example one-liner:

```bash
python -c "from sms_classifier import classify_sms; print(classify_sms('Your message here'))"
```

7. **About training:**

Pretrained model files are included (`RandomForest.joblib`, `NaiveBayes.joblib`, `tfidf_vectorizer.joblib`). There is no `src/train_model.py` in this repository. To retrain or explore training, see the notebook `sms-spam-or-ham.ipynb`.

8. **Deployment:**

This project is deployed at: https://tigist.pythonanywhere.com/

---

If you want, I can add a small `predict.py` CLI wrapper or a `Makefile` with these commands.
