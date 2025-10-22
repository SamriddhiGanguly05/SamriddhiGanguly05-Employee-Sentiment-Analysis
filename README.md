# SamriddhiGanguly05-Employee-Sentiment-Analysis
## Project Summary

This repository contains the full analysis and results for the Employee Sentiment Analysis project. The objective was to assess employee sentiment and engagement from raw messages, identify flight risks, and build a predictive model for sentiment trends using NLP (TextBlob) and regression analysis (Scikit-learn).

The complete methodology and detailed results are available in `Employee_Sentiment_Analysis.ipynb` and `Final_Report.docx`.

## Key Findings and Recommendations

### 🥇 Top 3 Positive Employees (Aggregate Score Across All Months)
| Rank | Employee ID | Aggregate Score |
| :--- | :--- | :--- |
| 1 | sally.beck@enron.com | 24 |
| 2 | bobette.riner@ipgdirect.com | 11 |
| 3 | kayne.coulter@enron.com | 7 |

### 🥉 Top 3 Negative Employees (Aggregate Score Across All Months)
| Rank | Employee ID | Aggregate Score |
| :--- | :--- | :--- |
| 1 | don.baughman@enron.com | -41 |
| 2 | eric.bass@enron.com | -29 |
| 3 | johnny.palmer@enron.com | -23 |

### 🚨 Employees Flagged as Flight Risks
[cite_start]*(Criterion: 4+ negative messages within a rolling 30-day period [cite: 79])*
* **don.baughman@enron.com**
* **eric.bass@enron.com**
* **john.arnold@enron.com**
* **lydia.delgado@enron.com**

### 💡 Key Insights and Recommendations

1.  **Sentiment Profile:** The majority of messages are Neutral, indicating high transactional or informational content. However, the concentration of negative sentiment in a small group of employees requires immediate attention.
2.  **Engagement Correlates:** The predictive model showed that **message frequency** is the most significant positive predictor of the monthly sentiment score, suggesting that high engagement correlates with a less negative overall monthly outlook.
3.  [cite_start]**Risk Action:** The identified Flight Risk individuals, particularly **don.baughman@enron.com** and **eric.bass@enron.com**, exhibit chronic negative patterns that justify proactive retention efforts.

## Setup and Usage Instructions

1.  **Clone the Repository:**
    ```bash
    git clone <YOUR-GITHUB-LINK>
    cd <REPO_NAME>
    ```

2.  **Install Prerequisites:**
    ```bash
    pip install pandas numpy scikit-learn textblob matplotlib seaborn openpyxl
    python -m textblob.download_corpora 
    ```

3.  **Run the Analysis:**
    Open the Jupyter Notebook and execute all cells sequentially:
    ```bash
    jupyter notebook Employee_Sentiment_Analysis.ipynb
    ```
    The notebook fully documents the process and saves all required tables and visualizations to the `./visualization` folder.
