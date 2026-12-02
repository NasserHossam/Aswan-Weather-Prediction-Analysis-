# ☀️ Solar Power Forecasting & Weather Pattern Analysis (Aswan, Egypt)

📌 **Project Overview**

This course project explores historical weather data from **Aswan, Egypt**, one of the highest solar radiation regions in the world, and compares several classifiers. Solar forecasting matters for **grid stability, energy planning, and renewable energy integration**.

> **Important note on the target:** in `Project.ipynb` the classification target (`Temp_Bin`) is the average temperature (`AvgTemperture`) cut into Low / Medium / High bins (cut points 70 and 85). `AvgTemperture` is also left in the feature set, so the models can read the answer from a feature. The accuracies below therefore mostly show how well each model recovers that binning, **not** how well it forecasts solar power output. The notebook also contains a separate regression on the `Solar(PV)` column. A fair solar-output experiment would remove `AvgTemperture` from the features; this has not been re-run.

The project applies a **complete data science pipeline**, including preprocessing, statistical validation, dimensionality reduction, and multiple machine learning models, with a strong emphasis on **model comparison and interpretability**.

---

## 🧠 Objectives
- Analyze the relationship between meteorological factors and solar power output  
- Apply statistical tests to validate feature significance  
- Reduce dimensionality using **PCA, LDA, and SVD**  
- Train and compare multiple **machine learning and neural network models**  
- Compare the accuracy of the models on the temperature-category target  

---

## 📂 Dataset Description
- **Location:** Aswan, Egypt  
- **Total Records:** 398  
- **Features:**
  - Date  
  - Average Temperature  
  - Dew Point  
  - Humidity  
  - Wind Speed  
  - Atmospheric Pressure  
- **Classification target:**
  - Temperature category (Low / Medium / High), derived from Average Temperature  
- **Other column:** Solar Power Output (`Solar(PV)`), used in the regression part only

---

## ⚙️ Methodology

### 1️⃣ Data Preprocessing
- Missing value verification (none found)  
- Outlier handling using box plots  
- Min-Max normalization (Wind & Pressure)  
- Feature binning:
  - Temperature → Low / Medium / High  
  - Humidity → Low / Medium / High  
- Label encoding for categorical features  

---

### 2️⃣ Statistical Analysis
The following statistical tests were applied to validate feature relevance:

- **Chi-Square Test** → Dependency between temperature and solar output  
- **ANOVA** → Differences in solar output across humidity levels  
- **T-Test & Z-Test** → Sample representativeness  

✅ Strong correlations were found between **Temperature, Pressure, Humidity**, and solar output.

---

### 3️⃣ Feature Reduction
- **PCA (Principal Component Analysis):**
  - First 2 components explain ~66.4% of total variance  
- **LDA (Linear Discriminant Analysis):**
  - Maximizes class separability  
- **SVD (Singular Value Decomposition):**
  - Extracts latent weather patterns  

---

### 4️⃣ Machine Learning Models
Models were trained using an **80/20 train-test split** (about 80 test rows, so each 1.25% step is one row); the notebook also runs cross-validation:

- Naive Bayes (Gaussian)
- Decision Tree (Entropy – ID3 / C4.5)
- K-Nearest Neighbors (Manhattan Distance)
- Feed-Forward Neural Network (FFNN)
- Recurrent Neural Network (RNN)
- PCA / LDA / SVD based classifiers

---

## 📊 Results Summary

| Model | Test accuracy (target = temperature category) |
|------|---------|
| **Decision Tree (Entropy)** | **98.75%** ✅ |
| FFNN | 97.50% |
| RNN | 96.25% |
| KNN | 93.75% |
| SVD-Based Classifier | 92.50% |
| LDA Classifier | 92.50% |
| Naive Bayes | 90.00% |
| PCA Classifier | 83.75% |

🔍 **Key Insight:**  
The **Decision Tree (Entropy)** model scored highest. Because the target is a binned version of one of the input features, high scores are expected and should not be read as solar-forecasting performance. The test set is small (about 80 rows), so differences of a few points are not meaningful.

---

## 🏆 Key Contributions
- Built a full preprocessing, statistical-testing and dimensionality-reduction pipeline on Aswan weather data  
- Compared classical and neural classifiers on the same split  
- Applied statistical tests (Chi-Square, ANOVA, T-test, Z-test) to the features  

---

## 🚀 Future Work
- Remove `AvgTemperture` from the features (or use a target not derived from a feature) and re-run the comparison  
- Expand dataset to multiple years for seasonal analysis  
- Transition from classification to **solar power regression (kW prediction)**  
- Implement **hybrid CNN–LSTM models**  
- Deploy the model on **IoT edge devices** (e.g., Raspberry Pi) for real-time forecasting  

---

## ▶️ How to Run

```bash
pip install -r requirements.txt
jupyter notebook Project.ipynb
```

The dataset `AswanData_weatherdata.csv` is in the repo root, next to the notebook.

## 🛠️ Technologies Used
- Python  
- NumPy, Pandas  
- Scikit-learn  
- Matplotlib, Seaborn  
- TensorFlow / Keras  

---

## 📅 Project Timeline
- **Phase I:** Data preprocessing, visualization, and feature reduction  
- **Phase II:** Model implementation and evaluation  

---

## 📧 Contact
For questions or feedback:

📩 **Email:** nasserhossam14@gmail.com
