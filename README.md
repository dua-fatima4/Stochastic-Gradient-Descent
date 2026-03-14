# **Stochastic Gradient Descent (SGD) From Scratch vs Scikit-Learn**

This project demonstrates how Stochastic Gradient Descent (SGD) works internally by implementing it from scratch and comparing it with the implementation provided in scikit-learn.

The project includes:

- Linear Regression using Scikit-Learn  
- Custom Stochastic Gradient Descent Regressor  
- Comparison with Scikit-Learn SGDRegressor  
- Performance evaluation using R² Score  

---

## **📂 Dataset**

The dataset used in this project is the Diabetes Dataset from Scikit-Learn.

from sklearn.datasets import load_diabetes

### **Dataset Details**

Samples: 442  

Features: 10  

Target: Disease progression measure  

Dataset shape:

X shape: (442, 10)  
y shape: (442,)

---

## **🚀 Part 1 — Linear Regression (Scikit-Learn)**

We first trained a baseline model using Linear Regression.

from sklearn.linear_model import LinearRegression

### **Results**

**Intercept:**

151.8833

**Coefficients:**

[ -9.15865318 -205.45432163 516.69374454 340.61999905 -895.5520019 561.22067904 153.89310954 126.73139688 861.12700152 52.42112238]

**R² Score:**

0.4399

This model acts as a reference benchmark.

---

## **🔥 Part 2 — Stochastic Gradient Descent (From Scratch)**

A custom class SGDRegressor was implemented to understand how Stochastic Gradient Descent updates parameters.

### **Key Idea**

Unlike Batch Gradient Descent, SGD updates the model after every single training example.

Update rule:


θ = θ − α × (∂L / ∂θ)


Where:

θ = model parameters  

α = learning rate  

L = loss function (Mean Squared Error)

---

## **⚙️ Hyperparameters Used**

Learning Rate: 0.01  

Epochs: 50  

---

## **🧮 Training Results**

**Intercept:**

144.163

**Coefficients:**

[ 56.4651 -74.0936 356.3619 249.1237 16.7755 -27.2438 -173.5151 131.5902 315.5040 130.7215 ]

**Training Time:**

0.788 seconds

**R² Score:**

0.4311

The custom SGD implementation achieves performance close to the baseline Linear Regression model.

---

## **📊 Part 3 — Scikit-Learn SGDRegressor**

We also trained a model using the built-in SGDRegressor from scikit-learn.

from sklearn.linear_model import SGDRegressor

### **Hyperparameters**

max_iter = 100  

learning_rate = 'constant'  

eta0 = 0.01  

### **Result**

**R² Score:**

0.4293
