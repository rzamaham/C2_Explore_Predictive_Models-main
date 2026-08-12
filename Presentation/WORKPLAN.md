# Workplan

## Basic Project Description

The project aims to enhance understanding of black box models through interpretability methods using real estate data, specifically focusing on rental costs and related parameters.

### Team members

Mahammadali Rzayev, Emre Deveci, Mulachew Masebo, Anastasiia Ivankova

### Main Goal or Research Question

1. How does the number of rooms in a property correlate with its listing price across different regions of Germany?
2. Can we predict the selling price of residential properties based on their characteristics?
3. Is it possible to cluster properties based on their characteristics and market behavior?
4. Can we predict the likelihood of a property selling above or below its listing price?
5. Can we predict the rent price of a property based on its features?
6. Can we visualize rent prices on a map to see spatial patterns?
7. Does the cost of housing depend on the date of announcement/type of housing/floor? Find the most significant factors.
8. Consider the most common city and compare it with Bremen in terms of the presence of gardens, the number of rooms, the presence of elevators, and so on in percentage terms.
9. Look at how factors influence each other in general, such as floor and the presence of a balcony.

### Data

The data was scraped from Immoscout24, the biggest real estate platform in Germany. Immoscout24 has listings for both rental properties and homes for sale, however, the data only contains offers for rental properties. At a given time, all available offers were scraped from the site and saved. This process was repeated three times, so the data set contains offers from the dates 2018-09-22, 2019-05-10 and 2019-10-08.

https://www.kaggle.com/datasets/corrieaar/apartment-rental-offers-in-germany

Additionally, we'll leverage essential papers, documentation, and web resources to enhance our understanding of regression analysis, clustering techniques, and geospatial visualization methods. Additional material would be helpful to further deepen our knowledge and refine our analysis.

### Methods

1. Exploratory Data Analysis (EDA): Understand the distribution and relationships among variables such as the number of rooms, property listing price, location, and amenities across different regions of Germany. Techniques may include data visualization, summary statistics, and correlation analysis.
2. Regression Analysis: Develop predictive models to estimate the selling price of residential properties based on their characteristics. Utilize techniques such as linear regression, decision trees, or ensemble methods like random forests. Explore feature selection and model evaluation techniques to optimize model performance.
3. Clustering Analysis: Group properties based on their characteristics and market behavior using clustering algorithms such as K-means clustering or hierarchical clustering. Explore the interpretation of clusters and assess their usefulness in understanding market segments.
4. Classification Analysis: Predict the likelihood of a property selling above or below its listing price using classification algorithms like logistic regression or decision trees. Investigate feature importance and model interpretability to understand factors influencing the selling price.
5. Regression Modeling for Rent Prediction: Develop regression models to predict the rent price of a property based on features such as living area size, location, energy type, and facilities. Experiment with different regression techniques including Linear Regression, Random Forest, and Gradient Boosting to identify the most accurate predictive model.
6. Geospatial Visualization: Visualize rent prices on a map to identify spatial patterns using geospatial libraries. Plot rent prices by ZIP code or state, and create heatmaps or choropleth maps to visualize the distribution of rents geographically. Explore techniques for interpreting spatial patterns and identifying areas with high or low rent prices.
7. Linear and Logistic Regression for Housing Cost Analysis: Use linear and logistic regressions to analyze the factors influencing the cost of housing, including the date of announcement, type of housing, and floor. Determine the most significant factors affecting housing costs.
8. Basic Statistical Comparison: Compare the most common city with Bremen in terms of various property features such as the presence of gardens, the number of rooms, and the presence of elevators using basic statistical methods.
9. Regression Analysis for Factor Influence: Analyze how factors influence each other, such as floor and the presence of a balcony, using regression techniques to understand their relationships.

### Tools

We will utilize Quarto for documentation purposes due to the team's collective expertise. Python will serve as the primary programming language owing to the team's proficiency and the rich ecosystem of data analysis libraries it offers.
