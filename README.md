# 🎬 Sentiment Analysis on IMDB Movie Reviews

A Deep Learning model for **binary sentiment classification** (Positive vs Negative) of movie reviews using **Bidirectional LSTM**.

Built with TensorFlow/Keras and trained on the famous **IMDB 50K Movie Reviews** dataset.

---

## 📋 Project Overview

- **Dataset**: IMDB Dataset of 50K Movie Reviews (Kaggle)
- **Task**: Sentiment Analysis (Positive / Negative)
- **Model**: Bidirectional LSTM with Embedding Layer
- **Framework**: TensorFlow 2.x + Keras
- **Accuracy Achieved**: ~87.8% on Test Set

## ✨ Features

- Text preprocessing and cleaning (HTML tags removal, lowercasing, etc.)
- Tokenization and sequence padding
- Bidirectional LSTM architecture for better context understanding
- Early Stopping to prevent overfitting
- Real-time sentiment prediction function
- Trained on Google Colab with GPU support

## 🛠️ Technologies Used

- Python
- Pandas & NumPy
- TensorFlow / Keras
- Scikit-learn
- Regular Expressions (for text cleaning)

## 📊 Dataset

- **Total Reviews**: 50,000
- **Classes**: Positive (1), Negative (0)
- **Source**: [IMDB Dataset on Kaggle](https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews)

## 📈 Model Architecture

- Embedding Layer (`vocab_size=20,000`, `output_dim=128`)
- Bidirectional LSTM (64 units) + Dropout
- Another Bidirectional LSTM (64 units) + Dropout
- Dense Layer with Sigmoid activation

**Key Hyperparameters:**
- Max Sequence Length: 200
- Vocabulary Size: 20,000
- Batch Size: 128
- Optimizer: Adam
- Loss: Binary Crossentropy

## 🧪 How to Run the Project

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/sentiment-analysis-imdb.git
   cd sentiment-analysis-imdb
2. Open Sentiment_Analysis_Movie_Review2.ipynb in Google Colab
3. Upload your kaggle.json file (Kaggle API key) in the first cell
4. Run all cells

## 👨‍💻 Contact
Have questions, suggestions, or want to collaborate?
Feel free to reach out. I would be happy to connect and discuss ideas, projects, or opportunities.
📧 **Email:** karuneshbansal84@gmail.com  
💼 **LinkedIn:**  
https://www.linkedin.com/in/karunesh-bansal-780828380  

I look forward to connecting with you! 🚀
   
