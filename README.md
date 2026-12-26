WORKORA TASK KIT
Data Science - Task 4 of 7: Forecasting Daily Sales
============================================================================

WHAT THIS TASK IS ABOUT
-----------------------
You will forecast the next eight weeks of a made-up store's daily sales from
two years of data. Keep the last 56 days as a test period, score two simple
baselines, fit a Holt-Winters model with weekly seasonality, compare them
with MAE and MAPE, and explain where the forecast goes wrong.

IN THIS KIT
-----------
- START-HERE.txt
    This guide. Read it first.
- 1-forecasting-guide.pdf
    What the series shows, fair baselines, Holt-Winters in plain words, MAE
    and MAPE, each step with its code, the scores to expect, the largest
    misses explained, and common problems.
- 2-forecasting-starter.ipynb
    A Python notebook that loads and plots the series, holds out the test
    period and draws the comparison. The baselines, the Holt-Winters model
    and your explanations are left for you, with a check cell.
- ds_daily_sales_v1.csv
    The data: 731 days of made-up sales for one store (1 January 2024 to 31
    December 2025), with promotion and festival columns.

HOW TO WORK THROUGH IT
----------------------
1.  Read 1-forecasting-guide.pdf, especially "Two baselines" and
    "Holt-Winters in plain words".
2.  Open 2-forecasting-starter.ipynb in Colab, upload ds_daily_sales_v1.csv,
    then Runtime, Run all.
3.  Describe the trend, the weekly pattern and the festival spikes.
4.  Build the two baselines from the training days only and score them.
5.  Fit Holt-Winters on the training days, forecast 56 days and compare.
6.  Explain where the forecast goes wrong, run the check cell, then share
    the notebook.

WHAT TO HAND IN
---------------
- A Colab notebook or GitHub repository link with your plots, scores and
  explanation.
- Before you submit a link, set its sharing to "Anyone with the link can
  view" and open it in a private (incognito) window. If it asks you to sign
  in or request access, the reviewer cannot open it either: change the
  sharing first.

QUICK CHECK BEFORE YOU SUBMIT
-----------------------------
[ ] The test period (the last 56 days) was never used for fitting.
[ ] MAPE is shown as a percentage, not a fraction.
[ ] The explanation names the days or events where the forecast misses most.
[ ] The link opens in a private window without asking to sign in.

TRUSTED PLACES TO LOOK THINGS UP
--------------------------------
- Google Colab
    https://colab.research.google.com/
    Run Python notebooks in your browser for free. Upload the .ipynb file
    (and the data file, if any).
- pandas: working with dates and times
    https://pandas.pydata.org/docs/user_guide/timeseries.html
    The .dt accessor (hour, day_of_week), date ranges, asfreq and rolling
    averages.
- statsmodels: ExponentialSmoothing
    https://www.statsmodels.org/stable/generated/statsmodels.tsa.holtwinters.ExponentialSmoothing.html
    The Holt-Winters model: trend, seasonal, seasonal_periods, fit() and
    forecast().
- Forecasting: Principles and Practice (free online book)
    https://otexts.com/fpp3/
    Simple forecasting methods, Holt-Winters and how to judge a forecast,
    explained step by step.
- scikit-learn: scoring names
    https://scikit-learn.org/stable/modules/model_evaluation.html
    Why errors are reported as neg_mean_absolute_error, and what MAE and
    MAPE measure.

PLEASE NOTE
-----------
- The practice data in this kit is made up. It describes no real person or
  business and is for learning only.
- The notebook runs in Google Colab or Jupyter. In Colab: Upload notebook
  (on the start page, or File, then Upload notebook); open the Files panel
  (the folder in the left-hand bar), add the data file, and only then choose
  Runtime, Run all.

----------------------------------------------------------------------------
Workora made these files for internship practice. The people, patients,
companies and events in them are made up. You may keep your finished work in
your portfolio.
