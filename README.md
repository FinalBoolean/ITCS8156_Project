# Comparing Transformer and LSTM Models for Aim-bot Detection on Minecraft Aim Data

Trains an LSTM and a Transformer to tell legit Minecraft aim from aimbot aim, and tests both on an aimbot they never saw in training.

## Data

[Aim Dataset for Minecraft](https://www.kaggle.com/datasets/finalboolean/aim-dataset-for-minecraft) (`legit.csv`, `cheater.csv`). The notebook downloads it automatically with `kagglehub`.

## Running

```
pip install -r requirements.txt
```

Then run `project.ipynb` from top to bottom. A CUDA GPU is recommended; for GPU support, install PyTorch with CUDA from [pytorch.org](https://pytorch.org/get-started/locally/). The full dataset needs about 32 GB of RAM.
