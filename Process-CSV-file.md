This example shows how to use Python to process a CSV file and generate some reports about Sydney's temperature history. 
# Get the CSV file
1. We can visit http://www.bom.gov.au/climate/data/index.shtml?bookmark=200 and obtain the data from there.
The screenshot below shows how to get the monthly statistics of the highest temperature from 1859 to the current year.
![Sydney Temperature](https://github.com/gwang007/pythonexamples/blob/master/process_csv/sydney_temp.jpg)
2. Click **Get Data**.
3. On the result page, click the **All years of data** link.
4. Unzip the downloaded file and you can see there are two CSV files in the folder. 
5. What we want is the highest temperature in every month since 1859. We rename the first CSV file to something like `sydney_weather_high.csv`. Move this renamed file to your Python project folder along with your Python file. For demonstration and simplicity purposes, I have removed some rows and kept only the data from 2011 to 2017. 

# Write the Python code
We start from simple queries to more complex queries of the CSV file.
* `sydney_temp_high.py`: This script can identify which year has the highest temperature in January. 
* `sydney_temp_high_2.py': This script can find out for each month, which year has the highest temperature and what the temperature is.

# Visualize the data
We can use [Matplotlib ](https://matplotlib.org/) to generate some simple diagrams about the temperature data in the example. Note that you may need to install the Matplotlib packages through pip or your Python IDE.
`sydney_temp_diagram.py`: Generates a diagram about the highest temperature changes from 2011 to 2017 and a diagram about the monthly highest temperature in 2016 and 2017. See the result diagrams below:
![](https://github.com/gwang007/pythonexamples/blob/master/process_csv/high_temp_in_January.png)
![](https://github.com/gwang007/pythonexamples/blob/master/process_csv/high_temp_compare.png)