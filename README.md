# Generative AI — Practical Work

Notebooks for the **Introduction to Deep Generative Models** course (CY Tech, ING3, 2026–2027), taught by Arthur Satouf.

**Group:** Adem Jerbi, [Nom Prénom]

## Contents

| TP | Topic | Dataset |
|----|-------|---------|
| 1.1 | Autoencoder | Fashion MNIST |
| 1.2 | Variational Autoencoder (VAE, β-VAE) | Fashion MNIST |
| 2.1 | DCGAN | Lego bricks |
| 2.2 | WGAN-GP | CelebA |
| 2.3 | Conditional WGAN-GP | CelebA (attributes) |
| 3.1 | DDPM — sampling | Sprites 16×16 |
| 3.2 | DDPM — training + DDIM | Sprites 16×16 |
| 3.3 | Conditional diffusion model | Sprites 16×16 |
| 4 | PixelCNN | Fashion MNIST |
| 4 | GPT (autoregressive text generation) | Wine Reviews |

Each notebook contains the completed code and our answers to the questions.

## Running the notebooks

The notebooks were run on **Google Colab with a T4 GPU**.

- Datasets are downloaded inside the notebooks (torchvision, Kaggle / kagglehub).
- For most TPs we trained for only a few epochs, as asked, then loaded the pretrained weights provided by the instructor. The weights (`.pth` / `.pt`) are not included in this repo because of their size. They are loaded from Google Drive, so update the paths if you run the notebooks yourself.
- TP 3 also needs `diffusion_utilities.py` and the sprites `.npy` files provided with the course.

## Main libraries

PyTorch, torchvision, NumPy, Matplotlib, tqdm, pandas, kagglehub
