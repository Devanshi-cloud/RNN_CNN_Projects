# Deep Learning Projects | ANN, RNN, CNN & NLP

A collection of hands-on Deep Learning projects exploring Artificial Neural Networks, Recurrent Neural Networks, Natural Language Processing, model optimization, and real-world classification problems using Python, TensorFlow, and Keras.

**Author:** [Devanshi Jaiswal](https://github.com/Devanshi-cloud)

[GitHub](https://github.com/Devanshi-cloud) · [LinkedIn](https://www.linkedin.com/in/devanshi-jaiswal-b83774217/)

---

## About This Repository

This repository contains a collection of academic and practical Deep Learning implementations designed to explore neural network architectures, understand their underlying mechanisms, and evaluate their performance across different datasets.

Each project follows a structured workflow covering:

- Dataset exploration and preprocessing
- Exploratory Data Analysis (EDA)
- Neural network architecture development
- Model training and optimization
- Hyperparameter experimentation
- Performance evaluation and visualization
- Comparative analysis of different approaches

The repository emphasizes both theoretical understanding and practical implementation of deep learning concepts.

## Projects

### 1. Breast Cancer Classification using ANN

**Directory:** `rnw_1/`

An Artificial Neural Network-based binary classification project using the Breast Cancer Wisconsin Diagnostic Dataset to classify tumors as Benign or Malignant.

**Key Concepts:**
- Single-Layer Perceptron (SLP)
- Multi-Layer Perceptron (MLP)
- Activation Function Comparison
- Early Stopping
- Dropout Regularization
- L1, L2 and Elastic Net Regularization
- Model Comparison and Evaluation

**Technologies:** Python, NumPy, Pandas, Scikit-learn, TensorFlow, Keras, Matplotlib, Seaborn.

[Explore Project →](./rnw_1/)

---

### 2. Adult Income Classification using ANN

**Directory:** `DL_project2/`

A deep learning classification project using the Adult Census Income Dataset to predict whether an individual's annual income exceeds $50K.

The project investigates how neural network design choices and optimization strategies influence classification performance, particularly for imbalanced datasets.

**Key Concepts:**
- ANN and MLP Architecture
- Activation Function Comparison
- Weight Initialization Techniques
- Binary Cross-Entropy and Focal Loss
- Class-Weighted Training
- Batch Normalization
- Optimizer Comparison
- Learning Rate Sensitivity
- ROC-AUC and Classification Evaluation

**Recorded Results:**
- Test Accuracy: 83.10%
- Class-1 Precision: 64.16%
- Class-1 Recall: 72.03%
- Class-1 F1-Score: 67.87%
- ROC-AUC: 89.96%

**Technologies:** Python, NumPy, Pandas, Scikit-learn, TensorFlow, Keras, Matplotlib, Seaborn.

[Explore Project →](./DL_project2/)

---

### 3. Movie Review Sentiment Analysis using Deep Learning

**Directory:** `DL_project5/`

An end-to-end Natural Language Processing project using the IMDB Movie Reviews Dataset to classify movie reviews as Positive or Negative.

The project explores traditional neural network approaches alongside recurrent architectures for sequential text processing.

**Key Concepts:**
- Text Cleaning and Preprocessing
- Tokenization and Sequence Padding
- ANN Baseline
- Manual RNN Implementation using NumPy
- SimpleRNN
- Long Short-Term Memory (LSTM)
- Stacked LSTM
- Gated Recurrent Unit (GRU)
- Backpropagation Through Time (BPTT)
- Vanishing and Exploding Gradients
- Gradient Clipping
- Model Comparison and Error Analysis

**Dataset:** 50,000 IMDB movie reviews.

**Technologies:** Python, NumPy, Pandas, Scikit-learn, TensorFlow, Keras, Matplotlib, Seaborn.

[Explore Project →](./DL_project5/)

---

## Technical Skills Demonstrated

| Category | Concepts & Technologies |
|---|---|
| Programming | Python, NumPy |
| Data Analysis | Pandas, Exploratory Data Analysis |
| Deep Learning | ANN, MLP, SimpleRNN, LSTM, GRU |
| Frameworks | TensorFlow, Keras |
| NLP | Tokenization, Text Preprocessing, Sequence Padding |
| Optimization | Adam, SGD, RMSprop, Momentum |
| Regularization | Dropout, L1, L2, Early Stopping |
| Model Evaluation | Accuracy, Precision, Recall, F1, ROC-AUC |
| Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |

## Repository Structure

```text
RNN_CNN_Projects/
│
├── rnw_1/
│   ├── DL_rnw1.ipynb
│   └── README.md
│
├── DL_project2/
│   ├── DL_RNW2 (1).ipynb
│   └── README.md
│
├── DL_project5/
│   ├── movie_sentiment_analysis_DL_5.ipynb
│   └── README.md
│
└── README.md
```

## Getting Started

### Prerequisites

- Python 3.9+
- Jupyter Notebook or Google Colab
- Basic understanding of Python and machine learning

### Installation

Clone the repository:

```bash
git clone https://github.com/Devanshi-cloud/RNN_CNN_Projects.git
```

Navigate to the repository:

```bash
cd RNN_CNN_Projects
```

Install the dependencies:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn tensorflow jupyter
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Navigate to the individual project directory and open its corresponding notebook.

**Note:** Some projects require their respective datasets. Refer to the individual project README files for dataset details and execution instructions.

## Learning Objectives

This repository is intended to demonstrate progressive understanding of Deep Learning, including:

1. Understanding neural network architecture and forward/backpropagation.
2. Exploring activation functions and weight initialization.
3. Understanding optimization algorithms and learning-rate selection.
4. Applying regularization and normalization techniques.
5. Implementing recurrent neural networks for sequential data.
6. Understanding gradient propagation through recurrent architectures.
7. Comparing models using appropriate evaluation metrics.
8. Analyzing model performance, limitations, and generalization.

## Future Scope

Additional projects and experiments will explore:

- Convolutional Neural Networks (CNN)
- Image Classification
- Transfer Learning
- Advanced RNN Architectures
- Attention Mechanisms
- Transformer-Based Models
- Hyperparameter Optimization
- Model Explainability
- Deep Learning Model Deployment

## Author

**Devanshi Jaiswal**

AI & Deep Learning Enthusiast | Software Developer

- GitHub: [Devanshi-cloud](https://github.com/Devanshi-cloud)
- LinkedIn: [Devanshi Jaiswal](https://www.linkedin.com/in/devanshi-jaiswal-b83774217/)

---

*This repository is maintained for academic learning, experimentation, and showcasing practical implementations of Deep Learning concepts.*
