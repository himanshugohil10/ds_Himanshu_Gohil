
# Crypto Trading Sentiment Analysis

## Project Overview
This project analyzes the relationship between market sentiment, as captured by the Fear & Greed Index, and historical cryptocurrency trading data. It involves processing and merging two distinct datasets, performing feature engineering, and visualizing key trading metrics to uncover insights into how market sentiment influences trading behavior and profitability.

## Directory Structure
```
ds_<candidate_name>/ 
├── notebook_1.ipynb # main notebook
├── csv_files/                     
│   ├── merged_dataset.csv         
│   └── final_dataset.csv          
├── outputs/                       
│   ├── pnl_by_sentiment.png / *.jpg              
│   ├── size_tokens_by_sentiment.png
│   ├── size_usd_by_sentiment.png
│   ├── execution_price_by_sentiment.png
│   ├── buy_sell_distribution_by_sentiment.png
│   └── direction_distribution_by_sentiment.png
├── ds_report.pdf                  
└── README.md      
```

## Key Findings
*   **Average Closed PnL by Sentiment Classification:** 'Extreme Greed' sentiment yielded the highest average Closed PnL, followed by 'Fear', suggesting these periods are, on average, the most profitable for trades. Conversely, 'Extreme Fear', 'Neutral', and 'Greed' sentiments showed slightly negative or near-zero average Closed PnL.
*   **Average Size Tokens by Sentiment Classification:** Traders tend to use the largest token sizes during 'Extreme Greed' periods, indicating increased confidence, while 'Extreme Fear' and 'Fear' periods see smaller average token sizes, suggesting caution.
*   **Average Size USD by Sentiment Classification:** Counter-intuitively, 'Fear' sentiment recorded the highest average Size USD, possibly due to trading higher-priced assets during uncertain times. 'Extreme Greed' showed the lowest average Size USD despite high token volumes, implying activity in lower-priced assets or already inflated prices.
*   **Average Execution Price by Sentiment Classification:** Trades during 'Fear' and 'Greed' sentiments showed relatively higher average execution prices. In contrast, 'Extreme Fear' and 'Extreme Greed' exhibited lower average execution prices.
*   **Distribution of BUY vs SELL Trades:** While generally balanced, a slight increase in `SELL` trades was observed during 'Extreme Greed', 'Greed' (potential profit-taking), and 'Fear' (potential panic selling) periods.
*   **Distribution of Trade Direction Types:** `Open Long` and `Close Long` strategies are prevalent across all sentiment classifications, indicating a strong presence of long positions. A diverse range of trading strategies, including both long and short positions, are actively managed across various market sentiments.

## How to Run
1.  **Clone the Repository:** Download or clone the project files to your local machine.
2.  **Open the Notebook:** Open `notebook_1.ipynb` in a Jupyter environment (e.g., Google Colab, Jupyter Notebook, JupyterLab).
3.  **Run All Cells:** Execute all cells in the notebook sequentially.
4.  **Explore Outputs:** The processed data and generated visualizations will be saved in the `csv_files` and `outputs` directories, respectively.
