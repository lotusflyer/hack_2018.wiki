# The Steps in a Data Science Project (#4)

(from various sources)

## The steps are:

1.	Discovery and Business Understanding
2.	Data Wrangling
3.	Hypothesis Formation and Modeling
4.	Evaluation and Interpretation
5.	Deployment
6.	Operations


## Discovery and Business Understanding

During the preliminary stage the customer concerns and needs are analyzed. Potential Data Sources are discovered and analyzed. An understanding of a successful outcome is created.

## Data Wrangling

This step involves cleaning the data and reshaping it into a readily usable form for performing data science. This is often the most labor intensive part of the process and can take up to 80% of the project's time.

## Hypothesis Formation and Modeling

In this stage the data is explored, visualizations are created and various statistical tests are run to characterize the data at hand. Preliminary plots and simple models might be used to test possible relationships among the data features

Feature engineering - transformations on the input data to improve the performance of models - is performed.

Once a satisfactory concept is formed modeling in earnest is begun. Full models are built and evaluated.

## Evaluation and Interpretation.

Of particular importance is to validate the model via various techniques such as testing its quality of predictions against data that has been held back during the "learning phase".

It is likely that different models will be compared against each other. Plots and visualizations may be created to make the operation of the model clearer.

Very often model development is iterative and the previous steps are revisited until a satisfactory outcome is attained.

## Deployment

Deployment takes the form of packaging the model so that it can be run repeatably against new data and the predictions or other data science products (visualizations, reports, etc.) it makes input into other systems. Machine Learning frameworks typically offer ways to do this.

## Operations

Ongoing operations can be complex and the deployed models must be monitored for their performance as models are subject to "concept drift". In large scale deployment 100s or 1000s of models may be deployed and must be managed.
