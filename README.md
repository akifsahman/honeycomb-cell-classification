# Honeycomb Cell Classification Code

Training and evaluation notebooks for the revised comparison of six
seven-class honeycomb-cell classifiers. The proposed SSCNN architecture and
five baselines use the same prepared data partitions and training settings.

## Repository contents

- `notebooks/`: six training/evaluation notebooks and an optional data-split
  helper. Notebook outputs and Colab account metadata were removed.
- `requirements.txt`: direct Python dependencies for the notebooks.

This folder contains code only. Raw images, saved results, figures, and trained
`.keras` checkpoints are not included. No model was rerun to prepare it.

| Notebook | Architecture in the code |
| --- | --- |
| `AlexNet.ipynb` | AlexNet |
| `InceptionV3.ipynb` | InceptionV3 |
| `VGG16.ipynb` | VGG16 with Batch Normalization |
| `VGG19.ipynb` | VGG19 with Batch Normalization |
| `Xception_ResNet50.ipynb` | Xception and ResNet50V2 hybrid |
| `SSCNN.ipynb` | Proposed SSCNN v3 |
| `data_split_optional.ipynb` | Optional 70/10/20 data split helper |

## Environment

The historical environment's exact package versions were not archived. The
requirements list the direct dependencies without claiming an exact version
match. To run the notebooks in Jupyter:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab
```

Google Colab can also run the notebooks. Set `HONEYCOMB_MOUNT_DRIVE=1` if the
dataset is on Google Drive. The mount cell is otherwise skipped.

## Data layout and paths

Provide the **same prepared partitions** to each model:

```text
data/
  train/0/ ... train/6/
  val/0/   ... val/6/
  test/0/  ... test/6/
```

The archived split contained 90,516 training, 12,928 validation and 25,870
test patches. Class folders must be named `0` through `6` in every partition.
The notebooks do not create a new split during training.

By default, notebooks read the repository's `data/` and write to its `outputs/`.
Set environment variables before running them to use other paths:

```bash
export HONEYCOMB_DATA_DIR=/path/to/prepared/data
export HONEYCOMB_OUTPUT_DIR=/path/to/model/outputs
```

In Colab, set these variables in a cell before the configuration cell, for
example `os.environ["HONEYCOMB_DATA_DIR"] = "/content/data"`. If the images
are stored on Drive, copying or extracting them to Colab's local disk before
training can reduce I/O time. The packaged notebooks read the chosen directory
in place and never delete it.

`notebooks/data_split_optional.ipynb` retains the original per-class 70/10/20
shuffle as a helper. It is **not** an exact split manifest: the original helper
did not sort filenames before `random.shuffle`, so seed 42 alone cannot
reconstruct the published file assignments on another filesystem. Use the
original prepared partitions for an exact rerun.

## Shared experimental protocol

| Setting | Value |
| --- | --- |
| Random seed archived | 42 |
| Input size | 128 × 128 RGB |
| Batch size | 64 |
| Maximum epochs | 30 |
| Optimizer learning rate | 0.001, fixed |
| Early stopping | Validation loss, patience 5, best weights restored |
| Pixel scaling | 1/255 for all models |
| Training augmentation | Horizontal/vertical flip, rotation 20°, zoom 0.10 |
| Validation/test augmentation | None |
| Class weighting | Off |
| Pretrained weights | None; all six models start from scratch |

Run the six model notebooks **sequentially** on the same `data/` tree. Their
saved outputs use distinct model names. Each notebook appends a row to
`outputs/fair_results.csv`; concurrent runs should therefore be avoided.

## Scope and provenance

The packaged notebooks retain the archived architecture definitions, data
augmentation, optimizer, callbacks, fit/evaluation logic, and seed. Packaging
changed only input/output path handling, notebook filenames, plot labels,
and notebook outputs/account metadata. The optional split helper received
path parameters and a guard against writing into a nonempty folder. No new
training, testing, or hyperparameter search was performed.

## Publish to GitHub

Create an empty GitHub repository, then run these commands from this folder
after replacing the remote URL:

```bash
git init
git add .
git commit -m "Add honeycomb classification code"
git branch -M main
git remote add origin https://github.com/USERNAME/REPOSITORY.git
git push -u origin main
```
