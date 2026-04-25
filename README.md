# 🚢 Titanic Survival Prediction Model

## 📌 Project Overview

This project builds a simple predictive model using the Titanic dataset to predict whether a passenger survived or not. The model is implemented using Python and Scikit-learn.

---

## 📊 Dataset

* Dataset: Titanic Dataset
* Source: Kaggle
* The dataset contains information about passengers such as age, gender, class, fare, etc.

---

## ⚙️ Approach

1. **Data Loading**

   * Loaded dataset using pandas

2. **Data Preprocessing**

   * Handled missing values (Age, Embarked)
   * Dropped unnecessary columns (Cabin, Name, Ticket, PassengerId)
   * Converted categorical variables (Sex, Embarked) into numeric format

3. **Feature Selection**

   * Selected relevant features for prediction

4. **Train-Test Split**

   * Split dataset into training (80%) and testing (20%)

5. **Model Training**

   * Used Logistic Regression model

6. **Prediction**

   * Predicted survival on test data

7. **Evaluation**

   * Evaluated using Accuracy and Confusion Matrix

---

## 📈 Model Performance

* **Accuracy:** ~81%

### Confusion Matrix:

```
[[90 15]
 [19 55]]
```

---

## 🔍 Observations

* Female passengers had higher survival chances
* Passengers in higher class (Pclass) survived more
* Age and fare influenced survival probability

---

## ✅ Conclusion

The Logistic Regression model achieved good accuracy (~81%) and can effectively predict passenger survival. The model can be further improved using advanced algorithms like Random Forest or Gradient Boosting.

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn

---

## 🚀 How to Run

```bash
python Titanic.py
```

---

## 👨‍💻 Author

* Meet Darji
