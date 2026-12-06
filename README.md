# CS6366-project

Project for CS6366


## Authors

Julia Smith: julia-smith-gw

claude (Who I had help me unwind a setup snafu with my large tensorflow files and make README setup instructions)

## Project Description

This project is drawn from the list of suggested projects provided by Prof. Klein. This project implements a CNN for detecting single boxes (single regression head) of pets' cute, furry faces. It may be extended to a multi-box detection with further data.

## Setup

### Prerequisites

- **Python 3.14** (created with 3.14.6)
- **Git LFS**: the dataset is stored in Git LFS. Without it, the clone contains small placeholder files instead of the data.
  ```bash
  brew install git-lfs
  git lfs install
  ```
- **Graphviz**: used by `tf.keras.utils.plot_model` to save architecture diagrams.
  ```bash
  brew install graphviz
  ```

### 1. Clone the repo and fetch the dataset

The notebook only needs the prepared TFRecords in `data/oxford_iiit_pet/`. To skip downloading the raw archives, which I can attest takes forever, clone without LFS files and then pull just that folder:

```bash
GIT_LFS_SKIP_SMUDGE=1 git clone git@github.com:julia-smith-gw/CS6366-project.git
cd CS6366-project
git lfs pull --include "data/oxford_iiit_pet/**"
```

To fetch everything instead, run a normal `git clone`. The `.tar.gz` archives in `data/` are only needed if TFDS has to rebuild the prepared dataset.

### 2. Create the environment

```bash
python3.14 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 3. Run the notebook

Open `main.ipynb` in VS Code or Jupyter, select the `.venv` kernel, and run the cells.
Trained models, training histories and architecture diagrams are saved to `models/`.

## Datasets

Main (starter): https://tensorflow.google.cn/datasets/catalog/oxford_iiit_pet (there are a few versions of this on various websites)
Alternate host: https://huggingface.co/datasets/cvdl/oxford-pets
Additional datasets:

- https://www.kaggle.com/datasets/vladsmirno/petfacedetection/data
- https://github.com/martvelge/DogFLW
- https://github.com/mapooon/PetFace
