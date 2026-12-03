# 🎬 Movie Review Sentiment Analysis using Word2Vec and Transformers

### 📌 Project Overview
Developed an NLP-based sentiment classification system using **10,000 movie reviews** to classify reviews as Positive or Negative.

### 🛠️ Technologies Used
- 🐍 Python
- 📝 NLP
- 🔤 Word2Vec
- 🤖 Sentence Transformers (`all-MiniLM-L6-v2`)
- 🌳 Random Forest
- 🧠 Neural Network
- 📊 Scikit-learn

### 📈 Model Performance

| Model | Test Accuracy |
|---|---:|
| Word2Vec + Random Forest | 65.35% |
| Word2Vec + Neural Network | 73.36% |
| Sentence Transformer + Random Forest | 72.81% |
| 🏆 Sentence Transformer + Neural Network | **78.72%** |

### ⭐ Best Model
Sentence Transformer + Neural Network achieved the highest test accuracy of **78.72%**.

### 🔍 Key Findings
- Transformer embeddings performed better than Word2Vec in these experiments.
- Neural Network classifiers achieved better accuracy than Random Forest.
- Potential overfitting was observed.

### 🚀 Future Improvements
- Improve model accuracy.
- Reduce overfitting.
- Experiment with BERT.
- Develop a Streamlit application.


