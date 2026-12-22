# Processing Cineminds Video Corpus

This repository contains example notebooks for processing the Cineminds Video Corpus. The notebooks are designed to be run in a Jupyter Notebook environment and demonstrate various techniques for converting and analyzing the speech data from the corpus.

## 1. Context: the LaDaD project and this collaboration

This resource was produced as part of LaDaD (Language Data Across Disciplines), a one-year project (January–December 2026) co-funded through the swissuniversities Open Science II programme. LaDaD, coordinated by CLARIN-CH, aims to strengthen Open Research Data practices in Switzerland for everyone working with language data. It combines community building with training: it surveys current practices, identifies skill gaps, and develops open, reusable training materials covering the whole data life cycle. You can read more about the project at https://clarin-ch.ch/about/projects/ladad/.

## Setup

Run all commands from the project folder.

```bash
conda create -n ladad-cineminds python=3.13 -y
conda activate ladad-cineminds

uv pip install -r requirements.txt
python -m spacy download en_core_web_sm     # English model for Presidio
python -c "import stanza; stanza.download('en')"   # English models for Stanza (run_stanza.py, early_vs_late.py)
```

## Notebooks


### Anonymization Pipeline

[`notebooks/corpus_anonymisation_pipeline.ipynb`](notebooks/corpus_anonymisation_pipeline.ipynb) shows how to turn a raw text into an anonymised CoNLL-U file. [Stanza](https://stanfordnlp.github.io/stanza/) annotates the text and is also the language model behind [Presidio](https://github.com/microsoft/presidio), which finds the personal data. The notebook has four steps: **annotate** → **detect** → **mark** → **public file**. It also shows how to add your own rules, such as for Swiss AHV numbers and phone numbers.

- **Input:** a fictional letter in [`data/anonymization/example.txt`](data/anonymization/example.txt).
- **Output:** a *private* file (`example.private.conllu`, original words plus `anon=` labels) and a *public* file (`example.public.conllu`, personal data replaced). Only share the public file. A person should still read it before you share it.
- **Slides:** [`slides/anonymisation_with_presidio.pdf`](slides/anonymisation_with_presidio.pdf).
- **Colab:** the notebook is self-contained and runs on [Google Colab](https://colab.research.google.com/). Uncomment the `%pip install` line in the set-up cell, then restart the session.
- **Torch version:** keep `torch<2.16`. Torch 2.16 cannot load Stanza's model files (see `requirements.txt`).
- **Disclaimer:** for teaching only. It will not find all personal data.


