# 🧠 Next Word Prediction using LSTM

## 📌 Overview

This project implements a **Next Word Prediction model** using Deep Learning techniques.
The model is trained on text data to predict the most probable next word given a sequence of words.

---

## 🚀 Features

* Text preprocessing using tokenization and padding
* Embedding layer for word representation
* LSTM (Long Short-Term Memory) for sequence learning
* Softmax output layer for multi-class prediction
* Next word generation from trained model

---

## 🛠️ Tech Stack

* Python
* TensorFlow / Keras
* Google Colab

---

## 📂 Project Structure

* `model.ipynb` → Main notebook (training + prediction)
* `README.md` → Project documentation

---

## ⚙️ Model Architecture

* Embedding Layer
* LSTM Layer (150 units)
* Dense Layer with Softmax activation

---

## 📊 How it Works

1. Input text is converted into sequences
2. Sequences are padded to fixed length
3. Model learns patterns using LSTM
4. Predicts probability of next word
5. Highest probability word is selected

---

## 🧪 Example

**Input:**
`i love playing`

**Predicted Output:**
`i love playing cricket`

---

## ▶️ How to Run

1. Open the notebook in Google Colab
2. Run all cells
3. Train the model
4. Test with custom input

---

## 📈 Future Improvements

* Improve accuracy with larger dataset
* Use GRU / Bidirectional LSTM
* Add attention mechanism
* Deploy as web app

---

## 🙌 Author

Saurabh Maurya

---
