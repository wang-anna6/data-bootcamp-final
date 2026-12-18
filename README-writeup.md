# data-bootcamp-final write up

# Introduction: Overview of the data, predictive task, and summary findings.

Predictive question: How well can a model predict the maximum temperature of the next 30 days given historical data?

With a pretrained model, we try to predict the maximum temperature of each day in the next 30 days using date and maximum temperature data from 2015 to 2026. Our data is 12 years (2015-2026) of NOAA temperature data in Central Park, and we used Chronos-2, a pre-trained time series model from Huggingface. It predicts sequences of numbers given along with a range of uncertainty. We used this along with three other models, one being a dummy model that just repeated the last known day; another predicting the max temperature of the current date with the average max temperature of the same date over the last years; and the last being a pytorch neural network.
We scored using the mean absolute error.

Our overall results when forecasting for the next 30 days showed the neural network performing the best with a 3.27 degree average error. Chronos-2 was second, having only a 3.57 degree average error, better compared to the dummy model which had 7.12 degree average error and the historical average model which had a 3.82 mean error.
We found that the neural network did best because it was specialized to the noaa data while chronos was more generalized as a time series model. Chronos-2 can predict overall seasonal trends well but not sudden cold or heat shocks.
Over a 7-day forecast, though, the dummy performed the best, which makes sense since days closer to each other would be more similar in temperature.

# Data Description: Data source and description

Our dataset is from National Oceanic and Atmospheric Administration (NOAA) at https://www.ncei.noaa.gov/products/land-based-station/global-historical-climatology-network-daily. 
Our csv file: https://www.ncei.noaa.gov/data/global-historical-climatology-network-daily/access/USW00094728.csv

Our dataset includes variables like latitude, longitude, snow attributes, etc, but we used only date, name, and maximum temperature in our model since that is what the huggingface model used.

We used TMAX, the maximum temperature, as our main variable and cleaned it so it appeared as degrees in celsius, since the NOAA data stored it as an integer, where 378 would become 37.8 degrees. So, we divided all values by 10. We also added safeguards in data cleaning to fill in and interpolate any missing data but there were none.

Our data spanned from Jan 1, 2015 to Dec 6, 2026. The data had summary statistics of mean 17.7 °C, median 18.3, std 9.9, min −10.5, and max 37.8.

# Exploratory Data Analysis results:

![Daily max temperature, 2015–2026](eda_history.png)

This is the full max temperature history. It shows a strong and apparent yearly cycle that peaks at around 30–35 °C each summer and fall to around 0 °C each winter, repeating almost identically every year. 
Underneath the seasonal trends, there is a lot of short-term day-to-day variation. This split between a predictable seasonal pattern and unpredictable daily variation is notable since the chronos-2 was better at predicting the former than latter.


![Average max temperature by month](eda_monthly.png)

This chart averages max temps by month and plots by month; it shows the seasonal cycle. January is the coldest month, averaging about 4.6 °C, and July is the warmest at about 30 °C. Temperatures rise from winter to summer and fall back. It is basically the information the climatology baseline relies on that averages historical temps over the years, just with individual days. Chronos-2 and the neural network capture this pattern.


![Day-to-day change in max temperature](eda_changes.png)

To measure how unpredictable the weather is in the short term, we calculated daily change. On average, the high changes by 3.23 °C from one day to the next, and on the most extreme 5% of days it changed by more than 8.9 °C. Sudden large drops are more common than large rises. These sudden drops were the hardest days to forecast.


# Models and Methods: Overview of models and implementation

We compared four models, chronos-2, a neural network, a dummmy that repeats the last day, and a historical average model. All models only used temp maximum values.


1. Our main model is Chronos-2, found on huggingface. It predicts future values from past values. Instead of a single number, it outputs a range of likely values for each future day. We used its median (0.5 quantile) as the main forecast and its 0.1 and 0.9 quantiles to form an 80% uncertainty range.
   

3. we built a simple neural network in PyTorch. Each example took 60 consecutive days as input and the following 30 days as the target. The network has three hidden layers of 128, 64 and 32 neurons with ReLU, and an output layer of 30 neurons for 30 days. We trained it for 300 epochs using mean squared error loss and the Adam optimizer with a learning rate of 0.01, and fixed the random seed.
   

5. we compared them to two simple baselines that require no machine learning. The dummy forecast sets every future day equal the last observed day. The climatology forecast sets each future day as the historical average for that calendar date, for example the average of all past November 20ths.


All data not including the last 30 days was used as history and as training data, and the final 30 days were saved as a test set. Each method forecasted those 30 days without seeing them, and we scored by comparing to the actual temperatures using mean absolute error (the average number of degrees by which a forecast missed the actual temperature). For Chronos-2 and the baselines, we also repeated the test with a 7-day horizon (November 30 to December 6), but it is not shown in the notebook - the result of that was the dummy model performed the best.

code:

01_eda.ipynb for exploratory data analysis

02_modeling.ipynb for the Chronos-2 forecasts, baselines and evaluation

03_neural_network.ipynb for the neural network.


# Results and Interpretation: Review of modeling results and interpretation of performance

Over the 30-day test period, the neural network performed best, with an average error of 3.27 °C, followed by Chronos-2 at 3.57 °C and climatology at 3.82 °C. The naive forecast performed far worse at 7.12 °C, because November 6 was a warm day and it kept predicting that temperature well into December as the weather cooled. Because the more advanced models were only marginally better than the climatology one (only about 0.25 °C for Chronos-2 and 0.55 °C for the neural network), this suggests that most of what the models learned is the seasonal pattern, which is the same information climatology uses.

We were surprised that the neural network beat the Chronos forecasting. It is likely because the neural network was specially trained on just this data. However, the differences between the top three methods are small and come from a single 30-day window, so a different test period could change their order.

Chronos charts:

![Forecast vs actual temperatures](forecast.png)]

The forecast chart shows the 30-day test period. The chronos model shows a smooth declining line while the actual temperature jumps around that line. However, the chronos model is still consistent with the seasonal trend.

The shaded band on the chart shows Chronos-2's 80% uncertainty range. Nearly all of the actual temperatures fall inside it, but it is really wide.

![Forecast beyond the dataset](future_forecast.png)]

We also used Chronos-2 with all available data to forecast the 30 days beyond the end of the dataset (December 7, 2026 to January 5, 2027). The forecast declines from about 9.4 °C to 5.7 °C, which is consistent with the December and January monthly averages from our EDA. Its 80% range is wide, so it is pretty uncertain. TThe model forecasts the seasonal trend rather than specific weather days.

# Conclusion and Next Steps: Summary of models and next steps for further analysis

Across all methods, the main finding is that the models captured the seasonal trend but not day-to-day weather. None of them predicted the sudden changes in the test period. Over a shorter 7-day horizon, simply repeating the most recent temperature worked best.


The biggest limitation is that every model only saw one variable of maximum temperatures. Real weather systems use other atmospheric data such as air pressure, humidity and wind. Our results also come from a single 30-day test window, so the results may vary using other times of the year.


For further analysis, we can find ways to include additional variables and see if they improve accuracy. We can also test the models across multiple windows in multiple seasons to see if there are any changes and compare the models more reliably. We could also play with the parameters in the neural network. Finally, fine-tuning Chronos-2 on New York City data could show whether combining a pretrained model with local training can combine the advantages of neural network and chronos.
