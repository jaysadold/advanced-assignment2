# car-crash-fatalities 

Analysis of fatal car crash data set — 01/2019 to 12/2026 and Philadelphia Census data
This repository contains data, analytic code, and findings that support portions of the article, “Relationship Between Poverty and Car Crash Fatalities in Philadelphia,” published Dec 16, 2026. Please read that article, which contains important context and details, before proceeding.

Data
This analysis uses a dataset from the OpenDataPhilly. The data is publically available on opendataphilly.org. 

The spreadsheets come from the following sources:

Name of source:
fatal_crashes.csv
pygris Philadelphia boundary geometry 
Philadelphia Census data 

Each of the spreadsheets contain, among others, the following columns relevant to the analysis:

lat: latitude 
lng: longitude 
STATEFP: fips code for the state of Pennsylvania 
COUNTYFP: fips code for Philadelphia County 
TRACTCE: census tract code 
GEOID: state code (42) + county code (01) + census tract code


B01003_001E: Total population
B19013_001E: Median income 
B02001_002E: Percent population, white
B02001_003E: Percent population, black
B17001_002E: Percent popultaion living under the poverty line

Methodology
The notebook data-analysis.ipynb performs the following analyses:

Part 1: Creating a "geometry" column
I read in the fatal_crashes csv and checked to make sure the latitude and longitude columns were floats. Using GeoPandas, I used the latitude and longitude values of each crash to create a "geometry" column that allows the data to be a shapley value. I set the crs value to 4326 so that the geometry data defines latitude/ longitude world geodetic degree values.


Part 2: Download census tract boundaries for Philadelphia County
I imported the census tract boundaries for Philadelphia county using the pygris library. I changed the crs value of philly_census, the dataframe holding these boundaries, to 4326 so it was using the same coordinate system as the crashes_geometry dataframe holding the geometry points.  

Part 3: Merging philly_census with crashes_geometry
I did a spacial join to merge philly_census with crashes_gemoetry. This gave each crash a GEOID representing the state, county and census tract where the crash took place. 

Part 4: Importing census data
Using an API key, I imported census data and pinged for demographic data showing median income, percent of population living under the poverty line, percent of the population that is black and percent of the population that is white. I renamed the columns for clarity and combined the "state," "county" and "tract" columns so that the GEOID in the census dataframe matched the GEOID in the crashes dataframe. 

Part 5: Merging demographics with crash geographies 
I merged crashes_with_GEOID and demographics along the GEOID column so each crash would include the demographic data of its location.

Part 6: Cleaning the data and creating percentage values
Some of the census data was incomplete. Tracts with under 500 residents or that included large parks and airports did not have demographic information and the median income in these tracts was represented by -66666666. Crashes that occurred in these tracts were filtered out by excluding any crash with a "median income" value less than 0. I turned the number of black residents, white residents and residents living below the poverty line into percentages of the total population so the numbers could be compared across crash locations. 

Part 7: Weighing demographic info bases on number of crashes in a given census tract
To determine the median demographic data for each tract location, demographics were weighted depending on the number of crashes in each tract. If a tract had five crashes and the median income in that tract was 50,000, the value 50,000 would count five times towards the median income of all crash locations. 

Part 8: Mapping the data 
On the map "Fatal Crashes in Philadelphia 2019-2026," each circle represents a census tract. The reddest cicles are tracts with 20 or more fatal crashes. Lighter circles have less crashes, and census tracts with no crashes are not represented on the map. On the map "Povery Rate by Census Tract, Philadelphia," each circle represents a census tract. The redder the circle, the greater percentage of residents live below the poverty line in that census tract. 


Running the analysis yourself
You can run the analysis yourself. To do so, you'll need the following installed on your computer:

Python 3
The Python libraries specified in requirements.txt
Licensing
All code in this repository is available under the MIT License. The data file in the output/ directory is available under the Creative Commons Attribution 4.0 International (CC BY 4.0) license. All files in the data/ directory are released into the public domain.

Feedback / Questions?
Contact Jaysa Dold at jaysa.dold@gmail.com.