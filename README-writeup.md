# data-bootcamp-final write up

Introduction: Overview of the data, predictive task, and summary findings.
Predictive question: How well can a model predict the maximum temperature of the next 30 days given historical data?

With a pretrained model, we try to predict the maximum temperature of each day in the next 30 days using date and maximum temperature data from 2015 to 2026. Our data is 12 years (2015-2026) of NOAA temperature data in Central Park, and we used Chronos-2, a pre-trained time series model from Huggingface. It predicts sequences of numbers given along with a range of uncertainty. We used this along with two other models, one being a dummy model that just repeated the last known day and the other predicting the max temperature of the current date with the average max temperature of the same date over the last years.
We scored using the mean absolute error.

Our overall results when forecasting for the next 30 days showed Chronos-2 having only a 3.57 degree average error, better compared to the dummy model which had 7.12 degree average error and the historical average model which had a 3.82 mean error.
Chronos-2 can predict overall seasonal trends well but not sudden cold or heat shocks.
Over a 7-day forecast, though, the dummy performed the best, which makes sense since days closer to each other would be more similar in temperature.

Data Description: Data source and description
Our dataset is from National Oceanic and Atmospheric Administration (NOAA) at https://www.ncei.noaa.gov/products/land-based-station/global-historical-climatology-network-daily. 
Our csv file: https://www.ncei.noaa.gov/data/global-historical-climatology-network-daily/access/USW00094728.csv

Our dataset includes variables like latitude, longitude, snow attributes, etc, but we used only date, name, and maximum temperature in our model since that is what the huggingface model used.

Models and Methods: Overview of models and implementation
Results and Interpretation: Review of modeling results and interpretation of performance
Conclusion and Next Steps: Summary of models and next steps for further analysis
