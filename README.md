# OIBSIP_DataAnalytics_Task2

## Customer Segmentation Analysis Using K-Means Clustering

### Objective
The objective of this project is to segment customers into meaningful groups based on their purchasing behaviour. Customer segmentation helps businesses understand different types of customers and develop more targeted marketing strategies.

### Tools & Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

### Dataset
An e-commerce transaction dataset is used for this customer segmentation analysis.

The original dataset is larger than GitHub's browser upload limit, so it is not included directly in this repository. The complete analysis and processing steps are available in the Jupyter Notebook.

### Steps Performed

1. **Data Loading and Inspection**
   - Loaded the e-commerce transaction dataset
   - Inspected dataset structure and columns
   - Checked missing values and inconsistent data

2. **Data Cleaning**
   - Handled missing values
   - Removed invalid or unnecessary records
   - Prepared customer transaction data for analysis

3. **Customer Behaviour Analysis**
   - Analysed customer purchasing behaviour
   - Calculated important customer-level metrics

4. **RFM Analysis**
   - Recency: How recently a customer purchased
   - Frequency: How frequently a customer purchased
   - Monetary: How much a customer spent

5. **Feature Selection**
   - Selected Recency, Frequency, and Monetary values as behavioural features for customer clustering

6. **Feature Standardisation**
   - Standardised the selected features using StandardScaler
   - Ensured features with different scales contributed appropriately to clustering

7. **Elbow Method**
   - Applied the Elbow Method to determine an appropriate number of clusters
   - Analysed Within-Cluster Sum of Squares (WCSS) for different values of K

8. **K-Means Clustering**
   - Applied the K-Means clustering algorithm
   - Assigned customers to different clusters based on purchasing behaviour

9. **Cluster Visualisation**
   - Created scatter plots to visualise customer clusters using different feature combinations

10. **Cluster Profiling**
    - Calculated average Recency, Frequency, and Monetary values for each cluster
    - Compared customer behaviour across clusters
    - Analysed the number of customers in each cluster

11. **Marketing Insights**
    - Interpreted each customer segment
    - Identified opportunities for targeted marketing and customer retention strategies

### Outcome
The analysis successfully demonstrates how K-Means clustering and RFM analysis can be used to divide customers into meaningful behavioural segments. These segments can help businesses identify valuable customers, improve customer retention, personalise marketing campaigns, and make better data-driven decisions.

### Files in this Repository
- `Customer_Segmentation.ipynb` – Complete customer segmentation analysis
- `README.md` – Project documentation

### Internship
This project was completed as part of the **Oasis Infobyte Data Analytics Internship (OIBSIP)**.

### Author
**Janvi Chavda**
