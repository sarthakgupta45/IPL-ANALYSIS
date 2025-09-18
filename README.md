# IPL-ANALYSIS
# 🏏 IPL Matches Data Cleaning Project  

This project demonstrates how to use **Python & Pandas** to clean an IPL matches dataset.  
We load the dataset, remove missing values, and prepare it for further analysis.  

---

## 📂 Dataset  
- **File:** `ipl-matches.csv`  
- **Format:** CSV  
- **Description:** Contains information about **Indian Premier League (IPL) cricket matches**.  

---

## 🛠️ Tech Stack  
- **Language:** Python  
- **Libraries:** Pandas  

---

## 📜 Code Example  

```python
import pandas as pd

# Load dataset
df = pd.read_csv("/content/ipl-matches.csv")

# Drop missing values
df_cleaned = df.dropna()

print(df_cleaned.head())
