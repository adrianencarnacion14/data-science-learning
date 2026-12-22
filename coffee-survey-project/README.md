# Coffee Survey — Consumer Preference Analysis

**Portfolio owner:** Adrián Enmanuel Encarnación Sánchez

**Academic origin:** Cisco Networking Academy — Data Science coursework.

## Project overview

Use survey responses to evaluate product choices for a hypothetical plant-based specialty coffee shop. The analysis extends the starter exercise to sweeteners, brewing methods, drink choices, roast preferences and willingness to pay.

## Dataset

- `coffee-survey-results.csv`: 1,170 responses, retaining only the 25 multi-select option columns used in the analysis.
- `coffee-survey-full-selected.csv`: 4,042 rows with three categorical fields derived from the full source survey. The original identifiers, free text and sensitive demographics are not republished.

## Analysis questions

- Which plant-based milks should be prioritized?
- Which sweeteners and brewing methods are most commonly selected?
- What do favorite drinks, roast preferences and willingness to pay suggest?

## Key findings

- Oat milk: **38.8%** of 523 complete dairy-question respondents; almond milk 10.3%, soy milk 5.7%.
- Granulated sugar: **63.9%** of 147 complete sweetener respondents.
- Pour over: **72.9%** and espresso: **47.0%** of 1,067 complete brewing respondents.
- Full survey: pourover leads favorite drinks (1,084/3,980), light roast leads roast preferences (1,778/3,940), and $8–$10 leads willingness-to-pay ranges (880/3,510).

![Analysis preview](preview.svg)

## Methods and tools

Python, pandas, Matplotlib and Jupyter Notebook. The notebook includes data validation, transformations, summary tables, charts and interpretation.

## Limitations

This self-selected sample of coffee enthusiasts is not representative of the general population. Multi-select percentages can exceed 100%; each block uses its own valid-response denominator. Home brewing preferences and stated willingness to pay are not observed cafe purchases. The two extracts may overlap and are analyzed separately.

## Reproduce the analysis

1. Clone or download this repository and open this project folder in VS Code.
2. In the project folder, create and activate a Python environment.
3. Install the dependencies:

   ```bash
   python -m pip install -r requirements.txt
   ```

4. Open [`coffee-survey-project.ipynb`](coffee-survey-project.ipynb), select the installed Python kernel and run all cells in order from this project folder.

## Sources and credits

See [README.txt](README.txt) for the original course dataset and attribution. The course exercise was reconstructed and extended for this portfolio with AI assistance. The source data and underlying research remain credited to their original creators.

## Inventory decision case study

**Oat plus almond covers 95.8% (227/237)** of respondents who selected at least one of the three plant-based milks. The notebook tests all seven possible assortments and validates unique respondent coverage independently in SQL. This supports a two-SKU pilot, with soy added if real demand justifies it. Track unit sales, spoilage, gross margin and stockouts; the survey does not establish profit or local market demand.
