# Awesome NLP Sentiment & Benchmark Datasets [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of NLP datasets for sentiment analysis, NER, and related tasks — with a focus on Hungarian and financial domain resources.

## Contents

- [Hungarian Sentiment Datasets](#hungarian-sentiment-datasets)
- [English Sentiment Datasets](#english-sentiment-datasets)
- [Multi-task Benchmarks](#multi-task-benchmarks)
- [Financial Domain Datasets](#financial-domain-datasets)
- [NER & Information Extraction](#ner--information-extraction)

---

## Hungarian Sentiment Datasets

| # | Dataset | Type | Domain | Size | Labels | Notes |
|---|---------|------|--------|------|--------|-------|
| 1 | [HuSST](https://huggingface.co/datasets/NYTK/HuSST) · [GitHub](https://github.com/nytud/HuSST) | Sentiment | Film reviews | 11.6k | Discrete (3) | Hungarian translation + re-annotation of SST; part of HuLU |
| 2 | [HuSent](https://rgai.hu/node/364) | Aspect-based sentiment | Product reviews | ~17k sentences | Discrete (2) | 154 review texts from divany.hu; annotated at clause and aspect level; 251k tokens |
| 3 | [HungarianTwitterSentimentCorpus](https://opendata.hu/dataset/hungarian-twitter-sentiment-corpus) | Sentiment | Tweets | 4k | Discrete (5) | Collected by Precognox; 5-point scale (1=very negative … 5=very positive) |
| 11 | [OpinHuBank](https://rgai.hu/index.php?lang=hu&page=OpinHuBank) | Aspect-based sentiment | Blogs, news portals | ~10k | Discrete (3 or 5) | Named entities as aspects; one sentence may appear multiple times due to multiple aspects |

---

## English Sentiment Datasets

| # | Dataset | Type | Domain | Size | Labels | Notes |
|---|---------|------|--------|------|--------|-------|
| 4 | [SST – Stanford Sentiment Treebank](https://nlp.stanford.edu/sentiment/) | Sentiment (sentence/phrase) | Film reviews | 11k | Discrete (2 or 5) | Multiple annotation schemes: binary and 5-class |
| 7 | [IMDb](https://huggingface.co/datasets/stanfordnlp/imdb) | Sentiment (document-level) | Film reviews | 50k | Discrete (2: pos/neg) | Balanced; widely benchmarked (BERT, ELMo, ULMFiT, RoBERTa, DistilBERT, Sentence-BERT) |
| 8 | [Sentiment140](https://ieeexplore.ieee.org/document/6296356) | Sentiment | Tweets | 1.6M | Discrete (2) | Automatically labelled via emoticons; noisy annotations |
| 9 | [Yelp Review](https://www.yelp.com/dataset) | Sentiment | Restaurant reviews | 699k | Discrete (5) | Large-scale consumer reviews |
| 13 | [DynaSent](https://dynabench.org/tasks/sentiment) · [ACL](https://aclanthology.org/2021.acl-long.186/) | Sentiment | Product reviews (Yelp, Amazon, SST, IMDb) | 121,634 | Discrete (3) | Adversarially collected via active-learning-style annotation rounds; authors generate adversarial examples after each round |
| 6 | [TweetEval](https://github.com/cardiffnlp/tweeteval) | Sentiment + emoji + hate | Twitter | ~60k–100k/task | Discrete (3) | Multi-task English Twitter benchmark: sentiment, irony, hate speech, emotion detection |

---

## Multi-task Benchmarks

### GLUE ([gluebenchmark.com](https://gluebenchmark.com))

Multi-task benchmark with 9 subtasks. Relevant sub-datasets:

| Sub-dataset | Task | Domain | Size | Notes |
|-------------|------|--------|------|-------|
| **SST-2** | Sentiment | Film reviews (Rotten Tomatoes) | 10,662 | Binary; part of GLUE |
| **CoLA** | Binary classification (grammaticality) | English linguistic literature | 10,657 | Linguistic acceptability; annotated from linguistic examples |
| **MRPC** | Sentence-pair classification | Online news | 5,800 | Human-annotated semantic equivalence |
| **QQP** | Sentence-pair classification | Quora | 400k | Duplicate question detection |
| **STS-B** | Sentence-pair similarity | News, captions, NLP tasks | 8.6k | Human-annotated 1–5 similarity scale |
| **MNLI** | Natural Language Inference | 10 genres | 433k | 3-way entailment: entails / contradicts / neutral |
| **QNLI** | Inference | SQuAD-derived | — | Reformulated Q&A as sentence-pair classification |
| **RTE** | Textual entailment | News, Wikipedia | — | Aggregated from RTE1–RTE5 challenges; binary |
| **WNLI** | Inference | Winograd schemas | — | Pronoun reference resolution reformulated as NLI |

---

## Financial Domain Datasets

| # | Dataset | Type | Domain | Size | Labels | Notes |
|---|---------|------|--------|------|--------|-------|
| 12 | [Financial Phrasebank](https://huggingface.co/datasets/takala/financial_phrasebank) | Sentiment | Reuters financial news (2006–2013) | 5k | Discrete (3) | English; widely used baseline for financial NLP |
| 15 | [FiQA-SA](https://sites.google.com/view/fiqa/) | Sentiment | Financial Q&A | 1,173 | Continuous ([-1, 1]) | Originally used in a hackathon-style competition; continuous labels intentional by organizers |
| 12 | [FOMC Communication](https://aclanthology.org/2023.acl-long.368/) | Hawkish/Dovish sentiment | FOMC minutes, press releases, speeches | 2,480 | Discrete (3) | English; monetary policy stance classification |

---

## NER & Information Extraction

| # | Dataset | Task | Domain | Size | Notes |
|---|---------|------|--------|------|-------|
| 16 | FlareNER | NER | Financial reports (10-K filings) | 609 sentences | English; extracted from SEC 10-K filings |
| 17 | [KPI-EDGAR](https://arxiv.org/pdf/2210.09163) | NER, Relation Extraction, Entity Linking | Annual 10-K reports (SEC) | 81 reports, 1,335 sentences, 4,522 entities | English; KPIs are not fixed — extracted by the model; Hungarian KPIs may differ |

---

## Contributing

Contributions welcome! Please open a pull request or issue. Follow the existing table format and include: dataset name with link, task type, domain, size, label scheme, and a brief note on limitations or special properties.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)
