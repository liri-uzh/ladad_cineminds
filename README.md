# Processing Cineminds Video Corpus

This repository contains example notebooks for processing the Cineminds Video Corpus. The notebooks are designed to be run in a Jupyter Notebook environment and demonstrate various techniques for converting and analyzing the speech data from the corpus.

## 1. Context: the LaDaD project and this collaboration

This resource was produced as part of LaDaD (Language Data Across Disciplines), a one-year project (January–December 2026) co-funded through the swissuniversities Open Science II programme. LaDaD, coordinated by CLARIN-CH, aims to strengthen Open Research Data practices in Switzerland for everyone working with language data. It combines community building with training: it surveys current practices, identifies skill gaps, and develops open, reusable training materials covering the whole data life cycle. You can read more about the project at https://clarin-ch.ch/about/projects/ladad/.

## 2. Setup

Run all commands from the project folder.

```bash
conda create -n ladad-cineminds python=3.13 -y
conda activate ladad-cineminds

uv pip install -r requirements.txt
python -c "import stanza; stanza.download('en')"   # English models for Stanza (run_stanza.py, early_vs_late.py)
```

Two notebooks need one more step:

- The transcription notebook uses a pyannote model that needs a free Hugging Face account. Accept the conditions on the [model page](https://huggingface.co/pyannote/speaker-diarization-community-1), then log in once with `hf auth login`.
- The summary notebook needs [Ollama](https://ollama.com). Install it, then download the model with `ollama pull gemma3:4b`.

## 3. Notebooks


The transcription, summary, keyword and topic notebooks work with four videos from *Actors on Actors* (numbers 144, 155, 186 and 194), each about 10 minutes long. The videos are not included in this repository. To run the transcription notebook, put them in a `videos/` folder in the project folder. The other notebooks don't need the videos, because the transcripts are already in [`data/transcripts/`](data/transcripts/).

### 3.1 Video to Transcript

[`notebooks/video_to_transcript.ipynb`](notebooks/video_to_transcript.ipynb) turns a video into a transcript that shows who said what, and when.

- It extracts the audio from the video for the transcription.
- [faster-whisper](https://github.com/SYSTRAN/faster-whisper) writes down what is said, with a time for every word. The notebook also shows the words Whisper was unsure about.
- [pyannote](https://github.com/pyannote/pyannote-audio) finds out who speaks when.
- Every word gets a speaker, and the transcript is saved as a JSON file in `data/transcripts/`. The notebooks in sections 3.3–3.5 start from this file.

### 3.2 Anonymization Pipeline

[`notebooks/corpus_anonymisation_pipeline.ipynb`](notebooks/corpus_anonymisation_pipeline.ipynb) shows how to turn a raw text into an anonymised CoNLL-U file. [Stanza](https://stanfordnlp.github.io/stanza/) annotates the text and is also the language model behind [Presidio](https://github.com/microsoft/presidio), which finds the personal data. The notebook has four steps: **annotate** → **detect** → **mark** → **public file**. It also shows how to add your own rules, such as for Swiss AHV numbers and phone numbers.

- **Input:** a fictional letter in [`data/anonymization/example.txt`](data/anonymization/example.txt).
- **Output:** a *private* file (`example.private.conllu`, original words plus `anon=` labels) and a *public* file (`example.public.conllu`, personal data replaced). Only share the public file. A person should still read it before you share it.
- **Slides:** [`slides/anonymisation_with_presidio.pdf`](slides/anonymisation_with_presidio.pdf).
- **Colab:** the notebook is self-contained and runs on [Google Colab](https://colab.research.google.com/). Uncomment the `%pip install` line in the set-up cell, then restart the session.
- **Torch version:** keep `torch<2.16`. Torch 2.16 cannot load Stanza's model files (see `requirements.txt`).
- **Disclaimer:** for teaching only. It will not find all personal data.

### 3.3 Summary with a Local LLM

[`notebooks/transcript_summary_llm.ipynb`](notebooks/transcript_summary_llm.ipynb) writes a summary of a transcript with a language model (Gemma 3) that runs locally through Ollama. The transcript is not sent to any online service.

- It turns the transcript into plain text, with a time and a speaker for every line.
- It checks whether the text fits into the model's context window, which is how much text the model can read at once. A long transcript is cut into parts.
- It asks the model for a summary with a time for every point.
- It checks the summary against the transcript.
- The summary is saved in `data/summaries/`.

### 3.4 Keyword Extraction

[`notebooks/transcript_keywords.ipynb`](notebooks/transcript_keywords.ipynb) finds the keywords of a transcript with [KeyBERT](https://maartengr.github.io/KeyBERT/): the words and short phrases that best describe what the conversation is about.

- It collects the noun phrases in the transcript with [spaCy](https://spacy.io/). These are the candidates KeyBERT can choose from.
- It cuts the transcript into parts that the embedding model can read in full (at most 256 tokens each).
- It finds keywords for every part, so one can follow how the conversation moves from one subject to the next.
- It finds keywords for the whole video, and saves them in `data/keywords/`.

### 3.5 Topic Modelling

[`notebooks/transcript_topics.ipynb`](notebooks/transcript_topics.ipynb) looks for topics that come up across all transcripts with [BERTopic](https://maartengr.github.io/BERTopic/).

- It cuts every transcript into pieces of about a minute.
- It groups pieces with a similar meaning. Each group is a topic, described by its most typical noun phrases.
- It shows example pieces for each topic, so one can read them and give the topics names.
- It shows which videos each topic comes from, and saves the results in `data/topics/`.
- With only four videos, the topics mostly follow the videos. More transcripts would give better topics.


