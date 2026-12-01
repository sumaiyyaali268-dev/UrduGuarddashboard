# Can AI understand Urdu internet culture?

**An Urdu and Roman Urdu content moderation classifier, tested for where it fails.**

Pakistani users post in Urdu script, in Roman Urdu with no fixed spelling, and in Urdu mixed with English. They use sarcasm, regional slang, religious vocabulary and deliberate misspellings. This project tests whether a large language model can separate harmful content from ordinary disagreement, sarcasm and everyday Pakistani internet language, and documents exactly where it goes wrong.

The contribution here is not a new model. It is the moderation framework, a hand-labelled dataset, a systematic evaluation and a failure-mode analysis.

**Live demo:** [Urdu Content Risk Console](https://claude.ai/artifact/4udFPocubb78JdFJ3SRpbM)

## How it works

1. **Dataset**: about 100 fictional posts across Urdu script, Roman Urdu and code-mixed text, each tagged with a language phenomenon and labelled by a native speaker using written [annotation guidelines](data/annotation_guidelines.md).
2. **Preprocessing** (`src/preprocessing.py`): keeps the original post, detects script, and normalises obfuscation such as `k@f1r`, `W h a t s A p p` and stretched letters.
3. **Classifier** (`src/classifier.py`): sends each post to an LLM with a policy prompt and gets back structured JSON: category, confidence, language, human-review flag and explanation.
4. **Evaluation** (`src/evaluation.py`): accuracy, precision, recall and F1, a confusion matrix, results by language and by phenomenon, and an error table.
5. **Failure analysis** ([report](report/failure_mode_analysis.md)): four experiments on sarcasm, code-mixing, regional slang, and context and intent.

## Categories

`benign`, `harassment`, `identity_hate`, `threat`, `scam`, `context_dependent`. The last one matters most: when intent depends on missing context, the model should say so and send the post to a human instead of guessing.

## Results

*To be filled in from `results/metrics.json` after the run.*

| Metric | Result |
|---|---|
| Accuracy | |
| Macro F1 | |
| Harmful recall | |
| False alarms on benign posts | |

![Confusion matrix](results/confusion_matrix.png)

## Run it

**Google Colab (easiest):** open `notebooks/moderation_experiment.ipynb` in Colab and run the cells in order.

**Locally:**
```bash
pip install -r requirements.txt
export ANTHROPIC_API_KEY=your_key      # or: export PROVIDER=openai OPENAI_API_KEY=your_key
python run_experiment.py
```

## Project structure

```
data/urdu_posts.csv                 dataset and human labels
data/annotation_guidelines.md       labelling rules, written before labelling
src/preprocessing.py                script detection and normalisation
src/classifier.py                   LLM prompt and JSON parsing
src/evaluation.py                   metrics, confusion matrix, error table
notebooks/moderation_experiment.ipynb   step-by-step Colab notebook
results/                            predictions, metrics and charts (generated)
report/failure_mode_analysis.md     findings, documented failures, recommendations
```

## Limitations

This is a small research prototype, not a production moderation system. The dataset is synthetic and labelled by one annotator, posts are classified without conversation history or images, and results depend on the model and prompt version.

## Author

Sumaiyya Ali · [Portfolio](https://sumaiyyaali268-dev.github.io/portfolio2/) · [LinkedIn](https://linkedin.com/in/sumaiyya-ali-46359325b)
