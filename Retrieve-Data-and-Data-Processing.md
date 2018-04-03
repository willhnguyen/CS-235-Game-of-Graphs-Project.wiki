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
        ... // ALL OTHER INDICATORS
      }
   ],
   "ids": {
           "USA": 0,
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
        },
        ... // ALL OTHER INDICATOR NAMES
    ]
}
```

### Key Definitions
* **data** is an array of objects which contain a country's GDP and CO<sub>2</sub> data.
    * **Country Name** is a string representing the country's official name.
    * **Country Code** is a 3-letter string that abbreviates the country's name.
    * All other keys are dictionaries of years mapped to the corresponding data value for the country in the specified year.
* **ids** is a dictionary of country codes mapped to the corresponding index in the data array.