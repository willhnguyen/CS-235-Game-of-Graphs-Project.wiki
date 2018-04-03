## Where to get the data
The data provided in under the `./data/raw/` folder were retrieved from the following external resources.

* CO2 Emissions per Country: https://data.worldbank.org/indicator/EN.ATM.CO2E.PP.GD
* GDP per Country: https://data.worldbank.org/indicator/NY.GDP.PCAP.KD.ZG
* Climate Change: https://data.worldbank.org/topic/climate-change
* Population: https://data.worldbank.org/indicator/SP.POP.TOTL
* Climate Change Performance Index: https://germanwatch.org/en/ccpi

## Data Processing
The scripts to process the files are found under the `./preprocess/` folder. The `run.sh` script runs all the necessary scripts to generate the data found under the `./data/json/` folder.

```bash
$ ./preprocess/run.sh
```

## JSON Schema
The generated `gdp_co2_combined_data.json` file follows the example schema shown below. All objects listed as empty (i.e. {}) also contain numerical data accessible by year like "GDP Data" and "CO2 Data". Not all countries have data listed for certain years and indicators.

```json
{
   "data": [
      {
         "Country Name": "United States",
         "Country Code":"USA",
         "GDP Data": {
            "1961":0.618121192654826,
            "2016":0.784617711834755
         },
         "CO2 Data":{
            "1990":0.806644590121495,
            "2014":0.302089816003504
         },
        "Population Data": {},
        "Urban population (% of total)": {},
        "Urban population": {},
        "Urban population growth (annual %)": {},
        "Population, total": {},
        "Population growth (annual %)": {},
        "Poverty headcount ratio at $1.90 a day (2011 PPP) (% of population)": {},
        "Prevalence of underweight, weight for age (% of children under 5)": {},
        "Improved sanitation facilities (% of population with access)": {},
        "Notified cases of malaria (per 100,000 people)": {},
        "Community health workers (per 1,000 people)": {},
        "Improved water source (% of population with access)": {},
        "Improved water source, urban (% of urban population with access)": {},
        "Improved water source, rural (% of rural population with access)": {},
        "Mortality rate, under-5 (per 1,000 live births)": {},
        "Primary completion rate, total (% of relevant age group)": {},
        "School enrollment, primary and secondary (gross), gender parity index (GPI)": {},
        "Agriculture, value added (% of GDP)": {},
        "Roads, paved (% of total roads)": {},
        "CPIA public sector management and institutions cluster average (1=low to 6=high)": {},
        "Ease of doing business index (1=most business-friendly regulations)": {},
        "Terrestrial and marine protected areas (% of total territorial area)": {},
        "Marine protected areas (% of territorial waters)": {},
        "Terrestrial protected areas (% of total land area)": {},
        "Annual freshwater withdrawals, total (% of internal resources)": {},
        "Annual freshwater withdrawals, total (billion cubic meters)": {},
        "Population in urban agglomerations of more than 1 million (% of total population)": {},
        "Population living in areas where elevation is below 5 meters (% of total population)": {},
        "Urban population living in areas where elevation is below 5 meters (% of total population)": {},
        "Rural population living in areas where elevation is below 5 meters (% of total population)": {},
        "Droughts, floods, extreme temperatures (% of population, average 1990-2009)": {},
        "GHG net emissions/removals by LUCF (Mt of CO2 equivalent)": {},
        "Disaster risk reduction progress score (1-5 scale; 5=best)": {},
        "SF6 gas emissions (thousand metric tons of CO2 equivalent)": {},
        "PFC gas emissions (thousand metric tons of CO2 equivalent)": {},
        "Nitrous oxide emissions (% change from 1990)": {},
        "Nitrous oxide emissions (thousand metric tons of CO2 equivalent)": {},
        "Methane emissions (% change from 1990)": {},
        "Methane emissions (kt of CO2 equivalent)": {},
        "HFC gas emissions (thousand metric tons of CO2 equivalent)": {},
        "Total greenhouse gas emissions (% change from 1990)": {},
        "Total greenhouse gas emissions (kt of CO2 equivalent)": {},
        "Other greenhouse gas emissions (% change from 1990)": {},
        "Other greenhouse gas emissions, HFC, PFC and SF6 (thousand metric tons of CO2 equivalent)": {},
        "CO2 emissions from solid fuel consumption (% of total)": {},
        "CO2 emissions from solid fuel consumption (kt) ": {},
        "CO2 emissions (kg per 2011 PPP $ of GDP)": {},
        "CO2 emissions (kg per PPP $ of GDP)": {},
        "CO2 emissions (metric tons per capita)": {},
        "CO2 emissions from liquid fuel consumption (% of total) ": {},
        "CO2 emissions from liquid fuel consumption (kt) ": {},
        "CO2 emissions (kt)": {},
        "CO2 emissions (kg per 2010 US$ of GDP)": {},
        "CO2 emissions from gaseous fuel consumption (% of total) ": {},
        "CO2 emissions from gaseous fuel consumption (kt) ": {},
        "CO2 intensity (kg per kg of oil equivalent energy use)": {},
        "Energy use (kg of oil equivalent per capita)": {},
        "Electric power consumption (kWh per capita)": {},
        "Energy use (kg of oil equivalent) per $1,000 GDP (constant 2011 PPP)": {},
        "Renewable energy consumption (% of total final energy consumption)": {},
        "Electricity production from renewable sources, excluding hydroelectric (% of total)": {},
        "Electricity production from renewable sources, excluding hydroelectric (kWh)": {},
        "Renewable electricity output (% of total electricity output)": {},
        "Electricity production from oil sources (% of total)": {},
        "Electricity production from nuclear sources (% of total)": {},
        "Electricity production from natural gas sources (% of total)": {},
        "Electricity production from hydroelectric sources (% of total)": {},
        "Electricity production from coal sources (% of total)": {},
        "Access to electricity (% of population)": {},
        "Foreign direct investment, net inflows (% of GDP)": {},
        "Cereal yield (kg per hectare)": {},
        "Average precipitation in depth (mm per year)": {},
        "Agricultural irrigated land (% of total agricultural land)": {},
        "Forest area (% of land area)": {},
        "Forest area (sq. km)": {},
        "Land area where elevation is below 5 meters (% of total land area)": {},
        "Urban land area where elevation is below 5 meters (% of total land area)": {},
        "Urban land area where elevation is below 5 meters (sq. km)": {},
        "Rural land area where elevation is below 5 meters (% of total land area)": {},
        "Rural land area where elevation is below 5 meters (sq. km)": {},
        "Arable land (% of land area)": {},
        "Agricultural land (% of land area)": {},
        "Agricultural land (sq. km)": {}
      }
   ],
   "ids": {
           "USA": 0
   }
}
```

Indicator names other than "GDP Data", "Population Data", and "CO2 Data" may be obtained from the `climate_change_list.json` file. The value used to access the indicator data in the `combined_data.json` file are the "name" values.

```json
{
    "data": [
        {
            "id": "SP.URB.TOTL",
            "name": "Urban population growth (annual %)"
        }
    ]
}
```

### Key Definitions
* **data** is an array of objects which contain a country's GDP and CO<sub>2</sub> data.
    * **Country Name** is a string representing the country's official name.
    * **Country Code** is a 3-letter string that abbreviates the country's name.
    * All other keys are dictionaries of years mapped to the corresponding data value for the country in the specified year.
* **ids** is a dictionary of country codes mapped to the corresponding index in the data array.