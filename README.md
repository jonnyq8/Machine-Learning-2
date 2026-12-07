# Machine Learning II

Coursework, guided worksheets, labs, assignments, and the final project for
**CSCI 4052U – Machine Learning II** at Ontario Tech University.

All work is provided as Jupyter notebooks (`.ipynb`). There is no standalone
application in the repository, with the exception of the Gradio demo contained
inside the final-project notebook.

## Repository contents

### Image and neural-network worksheets

| Notebook | Topic |
|---|---|
| [MLP classifier worksheet](./Jonathan_Forrester_MLPClassifier_%28worksheet%29.ipynb) | Multilayer perceptron classification of Fashion-MNIST images. |
| [ConvNet worksheet](./Jonathan_Forrester_ConvNet_%28worksheet%29.ipynb) | Convolutional neural-network classification of Fashion-MNIST images. |
| [ResNet classifier worksheet](./Jonathan_Forrester_ResNetClassifier_%28worksheet%29.ipynb) | ResNet-based image classification. |

### Labs

| Notebook | Topic |
|---|---|
| [Lab 1](./Jonathan_Forrester_lab1.ipynb) | Shallow ReLU networks, likelihood-based losses, train/test error, and bias, variance, and noise decomposition. |
| [Lab 2](./Jonathan_Forrester_lab2.ipynb) | ConvNet depth, optimization degradation, residual/skip connections, and batch normalization. |
| [Lab 3](./Jonathan_Forrester_lab3.ipynb) | Pretrained single-shot object detection, confidence thresholds, localization, classification, and small-object performance. |
| [Lab 4](./Jonathan_Forrester%27s_lab4.ipynb) | Tokenization, masked language modeling, and encoder-transformer attention with BERT. |

### Assignments

| Notebook | Topic |
|---|---|
| [Assignment 2](./Jonathan_Forrester%27s_assignment2.ipynb) | Fine-tuning YOLOv3 on the African Wildlife dataset and evaluating detection performance. |
| [Assignment 3](./Jonathan_Forrester_assignment3.ipynb) | Training a convolutional variational autoencoder on MNIST, visualizing the 2-D latent space, and decoding samples. |
| [Assignment 3 bonus](./Jonathan_Forrester_assignment3_bonus.ipynb) | Latent-space class analysis, centroid paths, decoded paths, and animated GIF output. |
| [Final project](./Jonathan_Forrester_ML2_Final_project_complete.ipynb) | **SummScribe:** audio transcription and summarization for lectures and meetings. |

## ML2 Final Project: SummScribe

[SummScribe](./Jonathan_Forrester_ML2_Final_project_complete.ipynb) converts
lecture or meeting audio into a readable transcript and a concise summary.

- **Transcription:** OpenAI Whisper (`openai/whisper-small`) converts uploaded or recorded audio to text.
- **Summarization:** Facebook BART (`facebook/bart-large-cnn`) summarizes the transcript, including long recordings split into chunks.
- **Application:** A Gradio interface accepts uploaded audio and displays both the transcript and summary.
- **Evaluation:** The project measures transcript accuracy with Word Error Rate (WER), summary quality with ROUGE-1, ROUGE-2, and ROUGE-L, and detects empty or repetitive Whisper output.
- **Audio sources:** Supports uploaded audio files, recorded browser audio, and a sample dataset for testing.

### Project Video
C:\Users\Jonathan\OneDrive\Ontario Tech University\ML2\Machine-Learning-2\SummScribe Project Video.mp4
<video src="./SummScribe%20Project%20Video.mp4" controls width="720">
  <a href="./SummScribe%20Project%20Video.mp4">Watch the SummScribe project video</a>
</video>

The video is also available as a direct download: [SummScribe Project Video.mp4](./SummScribe%20Project%20Video.mp4).

## Getting Started

### Google Colab

1. Open the repository notebook in [Google Colab](https://colab.research.google.com/).
2. Save a copy to your Google Drive or workspace before making changes.
3. Select a GPU runtime for training-heavy notebooks.
4. Run the setup cells and then the remaining cells from top to bottom.
5. Save the completed notebook and preserve relevant outputs for review or submission.

### Local Jupyter

Use a Python environment with Jupyter and the packages imported by each notebook.
For example:

```powershell
python -m pip install jupyter
python -m jupyter notebook
```

Additional packages such as PyTorch, Transformers, Ultralytics, and Gradio may
need to be installed. Check the setup cells at the start of each notebook.

A GPU runtime is recommended for Assignment 2, Assignment 3, the neural-network
worksheets, and the final project.

## Notebook Dependencies

- Individual notebooks may download datasets or pretrained weights during setup.
- [Assignment 3](./Jonathan_Forrester_assignment3.ipynb) must be run before the bonus notebook:
  the bonus notebook loads `vae.pt`, so keep the model file alongside
  `Jonathan_Forrester_assignment3_bonus.ipynb`.
- Notebook outputs are included for review and may differ if rerun with a
  different runtime, dependency version, or random seed.
