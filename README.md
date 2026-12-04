# Machine Learning II

Coursework and guided labs for **CSCI 4052U – Machine Learning II** at Ontario Tech University. The repository is organized as Jupyter notebooks; it does not contain a standalone application.

## Notebooks

| Notebook | Description |
|---|---|
| [Jonathan_Forrester_MLPClassifier_(worksheet).ipynb](./Jonathan_Forrester_MLPClassifier_(worksheet).ipynb) | Assignment 1 worksheet: build a multilayer perceptron (MLP) to classify Fashion-MNIST images. |
| [Jonathan_Forrester_ConvNet_(worksheet).ipynb](./Jonathan_Forrester_ConvNet_(worksheet).ipynb) | Assignment 1 worksheet: build a convolutional neural network (ConvNet) for Fashion-MNIST classification. |
| [Jonathan_Forrester_ResNetClassifier_(worksheet).ipynb](./Jonathan_Forrester_ResNetClassifier_(worksheet).ipynb) | Assignment 1 worksheet: build a ResNet-based image classifier. |
| [Jonathan Forrester's lab3.ipynb](./Jonathan%20Forrester%27s%20lab3.ipynb) | Lab 3: run a pretrained single-shot object detector and examine its detections, localization, classification, confidence thresholds, and performance on small objects. |
| [Jonathan_Forrester's_lab4.ipynb](./Jonathan_Forrester%27s_lab4.ipynb) | Lab 4: explore tokenization, masked language modeling, and encoder-transformer attention with BERT. |
| [Jonathan_Forrester's_assignment2.ipynb](./Jonathan_Forrester%27s_assignment2.ipynb) | Assignment 2: fine-tune YOLOv3 on the African Wildlife dataset and evaluate the results. |
| [Jonathan_Forrester_assignment3.ipynb](./Jonathan_Forrester_assignment3.ipynb) | Assignment 3: construct and train a convolutional variational autoencoder for MNIST, visualize the 2-D latent space, and decode generated samples. |
| [Jonathan_Forrester_assignment3_bonus.ipynb](./Jonathan_Forrester_assignment3_bonus.ipynb) | Assignment 3 bonus: encode the MNIST test set, plot class centroids and latent-space paths, decode the path, and export an animated GIF. Run Assignment 3 first. |
| [Jonathan_Forrester_ML2_Final_project_complete.ipynb](./Jonathan_Forrester_ML2_Final_project_complete.ipynb) | ML2 Final Project: SummScribe, an end-to-end lecture and meeting audio transcription and summarization application. |

## ML2 Final Project: SummScribe

[SummScribe](./Jonathan_Forrester_ML2_Final_project_complete.ipynb) converts lecture or meeting audio into a readable transcript and a concise summary.

- **Transcription:** OpenAI Whisper (`openai/whisper-small`) converts uploaded or recorded audio to text.
- **Summarization:** Facebook BART (`facebook/bart-large-cnn`) summarizes the transcript, including long recordings split into chunks.
- **Application:** A Gradio interface accepts uploaded audio and displays both the transcript and summary.
- **Evaluation:** The project measures transcript accuracy with Word Error Rate (WER), summary quality with ROUGE-1, ROUGE-2, and ROUGE-L, and detects empty or repetitive Whisper output.
- **Audio sources:** Supports uploaded audio files, recorded browser audio, and a sample dataset for testing.

## Getting started

1. Open a notebook in [Google Colab](https://colab.research.google.com/) or a local Jupyter environment.
2. Save a copy to your own Drive or workspace before making changes.
3. Follow the setup instructions in the notebook, then run its cells from top to bottom.
4. Complete the cells and written responses marked for you.
5. Keep the visible outputs and save the completed notebook for submission or later review.

The notebooks may install or download their own dependencies and datasets as part of their setup. GPU runtimes are recommended for training-heavy exercises, especially Assignment 2 and Assignment 3.

Assignment 3 dependencies and helper files must remain available alongside the notebook. The bonus notebook reads `vae.pt`, so [Assignment 3](./Jonathan_Forrester_assignment3.ipynb) must be completed first and `vae.pt` must remain in the same directory.
