# Banknote Dimensions — Statistical Data Analysis

**Portfolio owner:** Adrián Enmanuel Encarnación Sánchez

**Academic origin:** Cisco Networking Academy — Data Science coursework.

## Project overview

Compare the physical dimensions of banknotes across currencies using descriptive statistics, paired scatter plots and a consistency classification.

## Dataset

`banknote-dimensions.csv` contains 250 denominations across 42 currencies. Fields: currency, ISO-like currency code, denomination value, length (mm) and width (mm).

## Analysis questions

- Which currencies have the largest ranges in length and width?
- How many currencies have consistent dimensions across denominations?
- Which individual notes are largest by rectangular area?

## Key findings

- Bangladeshi Taka: **55 mm** length range, the largest in the dataset.
- Euro: **20 mm** width range, the largest in the dataset.
- **19/42 (45.2%)** currencies vary in both dimensions; 14 (33.3%) have constant width only; 9 (21.4%) have both constant; none have constant length only.
- 500 EUR is the largest note by area (**13,120 mm²**); 5,000 CZK is the longest (**170 mm**).

![Analysis preview](preview.svg)

## Methods and tools

Python, pandas, Matplotlib and Jupyter Notebook. The notebook includes data validation, transformations, summary tables, charts and interpretation.

## Limitations

The dataset covers selected series and currencies, not every banknote globally. Equal dimensions are evaluated at the precision supplied in the data. Accessibility and manufacturing implications are not directly measured.

## Reproduce the analysis

1. Clone or download this repository and open this project folder in VS Code.
2. In the project folder, create and activate a Python environment.
3. Install the dependencies:

   ```bash
   python -m pip install -r requirements.txt
   ```

4. Open [`banknote-dimensions.ipynb`](banknote-dimensions.ipynb), select the installed Python kernel and run all cells in order from this project folder.

## Sources and credits

See [README.txt](README.txt) for the original course dataset and attribution. The course exercise was reconstructed and extended for this portfolio with AI assistance. The source data and underlying research remain credited to their original creators.

## Cash-handling decision case study

**64 of 208 adjacent denomination pairs (30.8%)** have identical dimensions. The notebook independently validates this with SQL window functions and benchmarks Dominican pesos against US dollars and euros. DOP has constant 67 mm width and a 2 mm length range. The findings show why dimensions cannot be the sole denomination identifier for a cash-handling system; actual design features and equipment tolerances remain unmeasured.
