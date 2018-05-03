This example shows how to use Python to process JSON format files and generate a visual report based on the data pulled from the JSON file.

# Get the JSON file
We are going to download a JSON file from https://datahub.io/core/corruption-perceptions-index. The file is about the data of Corruption perceptions index (cpi) which ranks countries/territories in terms of the degree to which corruption is perceived to exist among public officials and politicians. Data the data is sourced from transparency international. 

# Process the JSON file
`cpi.py` is to process the JSON file `cpi.json` and generate a graphical report. 
To generate the report, we are going to use pygal and its [world map module](http://www.pygal.org/en/stable/documentation/types/maps/pygal_maps_world.html). Because pygal world map module uses country code to generate a world map and we need to get the pygal country code for the countries in the JSON file. We created the `country_code.py` file to get the country code to use in the `cpi.py` file.

# Visualize the report
We use the pygal package to generate the world map of CPI by country. Here's the SVG file.
![](https://github.com/gwang007/pythonexamples/blob/master/process_json/world_cpi.svg)


