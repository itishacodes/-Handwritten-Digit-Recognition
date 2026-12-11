# Handwritten Digit Recognition using an Artificial Neural Network (ANN)

A fully connected neural network built with TensorFlow/Keras that classifies handwritten digits (0 to 9) from the MNIST dataset. A typical application is automating postal code recognition.

## Objective

Build, train, and evaluate a multi-layer ANN for 10-class digit classification, and analyze its performance with accuracy, loss curves, a confusion matrix, and a classification report.

## Dataset

- **Source:** [Kaggle: MNIST in CSV](https://www.kaggle.com/datasets/oddrationale/mnist-in-csv)
- **Input:** 28 x 28 grayscale images, flattened to 784 pixel features
- **Target:** digit label (0 to 9)
- **Samples used:** 60,000 labeled images, split into 48,000 for training and 12,000 for testing

## Methodology

### 1. Data Understanding
Examined the 784-feature pixel representation and visualized sample digits.

### 2. Preprocessing
- Verified there were no missing values.
- Normalized pixel values to the range [0, 1].
- Split the data 80/20 into training (48,000) and testing (12,000) sets.
- One-hot encoded the target labels.

### 3. Model Architecture

| Layer | Type | Output Shape | Parameters |
|---|---|---|---|
| `dense` | Dense (128 units, ReLU) | (None, 128) | 100,480 |
| `dense_1` | Dense (64 units, ReLU) | (None, 64) | 8,256 |
| `dense_2` | Dense (10 units, Softmax) | (None, 10) | 650 |

Total trainable parameters: **109,386**.

### 4. Compilation and Training
- **Optimizer:** Adam
- **Loss function:** Categorical crossentropy
- **Epochs:** 10

### 5. Evaluation
Test accuracy and loss, confusion matrix, classification report, and accuracy/loss curves per epoch.

## Results

| Metric | Value |
|---|---|
| Test accuracy | 97.41% |
| Test loss | 0.0983 |
| Macro F1-score | 0.9739 |

<!-- Add your plots: accuracy/loss curves and confusion matrix -->

## Key Takeaways

- A simple network with two hidden layers reaches about 97% accuracy on MNIST.
- Normalizing pixel values and using one-hot labels with a softmax output and categorical crossentropy loss is the standard setup for multi-class classification.

## Limitations

- **Flattening discards spatial structure.** A fully connected network treats each pixel independently, so it cannot exploit local patterns in the image.
- **MNIST is a clean, easy benchmark.** Results may not carry over to messier real-world handwriting, such as scanned postal codes with noise and varied styles.
- **No regularization or tuning.** The architecture and hyperparameters were not tuned, and no dropout or early stopping was used.

## Future Work

- Build a Convolutional Neural Network (CNN) and compare it with this ANN, since CNNs are designed to use spatial structure in images.
- Add dropout and early stopping, and tune the layer sizes and learning rate.
- Analyze the most common misclassified digits from the confusion matrix.
- Test on the separate official MNIST test set.

## Tech Stack

Python, TensorFlow/Keras, pandas, NumPy, scikit-learn, Matplotlib, Seaborn

## How to Run

```bash
git clone <repository-url>
cd <repository-folder>
pip install tensorflow pandas numpy scikit-learn matplotlib seaborn
jupyter notebook
```

Download the dataset from the Kaggle link above and place it in the project folder before running the notebook.
