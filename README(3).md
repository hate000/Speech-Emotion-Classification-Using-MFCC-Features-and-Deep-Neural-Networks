
# 🎤 Speech Emotion Recognition Using Deep Recurrent Neural Networks (LSTM, Bi-LSTM & GRU)

## 📌 Project Overview

This project implements an **end-to-end Speech Emotion Recognition (SER)** system using **Deep Recurrent Neural Networks** on the **RAVDESS (Ryerson Audio-Visual Database of Emotional Speech and Song)** dataset.

The pipeline extracts **Mel-Frequency Cepstral Coefficients (MFCCs)** from speech audio and compares multiple sequence learning architectures, including **LSTM**, **Bidirectional LSTM (Bi-LSTM)**, and **GRU**, to classify emotions from speech. The project also includes model serialization and a **Streamlit** application for real-time emotion prediction.

---

# 🎯 Objectives

- Build an end-to-end speech emotion recognition pipeline.
- Extract meaningful MFCC features from audio.
- Compare LSTM, Bi-LSTM, and GRU architectures.
- Classify multiple speech emotions.
- Deploy the trained model using Streamlit.

---

# 📂 Dataset

**RAVDESS (Ryerson Audio-Visual Database of Emotional Speech and Song)**

Recognized emotions include:
- Neutral
- Calm
- Happy
- Sad
- Angry
- Fearful
- Disgust
- Surprised

---

# 🛠 Technologies Used

- Python
- TensorFlow / Keras
- Librosa
- NumPy
- Scikit-learn
- Matplotlib
- Pickle
- Streamlit

---

# 📈 Complete Workflow

1. Download dataset from Kaggle
2. Extract and organize audio files
3. Load WAV files using Librosa
4. Extract MFCC features
5. Generate emotion labels
6. Label encoding and one-hot encoding
7. Train-test split
8. Sequence padding
9. Build LSTM model
10. Build Bidirectional LSTM model
11. Build GRU model
12. Train and validate models
13. Compare model performance
14. Evaluate using confusion matrix and classification report
15. Predict emotions for custom audio
16. Save trained model and label encoder
17. Deploy with Streamlit

---

# 🧠 Concepts Covered

## Audio Processing
- Digital audio processing
- WAV file handling
- Audio sampling
- Speech signal processing

## Feature Extraction
- Mel-Frequency Cepstral Coefficients (MFCC)
- 13 MFCC feature extraction
- 40 MFCC feature extraction
- Time-series feature representation

## Data Preprocessing
- Emotion label extraction
- Label Encoding
- One-Hot Encoding
- Train-Test Split
- Sequence Padding

## Deep Learning
- Recurrent Neural Networks (RNN)
- Long Short-Term Memory (LSTM)
- Bidirectional LSTM (Bi-LSTM)
- Gated Recurrent Unit (GRU)
- Sequential API
- Dense Layers
- Dropout
- Softmax Output Layer

## Training
- Adam Optimizer
- Categorical Crossentropy Loss
- Epochs
- Batch Size
- Validation

## Evaluation
- Accuracy
- Confusion Matrix
- Classification Report
- Model Comparison

## Deployment
- Model Saving (.keras)
- Label Encoder Serialization (.pkl)
- Streamlit Web Application
- Real-Time Emotion Prediction

---

# 🤖 Models Implemented

- LSTM
- Bidirectional LSTM (Bi-LSTM)
- GRU

---

# 📊 Evaluation Metrics

- Accuracy
- Confusion Matrix
- Classification Report

---

# ✨ Key Features

- End-to-end speech emotion recognition pipeline
- MFCC-based audio feature extraction
- Comparison of multiple recurrent neural network architectures
- Multi-class emotion classification
- Custom audio prediction
- Model persistence
- Streamlit deployment

---

# 📁 Repository Structure

```text
├── RNNP (2).ipynb
├── app.py
├── model.keras
├── label_encoder.pkl
├── README.md
└── dataset/
```

---

# ▶️ Installation

```bash
git clone <repository-url>
cd <repository-name>
pip install -r requirements.txt
```

---

# ▶️ Run the Notebook

```bash
jupyter notebook "RNNP (2).ipynb"
```

Or open it directly in **Google Colab**.

---

# 📈 Expected Outcome

The trained recurrent neural network learns temporal speech patterns from MFCC features and accurately predicts the emotional state of a speaker. The notebook compares LSTM, Bi-LSTM, and GRU models to identify the most effective architecture for speech emotion recognition.

---

# 🔮 Future Improvements

- Data augmentation for audio
- Attention mechanisms
- CNN-LSTM hybrid models
- Transformer-based speech models
- Hyperparameter optimization with Optuna
- SHAP explainability
- MLflow experiment tracking
- Docker deployment
- FastAPI REST API
- CI/CD pipeline
