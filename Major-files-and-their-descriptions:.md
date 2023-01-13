# Major files and their descriptions:
## Aggregation_code/...
### 1_aggregate_cleaned_dataset.py
Use this to gather together all non-aggregated data that is already cleaned and put it into the same dataset. Once thats been done we can pass it to the next script to select the best data for each time period. There  is some data manipulation to make quick fixes to make themany sources of data fit better together... but an efforts been made to keep most of that in the original cleaning files.
It will also create a concordance which will essentially create rows in the dataset where you would expect them, like between missing years.

### 2_identify_duplicate_datapoints.py
Use this to look for duplicate datapoints in the aggregated data, when you dont consider the source of the data. This is useful for processes that come after this, such as plotting the data coverage and identfying the best data point to use if there are multiple. 

### 3_select_best_data.py
#The intention is to guide the user through picking the best dataset to use for each datapoint where there are multiple. To speed things up it also uses an automatic method if the user is happy with it. If this is done then the user will only end up having to use the manual method for perhaps a few if no datapoints that were too tricky for the automatic method. The manual method will use the python prompt method to ask what datapoint the user wants to sue, as well as showing a graph of the different datapoints in the whole time series.
In the automatic method we will use the following rules in an order of priority from 1 being the highest priority to n being the lowest priority:
1. if there are two or more datapoints for a given row and one is from the same dataset as the previous year for that same unique row then use that one
2. if there are two or more datapoints for a given row and all but one dataset is missing in the next year for that same unique row then use the one that is not missing
3. if there are two or more datapoints for a given row and one is closer and within 25% of the previous year, then use that one
4 if none of the above apply then ask the user to manually select the best datapoint for each row, if it hasn't been done already in the past

### 4_interpolate_missing_values.py
This will intepolate missing values in the data when the missing value is between two values. There is an option for the user to pick the inteprolation method eg. spline and what order spline it is. The manual method will alsso show the user what the intpoaltion will look like. The method will record in the dataframe that the datapoint was interpolated.

## analysis_code/
### communicate_whole_dataset_details.py
This script will go through the dataset we have aggregated in 1_aggregate_cleaned_datasets.py and communicate the details of the dataset and datasets within it to the user.
It will use the categories in the columns, like the datset column, to specify useful information so that the user can quickly identify what is in the dataset and what is not. This is in a style that can also be repurposed to be used in the documentation of the dataset.
We can also use this script to identify any problems with the dataset, like missing data, or data that is in a category that we werent expecting to see in the dataset. This would be done with a sense check of the outputs by the user.

### plot_whole_dataset_coverage.py
Use this to plot a graph showing what datappoints are available from what datasets for every datapoint in the transport datasystem. The charts are split into many based on the data's transport type and measure. 

### plot_finalised_data.py
Use this to plot line graphs with value on the y axis and date on the x axis. These will show the time series for all the different possible time series in the final data that was selected and, if the user chooses, interpolated. On each graph could be a number of time series lines (or singular values if there is only one for that time series) for that graphs economy, measure and transport type. The time series line will have markers at each different datapoint to indicate what dataset teh value is from

### plot_finalised_dataset_coverage.py
Use this to plot a similar plot to 'plot_data_coverage' but it only plots the data that was finalised in 3_select_best_data.py or 4_interpolate...(based on what the user chooses). So it gives the user an idea of what data has been selected as the 'best data' from the data system as well as what datapoints are still missing. 
