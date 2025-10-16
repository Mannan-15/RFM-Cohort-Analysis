# Customer Segmentation using RFM and K-Means

This project performs an in-depth analysis of the Online Retail dataset to segment customers into distinct groups. It combines cohort analysis, RFM (Recency, Frequency, Monetary) modeling, and unsupervised machine learning (K-Means clustering) to identify and understand different customer behaviors.

<img width="1268" height="591" alt="image" src="https://github.com/user-attachments/assets/213707f4-7784-4058-8e74-3de6e6059c94" />



## Features

-   **In-depth Cohort Analysis**: Tracks customer retention and average purchase quantity over time to understand long-term user engagement.
-   **RFM Feature Engineering**: Calculates Recency, Frequency, and Monetary values for each customer to quantify their transactional behavior.
-   **Rule-Based Segmentation**: Assigns customers to `Gold`, `Silver`, and `Bronze` tiers based on their cumulative RFM scores.
-   **Unsupervised Clustering**: Applies K-Means clustering to the RFM data to discover natural groupings of customers without predefined rules. The optimal number of clusters is determined using the Elbow Method.
-   **Comparative Analysis**: Compares and visualizes the characteristics of both the rule-based segments and the K-Means clusters to derive actionable business insights.

## Technologies Used

-   **Python 3.x**
-   **Pandas & NumPy**: For data loading, cleaning, and manipulation.
-   **Matplotlib & Seaborn**: For comprehensive data visualization, including heatmaps and line plots.
-   **Scikit-learn**: For feature scaling (`StandardScaler`) and K-Means clustering.

## Project Workflow

1.  **Data Loading & Cleaning**: The Online Retail dataset is loaded, and data is cleaned by handling missing values, duplicates, and invalid entries.
2.  **Cohort Analysis**: Customers are grouped into cohorts based on their first purchase month. Retention rates and average purchase quantities are calculated and visualized in heatmaps.
3.  **RFM Calculation**: Recency, Frequency, and Monetary metrics are calculated for each customer.
4.  **RFM Scoring & Segmentation**: Customers are scored based on RFM quartiles and then segmented into `Gold`, `Silver`, and `Bronze` categories.
5.  **Preprocessing for Clustering**: The RFM values are log-transformed to handle skewness and then standardized using `StandardScaler`.
6.  **K-Means Clustering**: The Elbow Method is used to identify the optimal number of clusters (k=3). A K-Means model is then trained on the preprocessed data.
7.  **Cluster Analysis**: The final clusters are analyzed and compared to the rule-based segments to understand their relative importance and characteristics.

## Setup and Installation

Follow these steps to set up the project locally.

### 1. Clone the repository:
```bash
git clone [https://github.com/Mannan-15/RFM-Cohort-Analysis.git](https://github.com/Mannan-15/RFM-Cohort-Analysis.git)
cd your-repo-name
```

### 2. Download the Dataset:
This project uses the "Online Retail" dataset from the UCI Machine Learning Repository.
-   Download the `Online-Retail.xlsx` file.
-   Place it in the main directory of the project.

### 3. Create a virtual environment (optional but recommended):
```bash
python -m venv venv
source venv/bin/activate  # On Windows, use `venv\Scripts\activate`
```

### 4. Install the required libraries:
```bash
pip install -r requirements.txt
```

## Usage

To run the analysis, execute the Python script or Jupyter Notebook. The script will load the data, perform all preprocessing and analysis steps, and generate visualizations.
```bash
python your_script_name.py
# or open and run the .ipynb file in a Jupyter environment.
```
The output will include printed dataframes and plot windows showing the cohort analysis, RFM distributions, and final cluster comparisons.
