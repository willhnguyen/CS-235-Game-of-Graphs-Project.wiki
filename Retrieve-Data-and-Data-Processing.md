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
The generated `gdp_co2_combined_data.json` file follows the example schema shown below.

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
         }
      }
   ],
   "ids": {
           "USA": 0,
   }
}
```

### Key Definitions
* **data** is an array of objects which contain a country's GDP and CO<sub>2</sub> data.
    * **Country Name** is a string representing the country's official name.
    * **Country Code** is a 3-letter string that abbreviates the country's name.
    * **GDP Data** is a dictionary of years mapped to the corresponding GDP value for the designated country in that specified year.
    * **CO2 Data** is a dictionary of years mapped to the corresponding CO<sub>2</sub> value for the designated country in that specified year.
* **ids** is a dictionary of country codes mapped to the corresponding index in the data array.