**Project Overview:**

Our main plan is to analyse the survival rate of patients suffering from lung cancer in Australia. 

With lung cancer being one of the leading causes of cancer-related deaths around the world, especially with its late-stage diagnoses and limited treatment options, we would like to investigate the survival rate of lung cancer patients. The analysis we gain from this could potentially contribute valuable data for public health planning, treatment development, or overall awareness of lung cancer. 

**Data Source:**

* We will first obtain data from a more accessible platform, such as the TCGA https://portal.gdc.cancer.gov/projects/CGCI-HTMCP-LC
* Later, when we have gotten used to the bits of this project, we can do this in a more complex scale by obtaining data from redcap, or even generating them ourselves by synthea. 
 

**Data Transformation:**

Data will then be pre-processed so that it’s ready for further analysis. 
* This can be done using python or excel if the file is in the form of csv 
* We can also use OMOP for more complexities 
 

**Data Visualization:**

* The curated data will now be visualized using R Shiny. 
* Some analysis we will investigate: 
> * Comparing survival rate of lung cancer compared to other types of cancer 
> * Factors that may increase or decrease survival rate of lung cancer patients 
> * Gender (peng) 
> * Age (yuan) 
> * Smoker/No (vania) 
> * Treatment being received (peng) 
> * Comorbidity (yuan) 
> * Weight/BMI (vania) 
> * might add more or remove some after we’re more familiar with the data? 
* Each of us will analyse different factors individually, then gather our findings for analysis. 
* We will make use of Kaplan-Meier curves as it is commonly used to analyse survival data in computational biology research. 
* Options of other platforms we might use to develop our visualizations are Python, Tableau, PowerBI 
 

**Data Analysis:**

After we have visualized the different factors, we can gather our findings and draw conclusions from our analysis. 

**Steps we can take to build upon a more complex project: **

When we have successfully done these steps, we can take a bigger step and make our project more complex to continuously improve our analysis. Some ideas for this could involve: 

* Obtaining through redcap so we can use what’s available 
* Generating data ourselves using Synthea so we can customize the data according to our liking. 
* Find external data of patients to look at relationship between demographic and survival rate e.g. socioeconomic status, birthplace, education. 
* Predicting survival of patients currently suffering from lung cancer based on the factors we have analysed above. 
* Verifying the validity of our model. 