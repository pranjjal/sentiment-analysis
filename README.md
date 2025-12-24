# Sentiment Analysis with RNN

A deep learning project focused on sentiment analysis using Recurrent Neural Networks (RNN) with text preprocessing and embedding layers.

## 📁 Project Structure

- `sentiment_analysis_rnn.ipynb` - Main sentiment analysis implementation using RNN on IMDB dataset
- `conversion_into_integer_encoding_rnn.ipynb` - Text preprocessing and integer encoding demonstration

## 🎯 Overview

This project demonstrates sentiment analysis using deep learning techniques:

1. **Text Preprocessing**: Converting text data into numerical sequences using Keras Tokenizer
2. **Word Embeddings**: Learning word representations using embedding layers
3. **RNN Architecture**: Building and training SimpleRNN models for sentiment classification
4. **Binary Classification**: Predicting positive/negative sentiment from movie reviews

## 🛠️ Technologies Used

- **TensorFlow/Keras**: Deep learning framework
- **Python**: Programming language
- **NumPy**: Numerical computing

## 📊 Key Features

### Text Processing
- Tokenization with OOV (Out of Vocabulary) token handling
- Sequence padding for uniform input length
- Integer encoding of text data

### Model Architecture
- Embedding layer for word representations
- SimpleRNN layer for sequential processing
- Dense output layer with sigmoid activation for binary classification

### Dataset
- IMDB movie reviews dataset (25,000 training and testing samples)
- Binary sentiment labels (positive/negative)

## 🚀 Getting Started

### Prerequisites
```bash
pip install tensorflow keras numpy
```

### Running the Notebooks
1. Open the notebooks in Jupyter or VS Code
2. Run cells sequentially to train and evaluate the models

## 📝 Notebook Details

### conversion_into_integer_encoding_rnn.ipynb
- Demonstrates text-to-sequence conversion
- Shows tokenization and padding techniques
- Explores vocabulary creation and word indexing

### sentiment_analysis_rnn.ipynb
- Loads and preprocesses IMDB dataset
- Builds RNN model with embedding layer
- Trains model on movie review sentiment
- Evaluates performance on test data

## 📈 Model Parameters

- **Vocabulary Size**: 10,000 words
- **Embedding Dimension**: 2
- **Sequence Length**: 50 tokens (padded)
- **RNN Units**: 32
- **Optimizer**: Adam
- **Loss Function**: Binary Crossentropy
- **Training Epochs**: 5

## 🎓 Learning Objectives

- Understanding text preprocessing for NLP tasks
- Working with word embeddings
- Building and training RNN models
- Performing sentiment classification
- Evaluating model performance

## 📄 License

This project is for educational purposes.

---

*Created for learning sentiment analysis with deep learning*
