# IPL 2022 Data Analysis

This is my capstone project after learning data analysis with Python. I took the IPL 2022 dataset and tried to answer some basic questions about teams, players and venues using Pandas and simple charts.

## Dataset

The dataset (`IPL.csv`) has all 74 matches of IPL 2022 with 20 columns like teams, toss details, scores, match winner, player of the match, top scorer and best bowling figures. There are no missing values.

## Tools Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Questions I Tried to Answer

- Which team won the most matches?
- What do teams prefer after winning the toss?
- Does winning the toss help in winning the match?
- Do teams win more by runs or by wickets?
- Who won the most Player of the Match awards?
- Who were the top run scorers and wicket takers?
- Which venue hosted the most matches?

## Key Findings

- Gujarat won the most matches (12) in IPL 2022.
- Most captains chose to field first after winning the toss.
- Toss winners won the match only about 48.65% of the time, so the toss did not matter much.
- Matches won by runs and by wickets were exactly equal (37 each).
- Kuldeep Yadav got the most Player of the Match awards (4).
- Jos Buttler scored the most runs as a top scorer.
- Quinton de Kock had the highest individual score (140).
- Wankhede Stadium hosted the most matches (the whole league stage was in Mumbai).

## How to Run

1. Clone this repo
2. Make sure `IPL.csv` is in the same folder as the notebook
3. Install the libraries:
   ```
   pip install pandas numpy matplotlib seaborn
   ```
4. Open `IPL_capstone_project.ipynb` in Jupyter Notebook and run all cells

## Files

- `IPL_capstone_project.ipynb` - the main notebook
- `IPL.csv` - the dataset
- `README.md` - this file

## What I Learned

How to load and explore a dataset with Pandas, use groupby, value_counts and sorting to answer questions, and make simple bar charts with Matplotlib and Seaborn. Next I want to try a bigger dataset with ball by ball data.
