# Flight Delays — Data Analysis Project

**Portfolio owner:** Adrián Enmanuel Encarnación Sánchez

**Academic origin:** Cisco Networking Academy — Data Science coursework.

## Project overview

Explore 2023 departure punctuality in Atlanta and compare weekday patterns with nationwide air travel demand.

## Dataset

- `flights.csv`: 5,000 sampled ATL domestic departures, with scheduled and actual times, airline, route and related fields.
- `us-daily-passengers.csv`: 365 days of U.S. TSA checkpoint counts.

## Analysis questions

- What proportion of flights depart more than 15 minutes late?
- Which weekdays have the highest and lowest delay rates?
- How do the weekday patterns compare with nationwide passenger volumes?

## Key findings

- **19.84%** of sampled flights (992/5,000) were late under the course's strict >15-minute definition.
- Sunday: **23.38%** late; Tuesday: **15.42%** late, using actual departure weekday.
- Friday has the highest average TSA volume (2.55 million); Tuesday the lowest (2.10 million).
- The seven weekday averages have Pearson correlation **0.932**; this is descriptive, not causal.

![Analysis preview](preview.svg)

## Methods and tools

Python, pandas, Matplotlib and Jupyter Notebook. The notebook includes data validation, transformations, summary tables, charts and interpretation.

## Limitations

One airport and one year; the TSA dataset is nationwide rather than ATL-specific. The sample does not establish why delays occurred. Grouping by actual rather than scheduled weekday may move overnight departures between categories.

## Reproduce the analysis

1. Clone or download this repository and open this project folder in VS Code.
2. In the project folder, create and activate a Python environment.
3. Install the dependencies:

   ```bash
   python -m pip install -r requirements.txt
   ```

4. Open [`flights-delays-project.ipynb`](flights-delays-project.ipynb), select the installed Python kernel and run all cells in order from this project folder.

## Sources and credits

See [README.txt](README.txt) for the original course dataset and attribution. The course exercise was reconstructed and extended for this portfolio with AI assistance. The source data and underlying research remain credited to their original creators.

## Operations decision case study

Evening departures account for **426 delays (42.9% of all delays)**, with a 27.2% delay rate compared with 13.9% in the morning. The notebook adds a scheduled weekday/time heatmap, sample counts, delay-threshold sensitivity and independent SQLite validation. Prioritize investigation of evening operations, especially Sunday, rather than assuming that changing departure time will cause improvement.
