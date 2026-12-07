# Assignment 13 · Generative AI Essentials

**Kacem Djilali Beloufa | Willis College · BIA 230**

[Open the notebook in Colab](https://colab.research.google.com/github/kacem1995/Assignment-13/blob/main/Assignment_13.ipynb) · [Three-page PDF report](Assignment_13_Report.pdf)

## Purpose

Train a next-character neural language model to generate fictional location names for a printable winter story map. The notebook tests length, temperature, top-k, top-p and seed prefixes. A separate pretrained GPT-2 example compares two story openings.

## Run

1. Open the Colab link above after the notebook is published on the main branch. Alternatively, open Google Colab and upload Assignment_13.ipynb.
2. Choose Runtime → Run all. The corpus is embedded. NumPy, scikit-learn and Matplotlib run the character experiment. A setup cell installs Transformers 4.x and PyTorch for the final comparison.
3. Allow the GPT-2 cells to finish downloading the matching pretrained model and tokenizer from Hugging Face. They print two story continuations. A CPU is sufficient; the notebook uses a GPU when available. The distributed notebook already includes the executed character experiments. The GPT-2 cells require a fresh Colab run to populate their outputs.
4. Change a prefix or one decoding control at a time to repeat the comparisons. Re-run the story-map cell to regenerate the card; it resets its set of used names. Download the executed notebook from File → Download and replace the copy in your repository to publish the new outputs.

## Data and results

The [IANA zone.tab](https://data.iana.org/time-zones/tzdb/zone.tab) file identifies its contents as public domain. The notebook embeds a fixed list of 418 cleaned labels so training does not depend on an evolving download. Whole labels were split into 334 training, 42 validation and 42 test examples before constructing character windows. The character experiment was executed with Python 3.12.16, NumPy 2.3.5 and scikit-learn 1.8.0.

The selected epoch was 7 of 40. Held-out character perplexity was 13.62, compared with 20.37 for the unigram model. A generated card used Belra Bridge, Aren Lake and Nore Ridge. The notebook and report distinguish generated names from the teacher-authored template.

## Interpretation

The small model learns local spelling patterns. It does not verify uniqueness, cultural suitability or geographic accuracy. Review outputs before sharing them with students. The [GPT-2 documentation](https://huggingface.co/docs/transformers/model_doc/gpt2) describes the separate pretrained transformer used for prose continuation.
