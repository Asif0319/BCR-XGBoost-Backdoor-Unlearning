# BCR-XGBoost Backdoor Unlearning & Data Repair

Ongoing Final Year Design Project (FYDP), United International University. Controlled academic experiments on the UNSW-NB15 network intrusion dataset.

## Run the original experiment notebooks

The notebooks retain the source cells and explanations from the supplied research files. Stored outputs and notebook metadata were cleared for public sharing; these notebooks have not been rerun or independently validated for this repository.

| Experiment | Notebook | Run in Colab |
|---|---|---|
| Original five-shard unlearning (1 vs 3 slices) | [Notebook](notebooks/00-five-shard-unlearning-1-vs-3-slices.ipynb) | [Open in Colab](https://colab.research.google.com/github/Asif0319/BCR-XGBoost-Backdoor-Unlearning/blob/main/notebooks/00-five-shard-unlearning-1-vs-3-slices.ipynb) |
| Whole-model unlearning (1 vs 3 slices) | [Notebook](notebooks/01-whole-model-unlearning.ipynb) | [Open in Colab](https://colab.research.google.com/github/Asif0319/BCR-XGBoost-Backdoor-Unlearning/blob/main/notebooks/01-whole-model-unlearning.ipynb) |
| BCR detection and unlearning | [Notebook](notebooks/02-bcr-detection-unlearning.ipynb) | [Open in Colab](https://colab.research.google.com/github/Asif0319/BCR-XGBoost-Backdoor-Unlearning/blob/main/notebooks/02-bcr-detection-unlearning.ipynb) |
| Integrated BCR-driven unlearning | [Notebook](notebooks/03-bcr-integrated-unlearning.ipynb) | [Open in Colab](https://colab.research.google.com/github/Asif0319/BCR-XGBoost-Backdoor-Unlearning/blob/main/notebooks/03-bcr-integrated-unlearning.ipynb) |
| BCR-guided Random Forest data repair | [Notebook](notebooks/04-bcr-rf-data-repair.ipynb) | [Open in Colab](https://colab.research.google.com/github/Asif0319/BCR-XGBoost-Backdoor-Unlearning/blob/main/notebooks/04-bcr-rf-data-repair.ipynb) |

Open a notebook in Colab and execute its cells in order. The notebooks install dependencies and retrieve the dataset from the source specified within them. Runtime and results may vary. The RF data-repair notebook is a revised, initially unexecuted experimental design; it does not guarantee reproduction of earlier reported results.

## Research scope

- Single-model XGBoost approximate unlearning and exact retraining comparisons.
- BCR-based suspicious-row detection and detection-driven unlearning.
- Known/unknown-feature Random Forest data repair followed by full retraining.
- Evaluation with F1, accuracy, attack success rate (ASR), and runtime.

[Experiment progress map and recorded results](https://github.com/Asif0319/Asif0319#research--backdoor-unlearning--data-repair-in-xgboost)

## Limitations

These are ongoing controlled research experiments, not a production security tool. Data purification followed by full retraining is distinct from specialized machine unlearning. The newer iterative RF, KNN, ensemble label and iterative BCR notebooks are not included. The original five-shard notebook includes optional backup, download and runtime-resume cells; follow those sections only when needed. No dataset or trained models are redistributed.
