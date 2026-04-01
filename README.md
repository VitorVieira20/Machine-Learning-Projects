# **Machine Learning Journey: Solving Real-World Challenges** 🚀

Welcome to my Machine Learning repository! This space is dedicated to documenting my progress, experiments, and solutions for various data science competitions and real-world datasets. 

The goal of this repository is to showcase a **structured, iterative approach** to machine learning—moving from simple baselines to advanced ensemble techniques.

---

## **Current Projects** 📂

### **1. Titanic - Machine Learning from Disaster (Kaggle)**
* **Status**: Active / Iteration 3
* **Best Score**: **0.79186** (Top 15-20% approx.)
* **Tech Stack**: Python, Pandas, Scikit-learn, Matplotlib/Seaborn.
* **Key Techniques**:
    * **Advanced Feature Engineering**: Group Survival Logic (WCG), Sex-Class interaction mapping, and targeted outlier detection.
    * **Ensemble Modeling**: Moving from a `VotingClassifier` to a sophisticated `StackingClassifier` with non-linear meta-learners.
    * **Error Analysis**: A data-driven approach to identify where the model fails, leading to surgical feature improvements.
* **Data Setup**: Detailed instructions on how to obtain and organize the competition data are available in [**`data/01.md`**](./data/01.md).

> [!TIP]
> Check the `notebooks` folder for the full notebook, where I document the step-by-step evolution from a 0.76 baseline to the current 0.79+ score.

---

## **Tech Stack** 🛠️

* **Language**: Python 3.9+
* **Libraries**: 
    * `Scikit-learn` (Modeling, Scaling, Cross-validation)
    * `Pandas` & `NumPy` (Data Manipulation)
    * `Seaborn` & `Matplotlib` (Exploratory Data Analysis)


---

## **How to Use** 💻

1. **Clone the repo**:
   ```bash
   git clone https://github.com/VitorVieira20/Machine-Learning-Projects.git
   ```
2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```
3. **Run the notebooks**: Open Jupyter or VS Code to explore the `.ipynb` files.