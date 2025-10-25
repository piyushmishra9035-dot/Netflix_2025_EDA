# Netflix 2025 User Behavior Analysis

**Project Type:** Exploratory Data Analysis (EDA)  
**Tools Used:** Python, Pandas, Seaborn, Matplotlib  
**Dataset:** [Netflix 2025: User Behavior Dataset (210K+ records)](https://www.kaggle.com/datasets/username/netflix-2025)  

---

## **Project Overview**
This project analyzes Netflix user behavior for the year 2025.  
The dataset includes 210,000+ records and provides information about users’ demographics, subscription plans, monthly spending, device usage, and activity status.

---

## **Objectives**
1. Explore basic user demographics (age, gender, country, city).  
2. Analyze subscription plans and monthly spend patterns.  
3. Examine active vs inactive users across different age groups.  
4. Identify high-value users based on spending and subscription type.  
5. Visualize insights through plots for better understanding.

---

## **Steps Performed**
1. **Data Cleaning**
   - Handled missing values using median (numeric) and mode (categorical).  
   - Converted date columns (`subscription_start_date`, `created_at`) to `datetime`.  

2. **Exploratory Data Analysis**
   - **Gender Distribution:** Countplot of Male vs Female users.  
   - **Average Age by Gender:** Barplot showing mean age by gender.  
   - **Top Countries:** Users distribution across countries.  
   - **Monthly Subscriptions:** Lineplot showing subscription trends over time.  
   - **Subscription Plans vs Spend:** Boxplots to visualize spending per plan.  
   - **Device Usage:** Countplot showing most used devices.  
   - **Age Group vs Monthly Spend:** Bubble plot showing spend patterns and active users.  

---

## **Key Insights**
- Majority of users are from **USA** and between **19–45 years old**.  
- **Premium+ subscribers** spend the highest on average.  
- Active users tend to spend more than inactive users.  
- Laptops and desktops are the most commonly used devices.  
- Age group `31-45` contributes the most to revenue.  

---

## **Files Included**
- `Netflix_2025_EDA.ipynb` → Jupyter Notebook with all analysis steps and visualizations.  
- `sample_data.csv` → Sample dataset (full dataset can be downloaded from Kaggle).  

---

## **How to Use**
1. Clone the repository:
```bash
git clone https://github.com/yourusername/Netflix_2025_EDA.git
