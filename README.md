# Economic Data Analysis

A data science project for analyzing economic data using the FRED API and Jupyter notebooks.

## Setup

### 1. Create and activate a virtual environment

```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure FRED API Key

1. Get a free API key from [FRED](https://fred.stlouisfed.org/docs/api/api_key.html)
2. Copy `.env.example` to `.env`:
   ```bash
   cp .env.example .env
   ```
3. Add your API key to the `.env` file

### 4. Launch Jupyter

```bash
jupyter notebook
```

## Project Structure

```
economic-data-analysis/
├── notebooks/          # Jupyter notebooks
├── data/              # Data files (CSV, JSON, etc.)
├── src/               # Python source code
├── .env.example       # Environment variable template
├── .gitignore         # Git ignore rules
├── requirements.txt   # Python dependencies
└── README.md          # This file
```

## Usage

Open the starter notebook in `notebooks/fred_api_demo.ipynb` to see examples of:
- Connecting to the FRED API
- Fetching economic data series
- Creating visualizations
- Basic time series analysis

## Resources

- [FRED API Documentation](https://fred.stlouisfed.org/docs/api/fred/)
- [fredapi Python Package](https://github.com/mortada/fredapi)
- [FRED Economic Data](https://fred.stlouisfed.org/)
