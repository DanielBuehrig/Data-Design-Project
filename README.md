# Grocery Inventory Clustering

## Repository layout

- `data/food.csv` - raw dataset
- `notebooks/grocery_inventory_analysis.ipynb` - automated analysis
- `outputs/` - generated figures and tables (created when the notebook runs)
- `requirements.txt` - Python dependencies

## Setup in VS Code

1. Install the Microsoft Python and Jupyter extensions.
2. Open the repository folder in VS Code.
3. In a terminal, create an environment: `python -m venv .venv`
4. Activate it and install dependencies: `python -m pip install -r requirements.txt`
5. Open the notebook and select the `.venv` Python kernel in the upper-right corner.
6. Use **Run All**.

The notebook searches for `food.csv` beside the notebook, in `data/`, or one folder above.

# Contribution Log

## Project: Wellness Inventory Grocery Analysis
## Group: 3? | Course: Introduction to Data Mining

### 1. Contribution Log
Daniel Buehrig: Developer

### 2. Version Control & Infrastructure
* **Primary Communication Platform:**
* **Weekly Sync Time:** Saturday
* **GitHub Repository Link:** https://github.com/DanielBuehrig/Data-Design-Project

### 3. Workflow Documentation
* **Python Workflow Overview:** This project implements a fully automated unsupervised learning pipeline for grocery inventory analysis. The workflow begins with raw nutritional data and progresses through data profiling, dimensionality reduction, clustering, validation, and business interpretation.
* **Key Annotations:**
  * **Feature Standardization:** Nutritional features exist on different scales (for example, calories, water content, and fiber). Standardization was applied using z-score normalization so that no single feature dominated the clustering process.
  * **Principal Component Analysis:** PCA was used to reduce eight nutritional features into two principal components while preserving the majority of variance in the dataset.
  * **K-Means Clustering:** k-Means was used to identify product groups based on nutritional similarity. The Elbow Method was applied for values of k ranging from 2 to 10.
* **Known Limitations:**
  * **Category Labels Are Not Ground Truth:** The model clusters products using nutritional information rather than grocery category labels. Products with identical labels may have very different nutritional profiles.

    **Impact:** Lower cluster purity relative to source categories does not necessarily indicate poor clustering quality.
    
  * **Inventory Information Only**: The model considers only nutritional measurements.

    The following factors were not included:
     * Product price
     * Sales volume
     * Customer demand
     * Brand information
     * Shelf location
   
    **Impact**: Recommendations represent nutritional structure only and should not be interpreted as complete business decisions.
    
  * **k-means Assumptions:** k-Means assumes cluster shapes that may not perfectly represent real-world food distributions.

    **Impact:** Some overlap between clusters is expected.
    
  * **Wellness Gap Analysis:** Wellness-gap identification relies on keyword matching in product descriptions.

    Examples include:
      * Low Fat
      * Lean
      * Sugar Free
      * Whole Grain
        
    **Impact:** Results should be interpreted as exploratory indicators rather than definitive health classifications.
    
  * **Information Loss from PCA:** Although PCA retained most variance, some information is necessarily lost during dimensionality reduction.
  
    **Impact:** PCA visualizations provide simplified views of inventory structure and should be interpreted alongside the full dataset.


    
### 4. Agreement and Attestation
Member: Daniel Buehrig, Date: 12/5/2026
