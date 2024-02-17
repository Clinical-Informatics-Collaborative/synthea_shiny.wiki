```
#
# This is a Shiny web application. You can run the application by clicking
# the 'Run App' button above.
#
# Find out more about building applications with Shiny here:
#
#    http://shiny.rstudio.com/
#

# Load libraries
library(shiny)
library(dplyr)
library(ggplot2)
library(sf)
library(leaflet)

# Read lung cancer patient data
lung_cancer_data <- read.csv("patients.csv")

# Perform data manipulations to calculate survival rate
lung_cancer_data$DEATHDATE <- as.Date(lung_cancer_data$DEATHDATE)
lung_cancer_data$BIRTHDATE <- as.Date(lung_cancer_data$BIRTHDATE)
lung_cancer_data$SurvivalRate <- ifelse(is.na(lung_cancer_data$DEATHDATE), "Alive", "Dead")

# Create Shiny app
shinyApp(
  ui = fluidPage(
    titlePanel("Survival Rate of Cancer Patients by Suburb"),
    mainPanel(
      plotOutput("survivalPlot")
    )
  ),
  server = function(input, output, session) {
    output$survivalPlot <- renderPlot({
      suburb_survival_data <- lung_cancer_data %>%
        group_by(Suburb) %>%
        summarise(
          SurvivalRate = sum(is.na(DEATHDATE)) / n()  # Alive / Total Patients
        )
      
      ggplot(suburb_survival_data, aes(x = Suburb, y = SurvivalRate)) +
        geom_bar(stat = "identity", fill = "skyblue") +
        labs(title = "Survival Rate of Lung Cancer Patients by Suburb",
             x = "Suburb",
             y = "Survival Rate") +
        theme(axis.text.x = element_text(angle = 90, vjust = 0.5, hjust = 1))
    })
  }
)
```