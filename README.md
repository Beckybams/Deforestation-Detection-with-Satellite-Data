Deforestation-Detection-with-Satellite-Data
📌 Project Overview

Deforestation-Detection-with-Satellite-Data is a machine learning project that uses synthetic satellite data to identify areas experiencing deforestation. The dataset simulates vegetation and land cover indicators commonly derived from remote sensing imagery to support environmental monitoring and conservation planning.

🎯 Objective

To detect deforestation patterns using satellite-derived indicators such as NDVI and tree cover percentage, and classify affected regions using a simple rule-based labeling approach.

📊 Dataset Description

The dataset (500 synthetic records) contains the following features:

Region_ID – Unique identifier for each location

Latitude – Geographic coordinate

Longitude – Geographic coordinate

Date – Observation date

NDVI_Value – Normalized Difference Vegetation Index (0.1 – 0.9)

Tree_Cover_Percentage – Estimated tree coverage (10% – 100%)

Deforestation_Label –

1 = Deforestation detected

0 = No deforestation

Labeling Rule (Synthetic Logic)

Deforestation is flagged when:

NDVI < 0.3

Tree Cover < 40%

🛠 Technologies Used

Python

openpyxl (Excel export)

Random synthetic data generation

Basic rule-based classification

🚀 How to Use

Open the Excel file:

Deforestation-Detection-with-Satellite-Data.xlsx

Load into Python (optional):

import pandas as pd
df = pd.read_excel("Deforestation-Detection-with-Satellite-Data.xlsx")
print(df.head())

Apply machine learning models (e.g., Logistic Regression, Random Forest) for predictive analysis.

🌍 Applications

Environmental monitoring

Climate change research

Forest conservation planning

Policy impact evaluation

📌 Future Improvements

Integrate real satellite imagery (e.g., from NASA or European Space Agency)

Add rainfall, temperature, and soil moisture features

Deploy a real-time monitoring dashboard
