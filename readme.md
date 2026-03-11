
# ⚡ Artificial Neural Network for Power Plant Energy Output Prediction

This project implements an **Artificial Neural Network (ANN)** using **PyTorch** to predict the **electrical energy output of a Combined Cycle Power Plant** based on environmental conditions.

The model is trained on the **Power Plant dataset** and learns the relationship between environmental variables and the plant's energy output.

---

## 📌 Project Overview

Combined Cycle Power Plants generate electricity using both gas and steam turbines. The power output depends on environmental factors such as:

- Ambient Temperature (AT)
- Exhaust Vacuum (V)
- Ambient Pressure (AP)
- Relative Humidity (RH)

In this project, we use a **Deep Learning regression model** to predict the **net hourly electrical energy output (PE)**.

---

## 🧠 Model Architecture

The model is implemented using **PyTorch** and consists of:

Input Layer → Hidden Layers → Output Layer

Example architecture:

```

Input Layer (4 Features)
↓
Fully Connected Layer
↓
ReLU Activation
↓
Hidden Layer
↓
ReLU Activation
↓
Output Layer (1 value: Energy Output)

```

Loss Function: **Mean Squared Error (MSE)**  
Optimizer: **Adam Optimizer**

---

## 📂 Project Structure

```

ANN-PowerPlant-Prediction
│
├── ANN for Regression.ipynb   # Model training notebook
├── Powerplant.csv             # Dataset
├── best_model.pt              # Saved trained model
├── README.md                  # Project documentation
└── requirements.txt           # Python dependencies

````

---

## 📊 Dataset Information

The dataset contains **9568 samples** with the following features:

| Feature | Description |
|------|------|
| AT | Ambient Temperature |
| V | Exhaust Vacuum |
| AP | Ambient Pressure |
| RH | Relative Humidity |
| PE | Electrical Energy Output (Target) |

Dataset Source: **Combined Cycle Power Plant Dataset**

---

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/your-username/ANN-PowerPlant-Prediction.git
cd ANN-PowerPlant-Prediction
````

Install required libraries:

```bash
pip install -r requirements.txt
```

---

## ▶️ How to Run

Run the Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```
ANN for Regression.ipynb
```

Steps inside the notebook:

1. Load dataset
2. Data preprocessing
3. Train-test split
4. Build ANN model
5. Train the model
6. Evaluate performance
7. Save trained model

---

## 📈 Model Training

Training process includes:

* Data normalization
* Batch training
* Loss monitoring
* Model checkpoint saving

The best performing model is saved as:

```
best_model.pt
```

---

## 📉 Evaluation Metrics

Model performance is evaluated using:

* Mean Squared Error (MSE)
* Training Loss
* Validation Loss

---

## 🛠 Technologies Used

* Python
* PyTorch
* NumPy
* Pandas
* Matplotlib
* Scikit-learn
* Jupyter Notebook

---

## 🚀 Future Improvements

Possible improvements for the project:

* Hyperparameter tuning
* Model architecture optimization
* Deployment using Flask or FastAPI
* Creating a prediction web app
* Adding cross-validation

---

## 👨‍💻 Author

**Sovan Barik**

AI / Machine Learning Enthusiast
Focused on Deep Learning, Neural Networks, and AI Research.

---

⭐ If you like this project, consider giving it a **star on GitHub**.

````

---



This `README.md` provides a comprehensive overview of your ANN regression project, detailing the dataset, model architecture, training process, and evaluation metrics. The `requirements.txt` lists all necessary libraries for running the project. You can customize the GitHub repository URL and author information as needed.