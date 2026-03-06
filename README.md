PROGRAM: InternCareerPath. 
Portal ID: ICP-2026-REF
Repo ID: REPO-INTERNAL
Project Title: Financial Impact Analysis of Global Cyber Attacks (2021–2025)

Description:
This project performs exploratory data analysis (EDA) on a dataset of global cyber incidents to understand financial losses, ransom patterns, and relationships between financial variables.

1. Project Overview
Objective: Analyze financial impacts of global cyber attacks (2021–2025).
Dataset: financial_impact.csv.
Key focus: financial loss patterns, ransom behavior, and relationships between financial variables.

2. Methodology
 Data Collection
   Used a publicly available dataset containing 850+ cyber incidents.
   Data includes financial metrics such as:
     total loss
     ransom demanded
     ransom paid
     recovery costs
     regulatory fines

i)Data Cleaning
Loaded dataset using pandas.
Checked dataset structure using:
  df.shape
  df.info()
  df.describe()

ii)Identified and handled missing values in financial variables.
Created derived variables such as:
 ransom_ratio
 loss_uncertainty_range

iii)Exploratory Data Analysis (EDA)

Performed visualizations to understand patterns in financial impact:
  . Distribution of total financial losses.
  . Detection of extreme loss outliers.
  . Relationship between ransom demanded and ransom paid.
  . Ransom contribution to total financial loss.
  . Uncertainty in financial loss estimates.
  . Correlation between financial variables.

3. Key Findings
. Financial losses from cyber attacks are highly skewed, with a few incidents causing extremely large damage.
. Outliers exist, indicating rare but very costly cyber incidents.
. Ransom paid generally increases with ransom demanded, though often at lower amounts.
. Ransom payments represent only a portion of total financial impact.
. Large incidents often have higher uncertainty in loss estimates.
. Financial variables show positive correlations, meaning major attacks generate multiple cost types.

4. Tools Used
Python
Pandas
Matplotlib
Seaborn
Jupyter Notebook

5. Conclusion
The analysis shows that cyber attacks create significant financial risk, with impacts driven not only by ransom payments but also by recovery costs and regulatory consequences. Understanding these patterns helps organizations better assess financial exposure to cyber threats.
