After generating data using Synthea, we transitioned to Python to prepare the data for visualization. We modified the code from [Xuan Hung's](https://github.com/Clinical-Informatics-Collaborative/socio-economic-data/blob/main/Shiny%20Dashboard/generate-fake-data.ipynb) code.

```
import pandas as pd
import random
import numpy as np

# add another column to show whether patient is still alive or dead

patients = pd.read_csv('patients.csv')
patients['STATUS'] = np.where(patients['DEATHDATE'].isnull(), 'Alive', 'Dead')

columns_to_remove = ['DRIVERS', 'SUFFIX', 'COUNTY', 'BIRTHPLACE', 'ADDRESS', 'CITY', 'STATE', 'FIPS', 'ZIP', 'LAT', 'LON', 'INCOME']

# Drop the specified columns
patients = patients.drop(columns=columns_to_remove)

# create new column to allocate each patient to a random Melbourne Suburb, Postal Code, Income

suburbs = ["Carlton", "Carlton North", "Docklands", "East Melbourne", 
  "Flemington", "Kensington", "Melbourne", "North Melbourne",
  "Parkville", "Port Melbourne", "Southbank", "South Wharf", 
  "South Yarra", "West Melbourne", "Albert Park", "Balaclava",
  "Elwood", "Middle Park", "Ripponlea", "St Kilda", "St Kilda East",
  "St Kilda West", "South Melbourne", "Abbotsford", "Alphington",
  "Burnley", "Clifton Hill", "Collingwood", "Cremorne", "Fairfield",
  "Fitzroy", "Fitzroy North", "Princes Hill", "Richmond"]
postal_codes = ['3000', '3004', '3008', '3010', '3015', '3025']
states = ["Victoria"]
income_ranges = ['<30,000', '30,000-60,000', '60,000-90,000', '90,000-120,000', '>120,000']
weights=[0.6, 0.05, 0.15, 0.15, 0.05]

patients['Suburb'] = patients.apply(lambda x: random.choice(suburbs), axis=1)
patients['Postal Code'] = patients.apply(lambda x: random.choice(postal_codes), axis=1)
patients['State'] = patients.apply(lambda x: random.choice(states), axis=1)

patients['INCOME'] = patients.apply(lambda x: random.choices(income_ranges, weights)[0]
                                          if x['Suburb'] in ["Docklands", "Melbourne"] else random.choice(income_ranges),
                                          axis=1)

patients.head(20)

output_path = '/Users/vaniatjanggra/Desktop/wehi/patients.csv'

# Save the modified DataFrame to a new CSV file
patients.to_csv(output_path, index=False)

```