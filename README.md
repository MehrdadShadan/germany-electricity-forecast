# Can ARIMA beat "the same as last week"?

**About:** I am Mehrdad, a computer science student in Łódź. This is part of my data analytics portfolio.

## 1. My question
Can an ARIMA model predict tomorrow's electricity use in Germany better than a simple rule?

- How does the use change during the week and during the year?
- On which days is the model very wrong?

## 2. Data and source
Electricity use per day in Germany, 2006-2017. Source: [Open Power System Data](https://open-power-system-data.org/) ([daily file on GitHub](https://github.com/jenfly/opsd)).

## 3. Tools
Python, pandas, statsmodels, Matplotlib

## 4. What I did
- Looked at the pattern of the week and the year.
- Split the data by date: the model learns until August 2017 and is tested on the next three months.
- Compared ARIMA with "same as yesterday" and "same as 7 days ago".
- Checked the days with the biggest mistakes.

## 5. What I found
**Next day:** ARIMA has an average mistake of 2.1%. "The same as 7 days ago" has 3.3%, and "the same as yesterday" 7.8%.

![Mistakes](images/mistakes.png)

**Holidays:** the two biggest mistakes are on public holidays, because the model does not know them.

![Autumn 2017](images/autumn_2017.png)

**Week and year:** on Sunday people use 23% less electricity than on Wednesday.

![Week and year](images/week_and_year.png)

## 6. What was tricky in this project
- Test days cannot be chosen randomly in a time series, because the model would learn from the future.
- A simple rule is necessary for comparison. Without it, a 2.1% mistake says nothing about how good ARIMA is.

## 7. Limits
- Only one autumn was tested. Another season could give a different result.
- The model does not know the weather or holidays.

## 8. How to run it
```
pip install -r requirements.txt
jupyter notebook electricity_forecast.ipynb
```
Then choose Run All. It also works in Google Colab.

Credit: project idea from [DataCamp](https://www.datacamp.com/blog/data-analytics-projects-all-levels).
