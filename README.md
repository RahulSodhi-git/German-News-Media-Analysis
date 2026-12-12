<p align="center"><img src="assets/animated-news-pipeline.svg" alt="Animated German climate-news NLP pipeline" width="100%"></p>

# German Climate-News Media Analysis

<p align="center"><strong>Comparing transformer NLP and LLM sentiment across German climate coverage.</strong></p>

<p align="center"><img alt="NLP" src="https://img.shields.io/badge/NLP-transformers-8A2BE2"> <img alt="German corpus" src="https://img.shields.io/badge/corpus-28k%20articles-1E90FF"> <img alt="Academic research" src="https://img.shields.io/badge/use-academic%20research-2E8B57"></p>

Sentiment analysis of **climate-change coverage in German news media**, comparing
classical **transformer NLP models** (BERT / RoBERTa) against a **large language
model** (GPT) on the same corpus of ~28,000 German news articles.

> Master's-thesis project: *Sentiment Analysis of Climate Change in German News
> Media using NLP and LLM models.* The goal is to measure how German outlets frame
> climate change and to evaluate where fine-tuned NLP pipelines and general-purpose
> LLMs agree, disagree, and where each is stronger.

---

## Pipeline

```
Scrape 6 German outlets ─► structured article corpus ─► NLP + LLM sentiment ─► evaluation
  (requests + BS4 + spaCy)      (10 CSV shards)          (BERT/RoBERTa vs GPT)
```

### 1. Data collection — the scrapers

Six notebooks scrape climate-related articles from major German news outlets:

| Notebook | Outlet |
|----------|--------|
| `ScrapperforSPIEGEL.ipynb` | Der Spiegel |
| `ScrapperforWELT.ipynb` | Die Welt |
| `ScrapperforFAZ.ipynb` | Frankfurter Allgemeine Zeitung |
| `ScrapperforSD.ipynb` | Süddeutsche Zeitung |
| `ScrapperforDIEZEIT.ipynb` | Die Zeit |
| `ScrapperforBZ.ipynb` | Berliner Zeitung |

Each uses **`requests` + `BeautifulSoup`** to fetch and parse articles by
climate keywords, and **spaCy** for named-entity recognition to extract the
**actors** mentioned. Output is written to the shared dataset schema below.

### 2. Corpus

`german_climate_news_dataset(1..10).csv` — ~28,000 articles across 10 shards,
with columns:

```
URL, Source, Language, Published_Date, Keyword_Matched, Article_Classification,
Headline, Intro, Content, Content_Length, Sentence_Count, Actors, Actor_Count, Author
```

### 3. Analysis — NLP vs LLM sentiment

`GermanClimateNewsAnalysis.ipynb` (a rendered read-only copy is in
`GermanCLimateNewsAnalysis.html`) runs sentiment classification over the corpus and
compares approaches:

- **Transformer NLP** — HuggingFace `transformers` sentiment pipelines
  (BERT / RoBERTa) and **sentence-transformers** embeddings for similarity.
- **LLM** — GPT via the **OpenAI** API for zero-/few-shot sentiment labelling.
- **Evaluation** — agreement between models, cosine-similarity checks, and
  per-outlet sentiment breakdowns (with matplotlib visualisations).

---

## Repository layout

```
Scrapperfor*.ipynb                     # 6 outlet-specific scrapers (BS4 + spaCy)
german_climate_news_dataset(1..10).csv # scraped corpus (~28k articles, ~150 MB)
GermanClimateNewsAnalysis.ipynb        # main NLP + LLM sentiment analysis
GermanCLimateNewsAnalysis.html         # rendered, read-only view of the analysis
```

---

## Getting started

```bash
pip install pandas numpy matplotlib scikit-learn tqdm \
            transformers sentence-transformers torch \
            openai requests beautifulsoup4 spacy
python -m spacy download de_core_news_sm    # German spaCy model for the scrapers
```

Provide your OpenAI key via the environment (never hard-code it):

```bash
export OPENAI_API_KEY=sk-...
```

Then:

```bash
jupyter notebook GermanClimateNewsAnalysis.ipynb   # main analysis
# or open any Scrapperfor*.ipynb to reproduce data collection
```

Prefer not to run anything? Open `GermanCLimateNewsAnalysis.html` to read the
full analysis with outputs.

---

## Notes

- Web scraping is subject to each outlet's Terms of Service and is sensitive to
  site markup changes — selectors may need updating over time. Collected for
  academic research.
- Article text remains the copyright of the respective publishers; the corpus is
  provided for research/reproducibility of this thesis.

---

## Tech stack

**Python** · **HuggingFace Transformers** (BERT / RoBERTa) ·
**sentence-transformers** · **OpenAI GPT** · **PyTorch** · **scikit-learn** ·
**spaCy** (German NER) · **BeautifulSoup / requests** · **pandas / matplotlib**
