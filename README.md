# Multitask NLP Model for Emotion and Hate Speech Detection

##  Introduction
This project implements a **Multitask Learning (MTL) model** for text classification, designed to simultaneously detect:
- **Emotions**
- **Violence**
- **Hate Speech**

Instead of training three separate models, a single deep learning model with shared layers is used to improve efficiency and generalization.  

---

##  Motivation
The goal was to:
- Explore the benefits of multitask learning for **complex NLP tasks**.
- Build a **computationally efficient model** that leverages shared representations.
- Provide a **robust tool for content moderation, social media monitoring, and brand safety**.

---

##  Development Process
1. **Planning**  
   - Defined scope to include preprocessing, multitask model building, and detailed evaluation.
   - Designed shared-layer neural network using TensorFlow/Keras.

2. **Data Preparation**  
   - Used **3 datasets** (emotion, violence, hate speech) with ~40,000 records combined.
   - Balanced all datasets to **12,000 samples each** for fairness.
   - Preprocessed using **Pandas**, **NumPy**, and **NLTK**.

3. **Model Building**  
   - Shared-layer neural network (Embedding + LSTM layers).
   - Multi-output heads for different classification tasks.

4. **Training & Evaluation**  
   - Achieved **98.67% validation accuracy** on violence detection.
   - Evaluated using **accuracy, precision, recall, and confusion matrices**.
   - Visualized task-specific performance with **Matplotlib** and **Seaborn**.

---

##  Technologies Used
- **Python**
- **TensorFlow** & **Keras**
- **Pandas**, **NumPy**
- **Scikit-Learn**
- **Matplotlib**, **Seaborn**

---

##  Features
-  **High Accuracy** – Up to 98.67% validation accuracy.  
-  **Efficient Architecture** – One multitask model replaces multiple independent models.  
-  **Task-Specific Visualizations** – Confusion matrices for each classification task.  
-  **Robust Data Handling** – Balanced and preprocessed multiple datasets.  

---

##  Impact
- Helps in **content moderation**, **hate speech detection**, and **sentiment analysis**.  
- Demonstrates real-world application of **multitask learning architectures**.  
- Enhances skills in **deep learning, NLP, and model evaluation**.

---

##  Contributions
- Built and trained the multitask deep learning model from scratch.  
- Cleaned, balanced, and preprocessed datasets.  
- Conducted evaluation and error analysis with confusion matrices.  
- Documented and published the project for reproducibility.  

---

##  Learnings
- Hands-on experience with **multitask NLP architectures**.  
- Improved understanding of **deep learning evaluation**.  
- Mastered dataset balancing and multi-output modeling techniques.  

---

##  Future Work
- Add **attention mechanisms**.  
- Deploy as an **API for real-time text analysis**.  
- Expand to more classification tasks.  

---

##  Links
- **GitHub Repo:** [Click Here](https://github.com/sanjanasonawane/multitask-nlp-model-for-emotion-and-hatespeech)

---

