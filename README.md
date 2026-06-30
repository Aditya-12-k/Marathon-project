# 🛡️ Intrusion Detection System using 1D CNN and Genetic Algorithm

A Deep Learning-based Intrusion Detection System (IDS) developed using the **NSL-KDD dataset**. This project combines a **1D Convolutional Neural Network (1D CNN)** with a **Genetic Algorithm (GA)** for efficient feature selection and accurate network attack detection.

---

# 📌 Project Overview

Cybersecurity has become increasingly important due to the rise in network-based attacks. Traditional intrusion detection systems often struggle with high-dimensional data and evolving attack patterns.

This project proposes a hybrid approach that combines **Genetic Algorithm (GA)** for feature optimization and **1D Convolutional Neural Network (CNN)** for attack classification. The model is trained on the NSL-KDD dataset to identify different types of network intrusions with high accuracy.

---

# 🚀 Features

- Deep Learning-based Intrusion Detection
- Hybrid 1D CNN + Genetic Algorithm Model
- Feature Selection using Genetic Algorithm
- Multi-class Network Attack Classification
- Data Preprocessing and Normalization
- Label Encoding
- Model Training and Evaluation
- Saved Trained Model for Inference

---

# 🛠️ Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Jupyter Notebook
- Pickle

---

# 📂 Project Structure

```text
Marathon-project/
│
├── .ipynb_checkpoints/          # Notebook checkpoints
├── NSL-KDD/                     # NSL-KDD dataset
├── 1d-cnn-ga-nsl-kdd (1).ipynb  # Model development notebook
├── ids_hybrid_model.keras       # Trained CNN model
├── label_encoder.pkl            # Label encoder
├── scaler.pkl                   # Feature scaler
└── README.md
```

---

# 📊 Dataset

The project uses the **NSL-KDD** dataset, an improved version of the KDD Cup 1999 dataset designed for evaluating intrusion detection systems.

The dataset contains both **normal network traffic** and multiple categories of cyber attacks.

### Attack Categories

- DoS (Denial of Service)
- Probe
- R2L (Remote to Local)
- U2R (User to Root)
- Normal Traffic

---

# 🧠 Model Architecture

The project combines two powerful techniques:

### Genetic Algorithm (GA)

- Feature Selection
- Removes irrelevant features
- Improves model efficiency
- Reduces computational cost

### 1D Convolutional Neural Network (CNN)

- Learns network traffic patterns
- Extracts deep features automatically
- Performs multi-class attack classification

---

# ⚙️ Installation

## 1. Clone the Repository

```bash
git clone https://github.com/Aditya-12-k/Marathon-project.git
```

## 2. Navigate to the Project Directory

```bash
cd Marathon-project
```

## 3. Create a Virtual Environment (Optional)

```bash
python -m venv venv
```

### Activate Virtual Environment

**Windows**

```bash
venv\Scripts\activate
```

**Linux/macOS**

```bash
source venv/bin/activate
```

## 4. Install Required Libraries

```bash
pip install tensorflow pandas numpy scikit-learn matplotlib jupyter
```

---

# ▶️ Run the Project

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```
1d-cnn-ga-nsl-kdd (1).ipynb
```

Run all notebook cells sequentially to preprocess the data, train the model, and evaluate the results.

---

# 🔄 Workflow

1. Load NSL-KDD dataset
2. Data preprocessing
3. Label encoding
4. Feature scaling
5. Genetic Algorithm feature selection
6. Train 1D CNN model
7. Evaluate model performance
8. Save trained model
9. Predict network attacks

---

# 📈 Model Evaluation

The model is evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

---

# 📦 Model Files

The repository includes:

- `ids_hybrid_model.keras` — Trained Deep Learning model
- `label_encoder.pkl` — Encodes attack labels
- `scaler.pkl` — Standardizes input features

---

# 🔮 Future Improvements

- Real-time Intrusion Detection
- Web-based Dashboard
- API Deployment using Flask or FastAPI
- Explainable AI (XAI)
- Cloud Deployment
- Support for Additional Network Traffic Datasets

---

# 🤝 Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a new feature branch.
3. Commit your changes.
4. Push the branch.
5. Open a Pull Request.

---

⭐ If you found this project useful, please consider giving it a **Star ⭐** on GitHub!
