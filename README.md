# 📊 Customer Segmentation Using K-Means

An unsupervised Machine Learning application that segments customers into distinct groups based on their **Monthly Income** and **Spending Score**. Built with **scikit-learn**, **Pandas**, **Matplotlib**, and **Gradio**, it provides real-time cluster predictions alongside dynamic scatter plot visualizations.

## ✨ Features

- **Feature Standardization:** Normalizes `Monthly_Income` and `Spending_Score` using `StandardScaler` prior to clustering.
- **K-Means Clustering:** Trains a `KMeans` model (`n_clusters=3`, `random_state=42`) to group customers into 3 segments and inverse-transforms cluster centers back to the original feature scale.
- **Interactive Gradio Interface:** Accepts custom **Monthly Income** and **Spending Score** inputs (`gr.Number`) and returns the predicted cluster (`gr.Textbox`) with public link sharing (`share=True`).
- **Dynamic Cluster Visualization:** Generates a `Matplotlib` scatter plot (`gr.Plot`) displaying existing customer clusters (`viridis` colormap), cluster centroids (`x` markers), and the newly queried customer (`*` red star marker).

## 🛠️ Tech Stack

- **Machine Learning:** `scikit-learn` (`KMeans`, `StandardScaler`)
- **Data Processing:** `pandas`
- **Visualization:** `matplotlib`
- **Frontend UI:** `gradio` (`gr.Interface`)

## 📂 Dataset Format

The notebook expects a CSV file (`kmeans_customer_dataset.csv`) containing at least the following columns:

| Monthly_Income | Spending_Score |
| :---: | :---: |
| 15 | 39 |
| 81 | 81 |
| ... | ... |

*(Note: Update the file path in `pd.read_csv()` if running locally outside `/content/`.)*

## 🚀 Getting Started

### 1. Prerequisites
- Python 3.8+ or Google Colab

### 2. Installation

Install the required dependencies:

```bash
pip install pandas matplotlib scikit-learn gradio
