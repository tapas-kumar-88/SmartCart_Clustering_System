# SmartCart Clustering System

## About the Project
**SmartCart Clustering System** is a machine learning-based customer segmentation project designed to analyze and categorize consumers based on their purchasing behavior and demographic profiles. By leveraging clustering algorithms, the system identifies distinct groups of customers, allowing for a deeper understanding of market segments and consumer needs.

## The Problem It Solves
Modern businesses often struggle with a "one-size-fits-all" approach to marketing, which leads to inefficient spending and low customer engagement. SmartCart solves this by:
- **Targeted Marketing:** Identifying high-value customers for premium offers.
- **Resource Allocation:** Focusing marketing efforts on segments likely to respond.
- **Improved Customer Experience:** Personalizing interactions based on family structure, income, and spending habits.

## System Architecture & Workflow
The system follows a standard data science pipeline:

1.  **Data Ingestion:** Loads customer data from `smartcart_customers.csv`.
2.  **Data Preprocessing:** 
    - Handles missing values (e.g., in Income).
    - Removes outliers to improve cluster quality.
3.  **Feature Engineering:** Extracts meaningful insights such as:
    - **Age:** Derived from birth year.
    - **Total Spending:** Aggregated across multiple product categories (Wines, Fruits, Meat, etc.).
    - **Household Composition:** Combined variables for kids and teens at home.
    - **Customer Tenure:** Calculating how long a person has been a customer.
4.  **Feature Scaling:** Uses `StandardScaler` to normalize data for the clustering algorithm.
5.  **Clustering (K-Means):** 
    - Uses the **Elbow Method** to determine the optimal number of clusters.
    - Groups customers into distinct segments.
6.  **Dimensionality Reduction (PCA):** Reduces features to 3D for intuitive visualization of the clusters.
7.  **Analysis & Visualization:** Provides detailed profiles for each cluster using `matplotlib` and `seaborn`.

## Tech Stack
- **Language:** Python
- **Data Manipulation:** Pandas, NumPy
- **Machine Learning:** Scikit-learn
- **Visualization:** Matplotlib, Seaborn

## How to Run the Code

### Prerequisites
Ensure you have Python installed. It is recommended to use a virtual environment.

### Installation
1.  **Install Dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

### Execution
2.  **Run the Analysis:**
    Open and run the Jupyter Notebook:
    ```bash
    jupyter notebook smartcart.ipynb
    ```
    Or run it in your favorite IDE (VS Code, PyCharm, etc.).

## Project Structure
- `smartcart.ipynb`: Main analysis and modeling notebook.
- `smartcart_customers.csv`: Dataset containing customer records.
- `requirements.txt`: List of necessary Python libraries.
- `README.md`: Project documentation.
- `SmartCart Clustering System.pdf`: Detailed project report.
