# Awesome LLM Benchmarks HU [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of NLP datasets for sentiment analysis, NER, and related tasks — with a focus on Hungarian and financial domain resources.

## Contents

- [Hungarian Sentiment Datasets](#hungarian-sentiment-datasets)
- [English Sentiment Datasets](#english-sentiment-datasets)
- [Multi-task Benchmarks (GLUE)](#multi-task-benchmarks-glue)
- [Financial Domain Datasets](#financial-domain-datasets)
- [NER & Information Extraction](#ner--information-extraction)

---

## Hungarian Sentiment Datasets

| Dataset | Type | Domain | Size | Labels |
|---------|------|--------|------|--------|
| [HuSST](https://huggingface.co/datasets/NYTK/HuSST) · [GitHub](https://github.com/nytud/HuSST) | Sentiment | Film reviews | 11.6k | Discrete (3) |
| [HuSent](https://rgai.hu/node/364) | Aspect-based sentiment | Product reviews (divany.hu) | ~17k sentences | Discrete (2) |
| [HungarianTwitterSentimentCorpus](https://opendata.hu/dataset/hungarian-twitter-sentiment-corpus) | Sentiment | Tweets | 4k | Discrete (5) |
| [OpinHuBank](https://rgai.hu/index.php?lang=hu&page=OpinHuBank) | Aspect-based sentiment | Blogs, news portals | ~10k | Discrete (3–5) |

---

## English Sentiment Datasets

| Dataset | Type | Domain | Size | Labels |
|---------|------|--------|------|--------|
| [SST – Stanford Sentiment Treebank](https://nlp.stanford.edu/sentiment/) | Sentiment (sentence/phrase) | Film reviews | 11k | Discrete (2 or 5) |
| [IMDb](https://huggingface.co/datasets/stanfordnlp/imdb) | Sentiment (document-level) | Film reviews | 50k | Discrete (2: pos/neg) |
| [Sentiment140](https://ieeexplore.ieee.org/document/6296356) | Sentiment | Tweets | 1.6M | Discrete (2) |
| [Yelp Review](https://www.yelp.com/dataset) | Sentiment | Restaurant reviews | 699k | Discrete (5) |
| [DynaSent](https://dynabench.org/tasks/sentiment) · [ACL](https://aclanthology.org/2021.acl-long.186/) | Sentiment | Product reviews (Yelp, Amazon, SST, IMDb) | 121,634 | Discrete (3) |
| [TweetEval](https://github.com/cardiffnlp/tweeteval) | Sentiment + emoji + hate speech | Twitter | ~60k–100k/task | Discrete (3) |

---

## Multi-task Benchmarks (GLUE)

[GLUE](https://gluebenchmark.com) is a multi-task benchmark with 9 subtasks. Relevant sub-datasets:

| Sub-dataset | Task | Domain | Size |
|-------------|------|--------|------|
| **SST-2** | Sentiment | Film reviews (Rotten Tomatoes) | 10,662 |
| **CoLA** | Grammaticality (binary) | English linguistic literature | 10,657 |
| **MRPC** | Semantic equivalence (sentence pairs) | Online news | 5,800 |
| **QQP** | Duplicate question detection | Quora | 400k |
| **STS-B** | Semantic textual similarity | News, captions, NLP tasks | 8.6k |
| **MNLI** | Natural Language Inference | 10 genres | 433k |
| **QNLI** | Inference | SQuAD-derived | — |
| **RTE** | Textual entailment | News, Wikipedia | — |
| **WNLI** | Pronoun inference | Winograd schemas | — |

---

## Financial Domain Datasets

| Dataset | Type | Domain | Size | Labels |
|---------|------|--------|------|--------|
| [Financial Phrasebank](https://huggingface.co/datasets/takala/financial_phrasebank) | Sentiment | Reuters financial news (2006–2013) | 5k | Discrete (3) |
| [FiQA-SA](https://sites.google.com/view/fiqa/) | Sentiment | Financial Q&A | 1,173 | Continuous ([-1, 1]) |
| [FOMC Communication](https://aclanthology.org/2023.acl-long.368/) | Hawkish/Dovish sentiment | FOMC minutes, press releases, speeches | 2,480 | Discrete (3) |

---

## NER & Information Extraction

| Dataset | Task | Domain | Size |
|---------|------|--------|------|
| FlareNER | NER | Financial reports (10-K filings) | 609 sentences |
| [KPI-EDGAR](https://arxiv.org/pdf/2210.09163) | NER, Relation Extraction, Entity Linking | Annual 10-K reports (SEC) | 81 reports, 1,335 sentences, 4,522 entities |

---

## Contributing

Contributions welcome! Please open a pull request or issue. Follow the existing table format and include: dataset name with link, task type, domain, and size.

## License

[![CC BY 4.0](https://licensebuttons.net/l/by/4.0/88x31.png)](https://creativecommons.org/licenses/by/4.0/)

This work is licensed under a [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).
