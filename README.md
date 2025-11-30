# Piotroski F-Score Calculator

A Python pipeline to calculate the **Piotroski F-Score** for Indian stocks using financial data from your API. The F-Score is a fundamental analysis metric (0-9 scale) that evaluates a company's financial health based on 9 profitability and operational signals.

## What is the Piotroski F-Score?

The F-Score combines 9 binary signals to assess financial quality:
- **ROA positive** – Profitable company
- **Operating cash flow positive** – Cash generation capability
- **ROA improving** – Profitability trend
- **Quality of earnings** – CFO > Net Income
- **Leverage decreasing** – Lower financial risk
- **Liquidity improving** – Better short-term health
- **No share dilution** – No new shares issued
- **Gross margin improving** – Operational efficiency
- **Asset turnover improving** – Better asset utilization

**Interpretation:**
- **7-9:** Strong financial health ✅
- **4-6:** Moderate financial health 📊
- **0-3:** Poor financial health ⚠️

## Features

✅ Fetches balance sheet, P&L, and cash flow data from your API  
✅ Normalizes multi-year financial records into a unified DataFrame  
✅ Computes 9 Piotroski signals automatically  
✅ Displays results in formatted tables with signal explanations  
✅ Stores results in SQLite for historical tracking  
✅ Supports multiple stocks in a single run  
✅ Robust error handling and logging  

## Installation

### Prerequisites
- Python 3.8+
- pip

### Setup

1. **Clone the repository:**
```bash
git clone https://github.com/yourusername/piotroski-fscore.git
cd piotroski-fscore
```

2. **Create and activate a virtual environment:**
```bash
python3 -m venv venv
source venv/bin/activate  # macOS/Linux
# or
venv\Scripts\activate  # Windows
```

3. **Install dependencies:**
```bash
pip install -r requirements.txt
```

## Usage

### Set Environment Variables

```bash
export API_KEY="your_api_key_here"
export API_BASE_URL="https://your-api-base.com/server/company"
```

### Run the Script

**Single stock:**
```bash
python3 F_score TCS.NS
```

**Multiple stocks:**
```bash
python3 F_score TCS.NS RELIANCE.NS INFY.NS WIPRO.NS
```

**With environment variables in one command:**
```bash
API_KEY=your_key API_BASE_URL=https://your-api-base.com python3 F_score TCS.NS
```

### Example Output

```
Processing TCS.NS
Fetching balancesheet for TCS.NS
Fetching pnl for TCS.NS
Fetching cfs for TCS.NS

========================================...
Piotroski F-Score Results for TCS.NS
========================================...

   symbol  fiscal_year  f_score  f_roa_pos  f_cfo_pos  ...
 TCS.NS         2025        6          1          1  ...
 TCS.NS         2024        6          1          1  ...
 TCS.NS         2023        5          1          1  ...
 TCS.NS         2022        3          1          1  ...

========================================...

📈 FINAL F-SCORE SUMMARY: TCS.NS
   Latest F-Score (FY2025): 6/9 — MODERATE 📊
   Average F-Score (all years): 5.00/9
========================================...

Saved 4 fscore rows
Completed TCS.NS: saved 4 scored rows
```

## Database

Results are stored in `piotroski_fscore.db` (SQLite).

**Query results manually:**
```python
import sqlite3
import pandas as pd

conn = sqlite3.connect('piotroski_fscore.db')
df = pd.read_sql_query("SELECT * FROM fscore WHERE symbol='TCS.NS' ORDER BY fiscal_year DESC", conn)
print(df)
conn.close()
```

## Configuration

| Environment Variable | Description | Default |
|----------------------|-------------|---------|
| `API_KEY` | Your API authentication key | Required |
| `API_BASE_URL` | Base URL for financial data API | `https://api.example.com` |
| `FSCORE_DB_URL` | SQLite database URL | `sqlite:///piotroski_fscore.db` |
| `RELEASE_LAG_DAYS` | Days to lag before using fiscal data | `30` |

## API Schema Requirements

Your API should return JSON with this structure:

```json
{
  "data": {
    "records": [
      {
        "symbol": "TCS.NS",
        "date": "2025-03-31",
        "calendarYear": 2025,
        "totalAssets": 1464490000000,
        "netIncome": 100000000000,
        "cashFromOperations": 120000000000,
        ...
      }
    ]
  }
}
```

## Project Structure

```
piotroski-fscore/
├── F_score                    # Main script
├── requirements.txt           # Python dependencies
├── README.md                  # This file
├── piotroski_fscore.db       # SQLite database (auto-created)
└── venv/                      # Virtual environment (after setup)
```

## How It Works

1. **Fetch:** Retrieves balance sheet, P&L, and cash flow data from your API
2. **Normalize:** Converts records into a unified DataFrame keyed by (symbol, fiscal_year)
3. **Compute:** Calculates 9 binary signals based on financial ratios and trends
4. **Score:** Sums signals to generate F-Score (0-9)
5. **Display:** Shows formatted table with results and interpretation
6. **Persist:** Stores results in SQLite for tracking and analysis

## Troubleshooting

### "ModuleNotFoundError: No module named 'pandas'"
Make sure you're in the virtual environment and dependencies are installed:
```bash
source venv/bin/activate
pip install -r requirements.txt
```

### "API request failed: HTTPSConnectionPool..."
Check that `API_BASE_URL` is set correctly:
```bash
export API_BASE_URL=https://your-actual-api-base.com
echo $API_BASE_URL  # Verify it's set
```

### "No records found for [symbol]"
The API returned empty records. Verify:
- The symbol is correct (e.g., `TCS.NS` for NSE)
- Your API key has access to this symbol
- The API endpoint structure matches expectations

## Contributing

Pull requests are welcome! For major changes, please open an issue first.

## License

MIT License – see LICENSE file for details.

## Contact

For questions or issues, open a GitHub issue or contact the maintainer.

---

**Happy investing! 📈**
