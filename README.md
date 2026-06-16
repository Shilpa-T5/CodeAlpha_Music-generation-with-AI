# Driftloom FAQ Chatbot

A retrieval-based FAQ chatbot for a fictional cloud-storage product
("Driftloom"). It preprocesses text, matches user questions to the closest
FAQ with TF-IDF + cosine similarity, and serves answers through both a
terminal and a small web chat UI.

## How it maps to the task

| Requirement | Where |
|---|---|
| Collect FAQs (Q&A pairs) | `faqs.json` &mdash; 30 Q&A pairs across 8 categories |
| Preprocess text with NLP techniques | `nlp_utils.py` &mdash; tokenize, lowercase, remove stopwords, stem |
| Match user question to best FAQ | `chatbot.py` &mdash; TF-IDF vectors + cosine similarity, plus a keyword layer for paraphrase/intent matching |
| Display the best-matching answer | `cli.py` (terminal) and `app.py` + `templates/index.html` (web chat) |
| Simple chat UI (optional) | `templates/index.html` / `static/style.css` &mdash; chat thread plus a live "match log" showing the matched question and a confidence meter |

## Why no NLTK/spaCy import

The brief mentions NLTK or spaCy. Both are great choices and `nlp_utils.py`
documents exactly how to swap them in (it's a 2-line change). This sandbox
has no internet access, and NLTK/spaCy need to download data the first time
(`punkt`, `stopwords`, or a language model), so this version implements the
same four preprocessing steps &mdash; tokenize, clean, remove stopwords, stem
&mdash; in plain Python so the project runs anywhere with zero setup. On your
own machine, run `pip install nltk` and follow the comment at the top of
`nlp_utils.py` to switch to NLTK's tokenizer/stopwords if you'd like.

## How matching works

1. Each FAQ has a `question`, an `answer`, and a short list of `keywords`
   (alternate phrasings, e.g. the refund FAQ also lists "money back").
2. `question + keywords` is preprocessed and fed into a
   `TfidfVectorizer(ngram_range=(1,2))`, so both single words and short
   phrases count.
3. A user's message goes through the same preprocessing, gets vectorized
   with the same vocabulary, and `cosine_similarity` ranks it against every
   FAQ.
4. The top score decides the response:
   - **high** (>= 0.45): answer the matched FAQ directly.
   - **medium** (0.18&ndash;0.45): answer, but also list 2 related questions
     in case the match wasn't quite right.
   - **low** (< 0.18): admit it isn't confident and show the top 3 related
     questions instead of guessing.

This threshold-and-fallback behavior is what keeps the bot honest on
phrasing it has never seen, rather than confidently returning the wrong
answer.

## Running it

```bash
pip install -r requirements.txt

# Terminal version
python3 cli.py

# Web version
python3 app.py
# then open http://localhost:5000
```

## Files

```
faqs.json          # the FAQ dataset (question, answer, category, keywords)
nlp_utils.py        # preprocessing: tokenize / clean / stopwords / stem
chatbot.py           # FAQChatbot class: TF-IDF + cosine similarity matching
app.py                # Flask server (web UI + JSON API)
cli.py                 # terminal chat loop
templates/index.html    # chat UI markup
static/style.css         # chat UI styling
requirements.txt
```

## Extending it

- **Add your own FAQs**: edit `faqs.json`. Each entry needs `id`, `category`,
  `question`, `answer`, and optionally `keywords` (a list of alternate
  phrasings that should also point to this answer).
- **Different domain**: swap `faqs.json` for your own product/topic and
  restart the app &mdash; nothing else needs to change.
- **Smarter matching**: for paraphrases that share no words at all (true
  semantic matching), swap the TF-IDF vectors in `chatbot.py` for sentence
  embeddings (e.g. `sentence-transformers`) and compare with cosine
  similarity the same way.
