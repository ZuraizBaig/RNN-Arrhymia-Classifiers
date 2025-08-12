# RNN Arrhythmia Classifier

This project implements a Recurrent Neural Network (RNN) to classify arrhythmias from ECG data. 
It is designed for biomedical signal processing applications, particularly for detecting abnormal heart rhythms.

## 📌 Project Overview

Electrocardiogram (ECG) signals are widely used for diagnosing cardiovascular diseases. 
Arrhythmia detection is crucial for timely medical intervention. This project applies deep learning techniques, 
specifically RNN architectures, to classify ECG signals into different arrhythmia categories.

The model is trained on a dataset of ECG signals, preprocessed into a suitable format for sequential learning. 
The network leverages recurrent layers to capture temporal dependencies in the ECG signal.

## 📂 Repository Structure

```
.
├── RNN_Arrhythmia_Classifier.ipynb   # Jupyter Notebook version
├── RNN_Arrhythmia_Classifier.py      # Python script version
├── requirements.txt                  # Python dependencies
├── .gitignore                        # Ignore rules for Python projects
└── README.md                         # Project documentation
```

## 🧠 Model Architecture

- **Input Layer:** ECG signal segments
- **RNN Layers:** LSTM / GRU cells to capture temporal dependencies
- **Dense Layers:** Fully connected layers for classification
- **Output Layer:** Softmax activation for multi-class classification

The architecture is optimized for sequence classification tasks, making it suitable for ECG signal analysis.

## 📊 Dataset

This project is compatible with publicly available arrhythmia datasets such as:

- [MIT-BIH Arrhythmia Database](https://physionet.org/content/mitdb/1.0.0/)
- [PTB Diagnostic ECG Database](https://physionet.org/content/ptbdb/1.0.0/)

> **Note:** You need to download the dataset separately and adjust file paths in the code.

## ⚙️ Installation

Clone the repository and install dependencies:

```bash
git clone https://github.com/yourusername/RNN_Arrhythmia_Classifier.git
cd RNN_Arrhythmia_Classifier
pip install -r requirements.txt
```

## 🚀 Usage

### 1️⃣ Run the Jupyter Notebook
```bash
jupyter notebook RNN_Arrhythmia_Classifier.ipynb
```

### 2️⃣ Run the Python Script
```bash
python RNN_Arrhythmia_Classifier.py
```

## 📈 Training & Evaluation

The training process includes:

- Data loading & preprocessing
- Model building
- Training with callbacks (early stopping, learning rate scheduling)
- Evaluation on the test set

Metrics used include **accuracy**, **precision**, **recall**, and **F1-score**.

## 🔮 Future Improvements

- Integrating Explainable AI (XAI) for model interpretability
- Supporting additional ECG datasets
- Deploying as a web application for real-time ECG classification

## 🤝 Contributing

Pull requests are welcome! If you'd like to contribute, please fork the repository and create a feature branch.

## 📜 License

This project is licensed under the MIT License.

---
**Author:** Your Name  
**Contact:** your.email@example.com
