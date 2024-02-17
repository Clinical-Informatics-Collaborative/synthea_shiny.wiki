```
#
# This is a Shiny web application. You can run the application by clicking
# the 'Run App' button above.
#
# Find out more about building applications with Shiny here:
#
#    https://shiny.posit.co/
#

# Load libraries
library(shiny)
library(dplyr)
library(ggplot2)
library(sf)

# Read lung cancer patient data
lung_cancer_data <- read.csv("patients.csv")

# Perform data manipulations to calculate survival rate
lung_cancer_data$DEATHDATE <- as.Date(lung_cancer_data$DEATHDATE)
lung_cancer_data$BIRTHDATE <- as.Date(lung_cancer_data$BIRTHDATE)
lung_cancer_data$SurvivalRate <- ifelse(is.na(lung_cancer_data$DEATHDATE), "Alive", "Dead")

# Create Shiny app
shinyApp(
  ui = fluidPage(
    titlePanel("Survival Rate of Cancer Patients by Gender"),
    mainPanel(
      plotOutput("survivalPlot")
    )
  ),
  server = function(input, output, session) {
    output$survivalPlot <- renderPlot({
      gender_survival_data <- lung_cancer_data %>%
        group_by(GENDER) %>%
        summarise(
          SurvivalRate = sum(is.na(DEATHDATE)) / n()  # Alive / Total Patients
        )
      
      ggplot(gender_survival_data, aes(x = GENDER, y = SurvivalRate, fill = GENDER)) +
        geom_bar(stat = "identity", position = "dodge", color = "black") +
        labs(title = "Survival Rate of Lung Cancer Patients by Gender",
             x = "Gender",
             y = "Survival Rate") +
        scale_fill_manual(values = c("M" = "skyblue", "F" = "pink")) +
        theme_minimal() +
        scale_y_continuous(limits = c(0, 0.2), breaks = seq(0, 0.2, by = 0.01))
    })
  }
)
```