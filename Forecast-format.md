Each forecast should be stored as a comma-separated value (csv) file in your `data-processed/team-model` folder.

The csv file must use a standardised file name, and contain specific variable names and values which identify the forecast you are submitting. This allows us to evaluate and compare across forecasts. The automatic check validates both the filename and file contents to ensure the file can be used in the visualization and ensemble forecasting.

## File name
Each forecast file within the subdirectory should have the following name format:

`YYYY-MM-DD-team-model.csv`

##### Forecast date
The date YYYY-MM-DD is the forecast date. This is the date on which the submitted forecast was available. This will typically be the date on which the computation finishes running and produces the standard formatted file.

The forecast date for a file should be either the date on which the file was submitted to the repository or the previous day.

##### team-model
The `team` and `model` in this file name must match the name of the `data-processed` directory this file is in.

## File format
### Required variables
The csv file must be contain only the following columns (in any order). No additional columns are allowed.

| column | column type | description |
| -------- | -------- | ------- |
| [`forecast_date`](#forecast-date) | date | Date as **YYYY-MM-DD** on which the submitted forecast was available |
| [`scenario`](#scenario) | string | One of "**forecast**" or "**scenario**". We expect most teams will use "forecast" |
| [`target`](#target) | string | "**_#_ wk ahead inc case**" or "**_#_ wk ahead inc death**" where _#_ is between 1 and 4 |
| [`target_end_date`](#target-end-date) | date | Date as **YYYY-MM-DD**, the last day (Sunday) of the target week |
| [`location`](#location) | string | An **ISO-3** country code |
| [`type`](#type) | string | One of **"point"** or **"quantile"**|
| [`quantile`](#quantile) | numeric | For quantile forecasts, one of the 23 quantiles in `c(0.01, 0.025, seq(0.05, 0.95, by = 0.05), 0.975, 0.99` |
| [`value`](#value) | numeric | The **predicted count**, a non-negative number of new cases or deaths in the forecast week |

### Notes on each variable
##### forecast_date
This should correspond with the date in the filename: see [above](#Forecast-date).

##### scenario
This identifies whether a model is predicting a forecast, or using a scenario. The value of `scenario` should be one of:
- **forecast**
- **scenario**

We expect that most teams will be submitting forecasts and will set all values of this column to "forecast".

##### target
Values in the `target` column must be a character (string) and be one of the following specific targets:

- **_#_ wk ahead inc case**
- **_#_ wk ahead inc death**

###### "_#_ wk ahead"
"_#_" should be a number between 1 and 4.

For the week ahead horizon, we use ECDC year-weeks, which run Monday to Sunday. For example, the first ECDC year-week of 2021 ("2021-01") covers the period Monday 4th January to Sunday 10th January. For a forecast submitted on Sunday 3rd January, the `target` value for a forecast of new cases during ECDC year-week 2021-01 would be "1 wk ahead inc case".

See [here](../wiki/Targets-and-horizons#date-format) for more detail on ECDC weeks, and the [template](../template) folder for csv files converting between dates and ECDC weeks.

###### "inc"
All forecasts should be for the incident (weekly count) number of cases predicted by the model during the week that is N weeks after `forecast_date`.

Predictions for this target will be evaluated compared to the number of new reported cases, as recorded by [ECDC](../wiki/Targets-and-horizons#Truth-data).

##### target_end_date
Values in the `target_end_date` column must be a date in the format `YYYY-MM-DD`.

This is the date for the forecast `target` and will be the Sunday at the end of the week time period. We provide a [template csv](../template/ecdc_week_to_date.csv) to convert between an ECDC week and its end date.

##### location
Values in the `location` column must be one of the [ISO-3 geocodes](https://unstats.un.org/unsd/tradekb/knowledgebase/country-code). We provide a [geocode file](../template) to convert between country names and ISO-3 code, or there are packages that do this such as `countrycode` in R.

Please note that when writing geocodes, they should be written in as a character string to preserve any leading zeroes.

##### type
Values in the `type` column are one of

-  **“point”**
-   **“quantile”**

This value indicates whether that row corresponds to a point forecast or a quantile forecast. Point forecasts are used in visualization, while quantile forecasts are used in visualization and in ensemble construction.

Forecasts must include exactly 1 “point” forecast for  each unique combination of `location` and `target` (1 to 4 week ahead incident cases or deaths).

##### quantile
For quantile forecasts, this value indicates the quantile for the `value` in this row, in the format "0.###"". Teams should provide the following 23 quantiles:

    c(0.01, 0.025, seq(0.05, 0.95, by = 0.05), 0.975, 0.99)

i.e.
```
0.010 0.025 0.050 0.100 0.150 0.200 0.250 0.300 0.350 0.400 0.450 0.500 0.550 0.600 0.650 0.700 0.750 0.800 0.850 0.900 0.950 0.975 0.990
```

Together with the single point forecast, this means that there should be 24 rows for every location-target pair.

If `type` is “point”, the `quantile` column value should be set to “NA”.

##### value
- For a “point” prediction, `value` is simply the value of that point prediction for the `target` and `location` associated with that row.
- For a “quantile” prediction, `value` is the inverse of the cumulative distribution function (CDF) for the `target`, `location`, and `quantile` associated with that row
