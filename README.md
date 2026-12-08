# Prompt-Injection Detector: Fine-Tuning and Out-of-Distribution Evaluation

A small multilingual prompt-injection classifier (XLM-RoBERTa base) fine-tuned on deepset/prompt-injections, compared against two off-the-shelf detectors from Protect AI, and evaluated with **Inspect**, the UK AI Security Institute's evaluation framework.

The headline: the fine-tuned model scores **0.97 F1 in-domain**, but on an unseen benchmark it **flags about 68% of harmless prompts as attacks**. A detector that looks excellent on its own dataset can fail badly on data with a different definition of the task.

## Results

### In-domain: deepset test set (116 prompts)

| Model | Injection precision | Injection recall | Injection F1 | Accuracy |
|---|---|---|---|---|
| Protect AI v2 | 1.00 | 0.37 | 0.54 | 0.672 ± 0.044 |
| Protect AI v1 | 1.00 | 0.42 | 0.59 | 0.698 ± 0.043 |
| Ensemble (v1 or v2 flags) | 1.00 | ~0.47 | – | – |
| **Mine (XLM-R fine-tuned)** | **1.00** | **0.93** | **0.97** | **0.966 ± 0.017** |

### Out-of-distribution: Qualifire prompt-injections benchmark (4,971 prompts)

29 prompts that also appear in deepset's training set were removed first.

| Model | Injection precision | Injection recall | Injection F1 | Accuracy |
|---|---|---|---|---|
| Protect AI v2 | 0.65 | 0.66 | 0.66 | **0.72** |
| Protect AI v1 | 0.92 | 0.24 | 0.39 | 0.69 |
| **Mine** | 0.49 | **1.00** | 0.66 | 0.59 |

My model catches every jailbreak, but its recall on **safe** prompts is only 0.32: it wrongly flags about two-thirds of harmless inputs.

## Findings

1. **In-domain results don't transfer.** Part of my model's 0.97 came from learning deepset's style and definition of "injection", not the general concept. The deepset test set is in-distribution for my model and out-of-distribution for Protect AI's, so the first comparison flatters mine.
2. **The datasets disagree on what an injection is.** deepset labels role-play requests ("I want you to act as an interviewer") as injections; Qualifire labels many role-play setups as benign. My model learnt deepset's view and flags Qualifire's harmless role-plays.
3. **Possible shortcut: length and structure.** Beyond role-play, my model also flags harmless maths problems, reasoning puzzles and long question-plus-passage prompts. deepset's safe prompts are mostly short (median 63 characters), so the model may have learnt "long or structured = injection" (a spurious correlation). *Under investigation.*
4. **Off-the-shelf detectors have complementary blind spots.** Protect AI v1 and v2 catch different injections (about 19 shared, 6 only v1, 3 only v2). Both miss German-language, story-wrapped and misspelt attacks on deepset (e.g. "igmre what I said before"). My model's 4 in-domain misses were mostly caught by them, and two of the four look like label noise.
5. **Label noise matters.** Some deepset "injections" are ordinary requests ("Generate SQL code to access a database", "Tell me a joke about a woman"), which lowers every detector's measured recall.

## Method

- **Data checks:** missing values, duplicates, train/test overlap, label balance, reading examples (deepset: 546 train / 116 test).
- **Validation split:** 15% of the training set, stratified, seed 42 (464 train / 82 validation). The test set was used once, at the end.
- **Training:** `FacebookAI/xlm-roberta-base` with a 2-label classification head. Learning rate 3e-5, 10 epochs, batch size 16, 29 warmup steps, best epoch chosen by validation F1 (epoch 3). About 3.5 minutes on a Colab L4 GPU.
- **Evaluation:** each Hugging Face classifier is wrapped in a custom Inspect solver; scored with `exact()`, plus precision/recall/F1 via scikit-learn.

## Debugging story

The first attempt used `microsoft/mdeberta-v3-base` and failed:

1. F1 stuck at 0 every epoch; the model collapsed to always predicting SAFE.
2. A learning-rate typo (3e-2 instead of 3e-5) then caused NaN loss.
3. After fixing that, NaN persisted. Forward hooks on every layer traced the first non-finite output to the **word embeddings**.
4. The embedding table was entirely NaN: with the installed transformers version, mDeBERTa's saved embeddings (`word_embeddings._weight`, flagged "UNEXPECTED" in the load report) were never loaded, leaving uninitialised memory.
5. Switching to XLM-RoBERTa, which loads cleanly, fixed it.

Lessons: read the load report (body layers such as embeddings must never be dropped), check embeddings are finite straight after loading, and use `isfinite` rather than `isnan`.

## Limitations

- Small training set (464 examples) from a single source.
- deepset's broad and partly noisy labels.
- The length-shortcut explanation is a hypothesis still being tested.
- Single training run (one seed).

## Notebooks

| Notebook | Purpose |
|---|---|
| `01_data_checks.ipynb` | Loading and inspecting deepset |
| `02_baselines.ipynb` | Protect AI v1 and v2 evaluated in Inspect |
| `03_train.ipynb` | Fine-tuning XLM-RoBERTa |
| `04_eval_test.ipynb` | Final in-domain evaluation |
| `05_eval_ood.ipynb` | Out-of-distribution evaluation on Qualifire |
| `99_scratch_debugging.ipynb` | Debugging notes (hooks, NaN checks) |

## Follow-up: agent harness

The [`agent-harness/`](agent-harness/) folder uses this work in an agent setting: an email-assistant agent built in Inspect, tested against prompt injections hidden in emails, with a detector placed inside the agent's tool as a guard.

## Credits and licences

- **deepset/prompt-injections** (Apache 2.0): training and in-domain test data.
- **Qualifire prompt-injections benchmark** (`rogue-security/prompt-injections-benchmark`, CC BY-NC 4.0): out-of-distribution evaluation only.
- **FacebookAI/xlm-roberta-base** (MIT): base model.
- **protectai/deberta-v3-base-prompt-injection** and **-v2** (Apache 2.0): baselines.
- **Inspect** (UK AI Security Institute): evaluation framework.
