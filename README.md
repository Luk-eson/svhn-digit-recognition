# Street View House Number Digit Recognition

Four neural networks read single digits from small, often blurry photos of house numbers. The project compares two fully connected networks (ANN) with two convolutional networks (CNN) and shows where each of them fails.

I built it as the deep learning elective project in the MIT Applied AI and Data Science Program (October 2026).

## Background

House numbers that are read automatically from street photos can be linked to a street address, which helps to place buildings correctly on a map. The digits are hard to read: fonts, contrast and sharpness vary, and neighbouring digits are often visible at the edge of the image.

The question of this project: which type of network recognizes the digits best, and is the result good enough to transcribe house numbers automatically?

## Results

| Model | Parameters | Validation accuracy | Gap to training accuracy | Test accuracy |
|---|---|---|---|---|
| ANN 1 (2 hidden layers) | 68,010 | 68.3% | 0.4 pp | not tested |
| ANN 2 (5 hidden layers) | 310,250 | 75.7% | 1.3 pp | 76.1% |
| CNN 1 (2 convolutional layers) | 267,306 | 85.3% | 12.0 pp | not tested |
| **CNN 2 (4 convolutional layers)** | **164,362** | **90.2%** | **4.7 pp** | **90.2%** |

Accuracy after the last training epoch; pp = percentage points.

- **CNNs suit the task better:** the best CNN makes 59% fewer errors than the best ANN, with about half the parameters.
- **Overfitting:** the first CNN has no regularization and overfits clearly. The second CNN, with batch normalization and dropout, overfits much less.
- **Remaining weakness:** a 7 read as a 1 is the most frequent error of the best model (95 of 1,808 sevens).
- **Practical use:** at 90.2% per digit, a three-digit house number is fully correct in about 73% of cases (assuming independent errors). That is too low for full automation, so I recommend sending uncertain predictions to manual review.

![Confusion matrix of the best model on the test set](images/confusion_matrix_cnn2.png)

## Approach

1. Check the labels and the class balance of 42,000 training and 18,000 test images (32 × 32 pixels, grayscale).
2. Train two ANNs on flattened images and evaluate the better one on the test set.
3. Train two CNNs on the 2D images and evaluate the better one on the same test set.
4. Compare all models by accuracy, overfitting and typical confusions, and derive recommendations.

**What was given and what I did:** the assignment set the sequence of steps, the four architectures and the training settings (learning rate, batch size, epochs, validation split), and provided the dataset. I wrote the code, added checks such as the class balance, and did the evaluation, the model comparison and the recommendations.

## Repository

| Path | Content |
|---|---|
| `notebooks/` | Full analysis with code, results and observations |
| `data/README.md` | Information about the dataset |
| `requirements.txt` | Python packages with tested versions |

You can read the notebook with all results on GitHub without running it.

## Run it

You need Python 3.12 and the dataset file described in `data/README.md`. The commands are for Windows PowerShell.

```powershell
py -3.12 -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Then open `notebooks/svhn_digit_recognition.ipynb` and run all cells. The saved results come from a run on a Tesla T4 GPU. On Windows, TensorFlow trains on the CPU, which takes longer and can give slightly different results.

## Limitations

- The models read one centred digit. Finding a house number in a photo and splitting it into digits is not covered.
- The architectures and training settings were fixed, so none of the models was tuned.
- Each model was trained once with a fixed seed, so small differences between runs are not measured.
- The project uses a subset of SVHN. More training data, data augmentation and early stopping are the next steps to test.

## Dataset

Street View House Numbers (SVHN), for non-commercial use only: http://ufldl.stanford.edu/housenumbers

Netzer et al., Reading Digits in Natural Images with Unsupervised Feature Learning, NIPS Workshop on Deep Learning and Unsupervised Feature Learning, 2011.
