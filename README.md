# 🏀 Basketball Data Analysis using Python & Pandas

This project focuses on exploratory data analysis and basic statistical modeling using a basketball dataset.  
It demonstrates practical usage of **Python data analysis libraries** such as Pandas, NumPy, Matplotlib, Scikit-learn, and Statsmodels within a Jupyter Notebook environment.

---

## Read the Notebook Without Running It

# 📄 View the notebook with all outputs (PDF)
The PDF shows the code, tables, charts and regression summaries, so you don't need Python or the dataset to read them.

---

## Project Overview

The objective of this project is to:
- Load and analyze basketball-related data
- Perform data exploration and preprocessing
- Visualize insights using plots
- Apply linear regression to study which factors relate to points scored

---

## Project Structure

```text
basketball-data-analysis-python/
├── BasketBall.ipynb   # Analysis notebook
├── basketball.csv     # Dataset (not included, add it yourself)
├── README.md
├── LICENSE
└── .gitignore
```

---

## Dataset

The notebook reads `basketball.csv` from the project's root folder. The file is not included in this repository.

The data used for the saved results has 54 records and these columns, in this order:

| Column | Description | Example |
|---|---|---|
| `Height` | Player height (appears to be in feet; ranges from 5.7 to 7.6) | 6.8 |
| `Weight` | Player weight (appears to be in pounds) | 225 |
| `SuccessGoals` | Proportion of successful field goals (0 to 1) | 0.442 |
| `SuccessThrows` | Proportion of successful free throws (0 to 1) | 0.672 |
| `PointsScored` | Points scored (target variable) | 9.2 |

The notebook selects columns by position, so keep the same order.

---

## How to Run

You can run the notebook in Google Colab (nothing to install) or on your own computer.

### Option A: Google Colab

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/dhananjayanethma/basketball-data-analysis-python/blob/main/BasketBall.ipynb)

1. Click the **Open In Colab** badge above and sign in with your Google account. You can also go to [Google Colab](https://colab.research.google.com/), choose **File → Upload notebook** and select `BasketBall.ipynb`.
2. Open the **Files** panel (folder icon on the left).
3. Click **Upload to session storage** and select `basketball.csv`.
4. Run the cells from top to bottom with **Shift + Enter**. See [Known Issues](#known-issues) first.

The libraries used here come preinstalled in Colab. Uploaded files are removed when the session ends, so upload `basketball.csv` again each time. To keep your changes to the notebook, choose **File → Save a copy in Drive**.

### Option B: Run locally

#### 1. Install the prerequisites

Install [Python](https://www.python.org/downloads/) (the notebook was saved with 3.11.3) and [Git](https://git-scm.com/downloads).

#### 2. Clone the repository

```bash
git clone https://github.com/dhananjayanethma/basketball-data-analysis-python.git
cd basketball-data-analysis-python
```

#### 3. Create and activate a virtual environment

```bash
python -m venv .venv
```

Windows (PowerShell):

```powershell
.venv\Scripts\Activate.ps1
```

macOS / Linux:

```bash
source .venv/bin/activate
```

#### 4. Install the libraries

```bash
pip install pandas numpy matplotlib scikit-learn statsmodels notebook
```

#### 5. Add the dataset

Copy `basketball.csv` into the project folder, next to `BasketBall.ipynb`.

#### 6. Start Jupyter Notebook

```bash
jupyter notebook BasketBall.ipynb
```

#### 7. Run the cells

Run the cells from top to bottom with **Shift + Enter**. See [Known Issues](#known-issues) first.

---

## What the Notebook Does

1. Imports the libraries and loads the data
2. Previews the data and summarizes player height
3. Draws a pie chart of the height distribution
4. Fits a regression of `PointsScored` on each of the four factors separately
5. Fits a multiple regression using all four factors together

---

## Results

From the saved Statsmodels (OLS) output:

| Predictor(s) | R² | p-value (model) |
|---|---|---|
| Height | 0.005 | 0.621 |
| Weight | 0.000 | 0.944 |
| SuccessGoals | 0.115 | 0.012 |
| SuccessThrows | 0.060 | 0.074 |
| All four | 0.222 (adjusted 0.159) | 0.014 |

- Field-goal success is the only single factor with a statistically significant relationship at the 0.05 level.
- Height and weight on their own explain almost none of the variation in points scored.
- All four factors together explain about 22% of the variation, so most of it depends on things not in this dataset.

---

## Known Issues

- `data.head('Height')` raises a `TypeError`. Use `data['Height'].head()`.
- `data[:,[1:2]]` raises a `SyntaxError`. Use `data.iloc[:, 1:2]`.
- `x1=data.iloc[:,1:3]` selects two columns, so `plt.scatter(x1,y)` fails. For the height regression, use `x1=data.iloc[:,0:1]`.

---

## Technologies & Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Statsmodels
- Jupyter Notebook
