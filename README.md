# Netflix Movies & TV Shows — EDA & Insights Report

This is my Project 01 submission for the Pluto Academy AI & ML Internship.

## What this project does

I picked the **Netflix Movies & TV Shows** dataset from Kaggle and did a full exploratory
data analysis on it:

- Loaded and inspected the raw data (shape, types, missing values, duplicates)
- Cleaned it up (filled/dropped missing values, fixed the date and duration columns) and
  wrote down *why* I made each cleaning decision
- Answered 5 questions about the data using pandas (`groupby`, `value_counts`, `describe`, etc.)
- Made 7 charts (bar, line, histogram, scatter, pie, heatmap, and a bonus horizontal bar chart)
- Wrote up 5 insights in plain English based only on what the data showed

## Files in this repo

| File | What it is |
|---|---|
| `Project01_Netflix_EDA.ipynb` | The main notebook — open this one, it has all the code + chart outputs already run |
| `netflix_titles.csv` | The raw dataset used in the notebook |
| `README.md` | This file |

## Dataset source

Netflix Movies and TV Shows dataset, originally from Kaggle
(https://www.kaggle.com/datasets/shivamb/netflix-shows), contains info on Movies/TV Shows
available on Netflix as collected up to early 2021 (title, director, cast, country,
date added, release year, rating, duration, genre, description).

## Tools used

Python, Pandas, NumPy, Matplotlib, Seaborn, Google Colab

## How to run it yourself

1. Open `Project01_Netflix_EDA.ipynb` in Google Colab
2. Upload `netflix_titles.csv` to the Colab file browser (or mount your Drive)
3. Run all cells top to bottom (`Runtime > Run all`)

That's it — every chart and table will regenerate.
