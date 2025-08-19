🚢 Titanic Survival Analysis

This project performs **Exploratory Data Analysis (EDA)** on the Titanic dataset using **Seaborn, Matplotlib, and Pandas**.  
It focuses on handling missing values, cleaning the dataset, and visualizing survival patterns with multiple plots.

📂 Project Structure

Titanic-Dataset-Analysis/
│── Titanic Survival Analysis.ipynb   # Jupyter Notebook with all analysis & visualizations
│── README.md                         # Project documentation
│── requirements.txt                  # Required libraries
---

📊 Dataset Description
The Titanic dataset contains demographic and travel information of passengers aboard the Titanic.  
It includes details like class, age, gender, embarkation port, and survival status.

Features:
- `survived` (0 = Died, 1 = Survived)  
- `pclass` (1 = Upper, 2 = Middle, 3 = Lower)  
- `sex` (Male/Female)  
- `age` (in years)  
- `sibsp` (Siblings/Spouses aboard)  
- `parch` (Parents/Children aboard)  
- `fare` (Ticket fare)  
- `embarked` (Port: C = Cherbourg, Q = Queenstown, S = Southampton)  
- `embark_town` (Town names)  
- `deck` (Dropped due to many missing values)  

🔍 Analysis Performed
1. **Data Cleaning**
   - Filled missing `age` with **median**.
   - Filled missing `embark_town` & `embarked` with **mode**.
   - Dropped `deck` column.
2. **Univariate Analysis**
   - Countplots for `sex`, `pclass`, `embark_town`, `survived`.
   - Histograms for `age`.
3. **Bivariate Analysis**
   - Survival vs Gender (barplot).  
   - Survival vs Class (catplot).  
   - Survival vs Embark Town (pointplot).  
   - Age vs Survival (histplot with hue).  
   - Violin plots of age distribution by survival.
4. **Multivariate Analysis**
   - Countplot combining `sex`, `pclass`, and `survived`.  
   - Correlation Heatmap of numerical features.  
   - Pairplot of selected features (`age`, `fare`, `pclass`).

📈 Visualizations Included
- Countplots, Barplots, Pointplots  
- Histograms with KDE  
- Violin plots  
- Heatmap (Correlation)  
- Pairplot (Feature relationships)

🛠️ Technologies Used
- **Python**  
- **Pandas** – data handling  
- **Matplotlib** – plotting  
- **Seaborn** – advanced visualizations  

🚀 How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/abdullahq-mlworks/Titanic-Dataset-Analysis.git
   cd Titanic-Dataset-Analysis
````
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Run Jupyter Notebook:
   ```bash
   jupyter notebook "Titanic Survival Analysis.ipynb"
   ```

📌 Insights

* Women had a much higher survival rate compared to men.
* First-class passengers were more likely to survive compared to lower classes.
* Passengers from **Cherbourg** had higher survival rates.
* Younger passengers survived slightly more often.
* **Fare** shows correlation with survival; wealthier passengers had better chances.