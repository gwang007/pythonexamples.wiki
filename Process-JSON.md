This example shows how to use Python to process JSON format files and generate a visual report based on the data pulled from the JSON file.

# Get the JSON file
We are going to download a JSON file from https://datahub.io/core/corruption-perceptions-index. The file is about the data of Corruption perceptions index (cpi) which ranks countries/territories in terms of the degree to which corruption is perceived to exist among public officials and politicians. Data the data is sourced from transparency international. 

# Process the JSON file
`cpi.py` is to process the JSON file `cpi.json` and generate a graphical report. 
To generate the report, we are going to use pygal and its [world map module](http://www.pygal.org/en/stable/documentation/types/maps/pygal_maps_world.html). Because pygal world map module uses country code to generate a world map and we need to get the pygal country code for the countries in the JSON file. We created the `country_code.py` file to get the country code to use in the `cpi.py` file.

# Visualize the report
We use the pygal package to generate the world map of CPI by country. Here's the SVG file.
![](https://github.com/gwang007/pythonexamples/blob/master/process_json/world_cpi.svg)

# Another example
This example processes another CPI JSON file and generates graphical report based on it.
## Get the JSON file
We can also get the CPI JSON files from [Transparency International website](https://www.transparency.org/research/cpi/overview). Data of 2015 can be obtained [here](https://www.transparency.org/assets/data/cpi2015/cpi-data.json).

## Process the file
The cpi_new.py pulls data from the JSON file and generates a world map of CPI by country. Below is the result SVG file:

![](https://github.com/gwang007/pythonexamples/blob/master/process_json/world_cpi_new.svg)