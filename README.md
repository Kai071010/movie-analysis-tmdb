Movie Analysis (TMDB): Budget vs. Box Office

A pandas notebook that combines several movie tables and studies whether a bigger budget means a bigger box office.

Question

Does a bigger budget mean a bigger box office?

Key result

Budget and revenue correlate at 0.71 across the movies with known budget and revenue. This shows a strong relationship, but not proof that a bigger budget causes a bigger box office.

Data
Source: TMDB (The Movie Database) movie dataset, [provided for the course / downloaded from ___ : fill in].
Permission: used for coursework under the terms of the dataset's source.
Personal data: none. The data contains film information only (titles, genres, budgets, revenues).
What I did
Merged several tables into one dataset
Reshaped the data for analysis
Handled movies with missing or zero budget and revenue
Calculated the correlation between budget and revenue
Built charts to show the relationship
Tools

Python, pandas, NumPy, matplotlib, Jupyter Notebook

How to run
Get the dataset from the source above and place the files next to the notebook (the data files are not included in this repository).
Open the notebook in Jupyter or Google Colab and run all cells from top to bottom.
