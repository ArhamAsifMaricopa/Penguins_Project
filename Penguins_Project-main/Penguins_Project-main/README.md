# Name and Date
Arham Asif, December 15 2026

# Penguins Analysis
This project extracts and reviews information from penguins in terms of their bill length, bill depth, and flipper length, and comparing them to see if they have a correlation with the body mass or the species of the penguins. This information was collected from 333 penguins. This would review information about the penguins' body mass, gender, bill length, bill depth, and flipper length of these 333 penguins.

## Analysis Question
Does bill length, bill depth, or flipper length affect the body mass of the penguin or the species of the penguin?

## Project contents and files
`data/raw/penguins.csv`
`notebooks/analysis.ipynb`
`output/figures/penguin_mass_vs_bill_depth.png`
`output/figures/penguin_mass_vs_bill_length.png`
`output/figures/penguin_mass_vs_flipper_length.png`
`output/figures/species_vs_bill_depth.png`
`output/figures/species_vs_bill_length.png`
`output/figures/species_vs_flipper_length.png`

## Assistance
I used Copilot to help with some of the code and troubleshooting. Even though some of the code might be generated with Copilot, I did some of the code by myself as well. I am not paying money to upgrade the Copilot. I also got help from one of my classmates from Edward and from my instructor on helping to get started with the final project.

"I am Microsoft Copilot powered by the GPT-5 chat model." - Copilot

## Data Source
import pandas as pd

df_penguins = pd.read_csv('../data/raw/penguins.csv')

## Setup Steps
1. I imported all the packages and loaded the penguins.csv dataset and displayed the first 15 rows of the penguins data
2. I used .info() to count the sample size of the penguins and the number of columns in the dataset
3. I used .describe() to count the sample size of the 5 columns except penguin species and island as well as viewing the penguins with the lightest and heaviest body mass.
4. I used .isna().sum() to count how many of the rows contain missing value in each one of the columns as well as finding the total of missing values using .isna().sum().sum() function.
5. I cleaned and removed all the rows containing missing values so the dataset contains no missing values and is ready to do the p-tests.
6. I graphed the measurements bill_length_mm, bill_depth_mm, and flipper_length_mm in correlation with body_mass_g and species as visulizations to see all the data points plotted on each of these six graphs.
7. I added the limitations and bias considerations markdown cell to view the mistakes and inaccuracies of the dataset.
8. I added the df.penguins docstring and call the docstring out with help()
9. I used correlation with bill_length_mm, bill_depth_mm, and flipper_length_mm in correlation to body_mass_g as well as running p-tests to view that these measurements play a role on the penguin's body mass.
10. I used correlation with bill_length_mm, bill_depth_mm, and flipper_length_mm in correlation to species as well as running p-tests to view that these measurements play a role on the penguin's species.
11. I summarized the analysis to compare and restate the calculations I did on steps 9 and 10 to see either penguin's species or penguin's body mass afects more on these three measurements.
12. I answered question 1 on my analysis to review and predict whenever a reader or ana analyst would see this notebook, and run it to check any errors or inaccuracies of the dataset.
13. I answered question 2 on my analysis to help colleagues on where exactly they can find the notebook, the chart figures, and the README.md file in the respective cells.
14. I wrote a reflection analysis on my overall experience with the course to view how much I like the course and what chaalenges or obstacles I face in this course.

## Findings
1. I viewed the penguins.csv dataset, I noticed that this dataset contains missing values, so I used .isna().sum() to find how many rows contain missing values in each one of the columns and cleaned the dataset so that the dataset runs without missing values.
2. I graphed six charts with penguins general information like body_mass_g and species as x-columns and their specific measurements like bill_length_mm, bill_depth_mm, and flipper_length_mm as y-columns, I discovered that graphing body_mass_g as x-column and bill_depth_mm as y-column displays a weird graph were the data points are clustered almost exclusively in the two spots like I see a graph with data points almost only clustered and formed as two ellipses as seen in the graph. (This is the graph with data points colored green and shaped as triangles)
3. After correlating bill_length_mm, bill_depth_mm, and flipper_length_mm with body_mass_g and species and running p-tests, I was shocked to see that the p-values are so imaginably small that I have to use :.3e notation instead of :.3f, that's just how small these p-values become.
4. After corrleating and running p-tests, I discovered that "THE PENGUIN SPECIES SHOWS MORE EVIDENCE IN THE ROLE OF PENGUIN'S BILL LENGTH, BILL DEPTH, AND FLIPPER LENGTH THAN THE PENGUIN'S BODY MASS" as the evidence was shown after the results that penguin species has smaller p-values of these measurements than penguin body mass.

## Limitations
This dataset contains missing values that needed to be cleaned therefore slightly skewing the results and calculations as the dataset began with 344 rows and then reduced to 333 cleaned rows.
