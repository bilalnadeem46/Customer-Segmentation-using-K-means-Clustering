# 🛍️ Customer Segmentation using K-Means Clustering

> An unsupervised machine learning project that segments mall customers into distinct groups based on their purchasing behaviour, enabling targeted marketing strategies.

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.0+-orange.svg)
![Pandas](https://img.shields.io/badge/Pandas-2.0+-150458.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)
![Status](https://img.shields.io/badge/Status-Completed-success.svg)

---

## 📌 Project Overview

This project applies the **K-Means clustering algorithm** to segment 200 mall customers into meaningful groups based on their **Annual Income** and **Spending Score**. Customer segmentation helps businesses:

- 🎯 Target the right customers with the right offers
- 💰 Identify high-value customer segments
- 📈 Optimize marketing budgets
- 🤝 Improve customer retention strategies

This was completed as **Task 3** of the Data Science Internship at **Arch Technologies**.

---

## 📂 Dataset

**Mall Customer Segmentation Dataset** — sourced from Kaggle.

🔗 [Download Dataset](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python)

| Feature | Type | Description |
|---------|------|-------------|
| `CustomerID` | Integer | Unique customer identifier |
| `Gender` | Categorical | Male / Female |
| `Age` | Integer | Age of customer (18–70) |
| `Annual Income (k$)` | Integer | Annual income in thousands of dollars |
| `Spending Score (1-100)` | Integer | Score assigned by the mall based on customer behaviour |

**Size:** 200 rows × 5 columns | **Missing values:** None

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| **Python 3** | Core programming language |
| **Pandas** | Data manipulation |
| **NumPy** | Numerical computing |
| **Matplotlib & Seaborn** | Data visualization |
| **Scikit-learn** | K-Means clustering & evaluation |
| **Jupyter Notebook** | Development environment |

---

## 🚀 Getting Started

### Prerequisites

Make sure you have Python 3.8+ installed.

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/Customer-Segmentation.git
   cd Customer-Segmentation
   ```

2. **Install dependencies**
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```

3. **Download the dataset** from [Kaggle](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python) and place `Mall_Customers.csv` in the project root.

4. **Run the notebook**
   ```bash
   jupyter notebook Customer_Segmentation.ipynb
   ```

---

## 📊 Methodology

The project follows a structured machine learning pipeline:

```
Load Data → EDA → Feature Selection → Scaling →
Elbow Method → Silhouette Score → Train K-Means →
Visualize → Interpret Clusters
```

### Step-by-Step Workflow

1. **Data Loading** — Import the dataset using Pandas
2. **EDA** — Check for missing values and visualize feature distributions
3. **Feature Selection** — Select Annual Income and Spending Score
4. **Feature Scaling** — Standardize features using `StandardScaler`
5. **Optimal K Detection** — Use the Elbow Method (WCSS)
6. **Validation** — Confirm optimal K using Silhouette Score
7. **Model Training** — Fit K-Means with K = 5
8. **Visualization** — Plot clusters with centroids
9. **Interpretation** — Profile each customer segment

---

## 📈 Results

### Optimal K Selection

The **Elbow Method** and **Silhouette Score** both confirmed **K = 5** as the optimal number of clusters.

| K | Silhouette Score |
|---|------------------|
| 2 | 0.3973 |
| 3 | 0.4666 |
| 4 | 0.4943 |
| **5** | **0.5547 ⭐** |
| 6 | 0.5138 |
| 7 | 0.5020 |

### Cluster Profiles

| Cluster | Avg Age | Avg Income (k$) | Avg Spending Score | Profile |
|:-------:|:-------:|:---------------:|:------------------:|---------|
| 0 | 42.7 | 55.3 | 49.5 | Standard Customers |
| 1 | 32.7 | 86.5 | 82.1 | **Premium Target ⭐** |
| 2 | 25.3 | 25.7 | 79.4 | Young Impulsive Spenders |
| 3 | 41.1 | 88.2 | 17.1 | Wealthy but Cautious |
| 4 | 45.2 | 26.3 | 20.9 | Budget-Conscious |

---

## 💡 Business Insights

| Cluster | Marketing Strategy |
|---------|-------------------|
| **Premium Target** | VIP membership programs, premium products |
| **Young Impulsive Spenders** | Trendy products, social media campaigns |
| **Wealthy but Cautious** | High-value bundle offers, exclusive discounts |
| **Standard Customers** | Loyalty rewards, general promotions |
| **Budget-Conscious** | Value deals, essential goods promotions |

> 🎯 **Key Takeaway:** Cluster 1 (high income + high spending) represents the most valuable customers and should be the primary focus of premium marketing initiatives.

---

## 📁 Project Structure

```
Customer-Segmentation/
│
├── Customer_Segmentation.ipynb    # Main notebook with full implementation
├── Mall_Customers.csv             # Dataset (download separately)
├── README.md                      # Project documentation
└── images/                        # Visualization outputs
    ├── distributions.png
    ├── elbow_method.png
    └── clusters.png
```

---

## 🧠 Key Learnings

- ✅ Applied unsupervised learning to a real-world business problem
- ✅ Used the Elbow Method and Silhouette Score for optimal cluster validation
- ✅ Performed feature scaling for distance-based algorithms
- ✅ Created interpretable customer personas from raw data
- ✅ Translated technical clusters into actionable marketing strategies

---

## 🔮 Future Improvements

- [ ] Include `Age` and `Gender` as additional clustering features
- [ ] Compare K-Means with **DBSCAN** and **Hierarchical Clustering**
- [ ] Build an interactive **Streamlit dashboard** for cluster exploration
- [ ] Apply **PCA** for dimensionality reduction and 3D visualization
- [ ] Deploy the model as an API for real-time customer scoring

---

## 👤 Author

**Your Name**

- 🌐 LinkedIn: [your-linkedin-profile](https://linkedin.com/in/your-profile)
- 📧 Email: your.email@example.com
- 💼 GitHub: [@your-username](https://github.com/your-username)

---

## 🙏 Acknowledgements

- **Arch Technologies** — for the internship opportunity
- **Kaggle & vjchoudhary7** — for providing the dataset
- **Scikit-learn community** — for the excellent ML library

---

## 📜 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

<p align="center">
  ⭐ If you found this project helpful, please consider giving it a star! ⭐
</p>
