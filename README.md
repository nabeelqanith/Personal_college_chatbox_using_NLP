# 🤖 NLP-Based Chatbot

An intelligent chatbot built using **Natural Language Processing (NLP)** techniques that can understand user queries and respond intelligently. This project demonstrates how machine learning and NLP can be applied to build interactive conversational systems.

---

## 🚀 Features

* 💬 Interactive chatbot interface
* 🧠 NLP-based intent recognition
* 📚 Predefined dataset (intents.json) for training
* ⚡ Real-time responses
* 🌐 Web-based UI using Streamlit
* 🔄 Auto-refresh functionality for smooth interaction

---

## 🛠️ Tech Stack

* **Python**
* **NLTK (Natural Language Toolkit)**
* **Scikit-learn / ML models**
* **Streamlit**
* **JSON (for intents and training data)**

---

## 📂 Project Structure

```
CHATBOT_USING_NLP/
│
├── app.py                  # Main Streamlit app
├── intents.json            # Training dataset
├── model.pkl               # Trained model
├── tokenizer.pkl           # Tokenizer
├── firebase_key.json       # (ignored - sensitive file)
├── requirements.txt        # Dependencies
└── README.md               # Project documentation
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the repository

```
git clone https://github.com/your-username/your-repo-name.git
cd CHATBOT_USING_NLP
```

---

### 2️⃣ Create virtual environment (recommended)

```
python -m venv venv
venv\Scripts\activate
```

---

### 3️⃣ Install dependencies

```
pip install -r requirements.txt
```

---

### 4️⃣ Download NLTK data

Run Python and execute:

```
import nltk
nltk.download('punkt')
nltk.download('stopwords')
```

---

## ▶️ Run the Application

```
streamlit run app.py
```

Then open in browser:

```
http://localhost:8501
```

---

## 🧠 How It Works

1. User inputs a query
2. Text is processed using NLP techniques
3. Model predicts the intent
4. Response is generated from predefined dataset
5. Output is displayed via Streamlit UI

---

## 🔐 Security Note

Sensitive files like API keys (e.g., `firebase_key.json`) are excluded using `.gitignore` to prevent exposure.

---

## 📸 Demo (Optional)

*Add screenshots or GIFs of your chatbot here to make the project more attractive.*

---

## 🎯 Future Improvements

* 🔊 Voice-based chatbot
* 🌍 Multi-language support
* 🤖 Integration with advanced LLMs
* 📱 Deployment on web/cloud platforms

---

## 👨‍💻 Author

**Nabeel Qanith**

* B.Tech Student | AI/ML Enthusiast
* Interested in NLP, Machine Learning, and Real-world AI Applications

##

---

##

---
