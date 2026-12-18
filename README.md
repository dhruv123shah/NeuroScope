<div align="center">

# 📊 NeuroScope

### Find out which customers might leave, and why

[![Live Demo](https://img.shields.io/badge/Live_Demo-Open_the_app-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://neuroscope-01.streamlit.app/)

![Python](https://img.shields.io/badge/Python-3.10_|_3.11_|_3.12-3776AB?style=flat-square&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![SHAP](https://img.shields.io/badge/SHAP-explainable_AI-00d4ff?style=flat-square)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-GPT--OSS_120B-F55036?style=flat-square)
![Tests](https://img.shields.io/badge/tests-87_passing-10b981?style=flat-square&logo=pytest&logoColor=white)
![Coverage](https://img.shields.io/badge/coverage-92%25-brightgreen?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)

</div>

---

## What is it?

When a customer cancels a subscription, the company loses money. This is called **churn**. Most companies have the data to spot it early, but it sits in spreadsheets, and machine learning results are hard to read for the people who actually talk to customers.

**NeuroScope** is a web app that takes a customer spreadsheet (CSV) and gives back four things:

| | What you get | How it works |
|---|---|---|
| 🔮 | **A churn risk score for every customer, with the reason** | 4 machine learning models are trained on the same data and the best one wins. SHAP charts show which factors pushed each prediction up or down |
| 🧩 | **Customer groups** | 3 clustering methods (K-Means, DBSCAN, Hierarchical) are compared, and the clearest grouping is shown as persona cards and a 3D chart |
| 🤖 | **A written plan to keep customers** | An LLM (via Groq) writes retention ideas using the real numbers from the models, so it doesn't make things up |
| 🔬 | **A "what if" tool** | Change one customer's details and watch their churn risk move live |

No data of your own? The app has a built-in sample of 1,500 customers, so you can try everything right away.

---

## How good are the models?

Tested on the built-in sample data (1,500 customers, about 31% churn, 80/20 split, fixed seed so you get the same numbers):

| Model | Accuracy | Precision | Recall | F1 | **AUC-ROC** |
|---|---|---|---|---|---|
| **Logistic Regression** ⭐ | 0.757 | 0.684 | 0.415 | 0.517 | **0.805** |
| Random Forest | 0.753 | 0.672 | 0.415 | 0.513 | 0.793 |
| Gradient Boosting | 0.753 | 0.656 | 0.447 | 0.532 | 0.787 |
| Extra Trees | 0.730 | 0.633 | 0.330 | 0.434 | 0.776 |

**Biggest churn drivers (from SHAP):** support calls in the last 3 months, how often the customer logs in, satisfaction score, how long they've been a customer, and days since their last purchase.

> **Being honest about the numbers:** this is synthetic (made-up but realistic) data, so these scores show the engineering, not real business results. Recall is about 0.42 at the default threshold, which means the model misses some customers who leave, so you would tune that before real use. The [Model Card](docs/MODEL_CARD.md) explains all the limits.

---

## Try it

**Online:** open the [live demo](https://neuroscope-01.streamlit.app/). If it's asleep, click the wake-up button and wait about 30 seconds.

**On your computer:**

```bash
git clone https://github.com/dhruv123shah/NeuroScope.git
cd NeuroScope
python -m venv .venv
.venv\Scripts\activate              # macOS / Linux: source .venv/bin/activate
pip install -r requirements.txt
streamlit run app.py                # opens http://localhost:8501
```

**AI insights (optional):** get a free key at [console.groq.com](https://console.groq.com/) and paste it in the AI page's sidebar, or set `GROQ_API_KEY`. Without a key, the AI page shows clearly labelled sample text and everything else still works.

**With Docker:**

```bash
docker compose up --build -d
```

---

## How it's built

```text
pages/        Streamlit screens: Overview, Churn Prediction, Segmentation, AI Insights
src/data/     Sample data generator, CSV loading and checks
src/models/   The 4 classifiers, 3 clustering methods, SHAP explanations
src/ai/       Groq LLM insights (streams text as it's written)
src/visualization/  Plotly chart builders
tests/        87 tests, including tests that open every page and click the buttons
```

A few things I'm proud of:

- **The pages only display things.** All the ML and AI logic lives in `src/`, so it can be tested without a browser.
- **It doesn't crash when something is missing.** No AI key means sample text, a bad CSV gives warnings and partial results, and if SHAP fails it falls back to simpler feature importance.
- **It handles different SHAP versions.** SHAP has changed its output format several times, and one function turns all of them into the same shape.
- **Every push is tested automatically.** GitHub Actions runs linting and all tests on Python 3.10, 3.11 and 3.12, and fails if coverage drops below 70% (it's at 92%).

Run the checks yourself:

```bash
pip install -r requirements-dev.txt        # the app plus the test tools
pytest                                     # all 87 tests
pytest --cov=src --cov-report=term-missing # with coverage
ruff check .                               # lint
```

---

## Tech stack

| Area | Tools |
|---|---|
| App | Streamlit, Plotly |
| Machine learning | scikit-learn (Logistic Regression, Random Forest, Gradient Boosting, Extra Trees, K-Means, DBSCAN, Agglomerative, PCA) |
| Explainability | SHAP |
| AI text | Groq API, `openai/gpt-oss-120b` |
| Data | pandas, NumPy |
| Quality | pytest, Streamlit AppTest, ruff, GitHub Actions, Docker |

---

## More documentation

| Document | What's in it |
|---|---|
| [Developer Playbook](docs/PLAYBOOK.md) | How the code fits together and how to extend it |
| [Model Card](docs/MODEL_CARD.md) | The data, the scores and the limits of the models |
| [Architecture Decisions](docs/ARCHITECTURE_DECISIONS.md) | 9 key design choices and why I made them |
| [Deployment Guide](docs/DEPLOYMENT.md) | Streamlit Cloud and Docker steps |
| [Build Log](docs/IMPLEMENTATION_CHRONICLE.md) | How the project was built, step by step |

---

## What I'd improve next

- Let users pick the decision threshold so the model catches more customers who leave
- Calibrate the probabilities so "70% risk" really means 70%
- Check that the model is fair across customer groups, once it's tested on real data
- Watch for data drift when connected to live data

---

## Author

**Dhruv Shah** · [GitHub](https://github.com/dhruv123shah) · [LinkedIn](https://www.linkedin.com/in/dhruv-shah-10ad/)

## License

MIT. See [LICENSE](LICENSE).
