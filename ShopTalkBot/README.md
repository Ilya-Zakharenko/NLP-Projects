# <center> **PROJECT: ShopTalkBot**  
Conversational Product Recommender & Chit-Chat Bot

Hybrid chatbot that recommends products based on user queries and engages in casual conversation on any other topics.

---

### **Description**

**ShopTalkBot** is a hybrid conversational agent that combines two modes in a single dialogue:

- **Product Mode** — searches and recommends relevant products using content-based filtering and vector similarity.
- **Chit-Chat Mode** — maintains natural, engaging conversation when the query is not product-related (without awkward "I don't understand" fallbacks).

The project demonstrates a complete **classical NLP pipeline** without using neural networks or Large Language Models.

---

### **Main Goals**

- Collect and prepare dataset from open sources
- Perform Feature Engineering and select the most important features
- Implement high-quality text vectorization
- Build a product similarity search model
- Develop intent recognition logic (product query vs casual talk)
- Create a natural chit-chat module
- Combine both modes into a seamless conversational system

---

### **Project Stages**

1. Basic data analysis and exploration
2. Data preprocessing and cleaning
3. Feature Engineering
4. Text vectorization (TF-IDF)
5. Machine Learning (product similarity model)
6. Product recommendation logic (content-based)
7. Chit-chat / fallback conversation module
8. Final integration and demonstration

---

### **Technologies Used**

- **Python**
- `pandas`, `numpy` — data processing
- `scikit-learn` — TF-IDF, cosine similarity, classifiers
- `pymorphy2` / `NLTK` — Russian language processing and lemmatization
- `matplotlib`, `seaborn`, `plotly` — visualization
- Jupyter Notebooks

---

### **Key Features**

- Semantic-like product search using vector representations
- Smart intent detection (product-related vs general conversation)
- Natural language chit-chat without obvious fallbacks
- Fully functional demonstration system

---

### **Conclusion**

ShopTalkBot showcases a complete classical NLP solution for building intelligent conversational agents. By combining content-based recommendation with rule-based chit-chat logic, the bot provides a smooth and useful user experience.

---

