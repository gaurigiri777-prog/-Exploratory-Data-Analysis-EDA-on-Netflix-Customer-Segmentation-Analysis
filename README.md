# 🎬 Netflix Customer Segmentation Analysis

![Python](https://img.shields.io/badge/Python-3.10-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-green)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-orange)
![Seaborn](https://img.shields.io/badge/Seaborn-EDA-red)

---

<img width="1672" height="941" alt="EDA nteflix cover" src="https://github.com/user-attachments/assets/7ccddb1f-7f23-4163-b9fc-b53d2d7937ab" />


## 🔗 Quick Navigation

- 📊 [Dashboard Overview](#-dashboard-overview)
- 📈 [Key Findings](#-key-findings)
- 📂 [Dataset Information](#-dataset-information)
- 📄 [Dataset Documentation](dataset_description.md)
- 🚀 [Future Improvements](#-future-improvements)

---

# 📌 Project Overview

This project performs an Exploratory Data Analysis (EDA) on Netflix customer data to uncover customer behavior patterns, viewing habits, subscription preferences, and content interests.

The objective is to segment customers based on demographics and usage behavior, helping understand:

✔ Age distribution of users  
✔ Gender-based viewing patterns  
✔ Subscription plan engagement  
✔ Genre preferences across customer groups  
✔ Profile sharing behavior  
✔ Customer segmentation opportunities

---

# 📂 Dataset Information

The dataset contains Netflix customer information including:

| Feature | Description |
|----------|------------|
| Age | Customer Age |
| Gender | Male/Female |
| Subscription Type | Basic, Standard, Premium |
| Avg Watch Time Per Day | Daily viewing hours |
| Watch Hours | Monthly watch hours |
| Favorite Genre | Preferred content genre |
| Number of Profiles | Profiles created in account |

---

## 📖 Detailed Dataset Documentation

This project includes comprehensive dataset documentation covering:

- Business Context
- Dataset Features
- Exploratory Analysis Areas
- Key Findings
- Business Challenges
- Recommendations
- Conclusion

📄 **Read Full Documentation:** [dataset_description.md](dataset_description.md)

---

# 🎯 Business Problem

Streaming platforms need to understand customer behavior to:

- Improve content recommendations
- Increase user engagement
- Design targeted marketing campaigns
- Optimize subscription offerings
- Reduce customer churn

This analysis aims to generate actionable insights from customer viewing behavior.

---

# 🛠 Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

---

# 🔍 Exploratory Data Analysis Workflow

## 1️⃣ Data Understanding

- Dataset Inspection
- Shape Analysis
- Data Types Review
- Missing Value Check
- Unique Value Analysis

### Screenshot

<img width="1569" height="749" alt="data set " src="https://github.com/user-attachments/assets/db6e4d9a-b726-49d5-b5da-949dc41965b9" />


---

## 2️⃣ Age Distribution Analysis

Understanding customer age demographics.

### Visualization

- Histogram
- KDE Curve

### Key Insight

Most customers belong to the young and middle-age segments, indicating Netflix's strong appeal among working-age audiences.

### Screenshot

<img width="906" height="525" alt="Age distribution analysis" src="https://github.com/user-attachments/assets/d58c5da7-8c2e-4abf-8dde-f0f5ea04ded7" />


---

## 3️⃣ Gender Distribution Analysis

Analyzing customer distribution by gender.

### Visualization

- Countplot

### Key Insight

The customer base is relatively balanced across genders.

### Screenshot

<img width="1061" height="454" alt="gender distribution" src="https://github.com/user-attachments/assets/b20f14fd-e540-4382-98df-9ef82d4fb916" />


---

## 4️⃣ Subscription Plan Analysis

Investigating viewing behavior across subscription tiers.

### Metrics

- Average Daily Watch Time
- Monthly Watch Hours

### Visualizations

- Bar Charts

### Key Insight

Viewing behavior remains relatively consistent across subscription plans.

Premium users show slightly higher monthly watch hours.

### Screenshot

<img width="493" height="719" alt="image" src="https://github.com/user-attachments/assets/eb4a30c2-fde0-41b6-8f9f-9bdda514813f" />


---

## 5️⃣ Genre Popularity Analysis

Identifying the most preferred genres among customers.

### Visualization

- Horizontal Countplot

### Key Insight

Drama emerges as the most popular genre while Comedy shows comparatively lower preference.

### Screenshot

<img width="755" height="425" alt="genre " src="https://github.com/user-attachments/assets/71b3e927-3dac-441a-b243-8346da1cf40c" />


---

## 6️⃣ Genre Preference by Age Group

Analyzing how content interests vary across age segments.

### Visualization

- Heatmap

### Key Insight

Genre preferences remain diverse across all age groups, with slight variations in content consumption patterns.

### Screenshot

<img width="857" height="427" alt="genre pref" src="https://github.com/user-attachments/assets/82da1a85-b0ff-43f7-9f14-246e6d7e961d" />

---

## 7️⃣ Monthly Engagement Analysis

Measuring customer engagement through watch hours.

### Visualization

- Average Watch Hours by Subscription Type

### Key Insight

Premium subscribers exhibit marginally higher engagement levels.

### Screenshot

<img width="601" height="420" alt="monthly analysis" src="https://github.com/user-attachments/assets/d285f388-0d0f-4d9c-b1d0-8c41839fb743" />

---

## 8️⃣ Profile Usage Analysis

Understanding account sharing and profile utilization.

### Metrics

- Mean Profiles
- Median Profiles
- Maximum Profiles

### Visualization

- Average Profiles by Subscription Type

### Key Insight

Premium plans tend to support higher profile utilization compared to other subscription tiers.

### Screenshot

<img width="683" height="410" alt="profile" src="https://github.com/user-attachments/assets/a2ae9b96-8bf6-45d9-8bb2-6defd163adef" />

---

## 9️⃣ Gender vs Genre Analysis

Exploring content preferences across genders.

### Visualizations

- Heatmap
- Stacked Bar Chart

### Key Insight

Genre preferences vary slightly across genders, though overall viewing interests remain diverse.

### Screenshot

<img width="984" height="524" alt="gender vs genre 2" src="https://github.com/user-attachments/assets/73e161f3-4f49-4756-a855-8093d30cd1a3" />


<img width="769" height="427" alt="gender vs genre" src="https://github.com/user-attachments/assets/162c6c01-42bd-4aff-8d98-267b5a3e370a" />

---

# 📈 Key Findings

### 👥 Customer Demographics

- Majority of users belong to younger and middle-age groups.
- Gender distribution is balanced.

### 📺 Viewing Behavior

- Subscription type has limited influence on daily viewing behavior.
- Premium users show slightly higher monthly engagement.

### 🎭 Content Preferences

- Drama is the most preferred genre.
- Comedy receives comparatively lower engagement.

### 👨‍👩‍👧 Profile Utilization

- Premium subscribers maintain more profiles on average.
- Indicates family and shared-account usage patterns.

### 📊 Customer Segmentation Opportunities

Potential segments include:

1. Heavy Viewers
2. Casual Viewers
3. Family Users
4. Genre-Focused Users
5. Premium Engagement Users

---

# 🚀 Future Improvements

- Customer Clustering using K-Means
- RFM Analysis
- Churn Prediction
- Recommendation System
- Power BI Dashboard
- Tableau Dashboard
- Machine Learning-Based Segmentation

---

# 📁 Project Structure

```text
Netflix-Customer-Segmentation/
│
├── data/
│   └── netflix_customers.csv
│
├── notebooks/
│   └── EDA_on_Customer_Segmentation.ipynb
│
├── screenshots/
│   ├── dataset_overview.png
│   ├── age_distribution.png
│   ├── gender_distribution.png
│   ├── subscription_analysis.png
│   ├── genre_distribution.png
│   ├── genre_age_heatmap.png
│   ├── engagement_analysis.png
│   ├── profile_analysis.png
│   └── gender_genre_analysis.png
│
├── README.md
│
└── requirements.txt
```

---

# ⚙ Installation

```bash
git clone https://github.com/yourusername/netflix-customer-segmentation.git

cd netflix-customer-segmentation

pip install -r requirements.txt
```

---

# 📦 Requirements

```txt
pandas
numpy
matplotlib
seaborn
jupyter
```

---

# 📜 License

This project is open-source and available under the MIT License.

---

# 👨‍💻 Author

Gauri

Data Analyst | Data Science Enthusiast

If you found this project useful, give it a ⭐ on GitHub.
