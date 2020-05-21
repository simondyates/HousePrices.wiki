## Useful Links
Check out the useful links [here](https://github.com/simondyates/HousePrices/wiki/Useful-Links-and-Contact-Details)

Also !!NEW!! check out the [collaboration best practices](https://github.com/simondyates/HousePrices/wiki/Project-Collaboration-Best-Practices).  These are my suggestions so feel free to push back if you don't like them ... or to add more.
## High Level Project Overview
### [Data Cleaning and Encoding](https://github.com/simondyates/HousePrices/wiki/Data-Cleaning-and-Encoding)
* Type conversions
* Handling missing values
* Dummifying nominal variables
* Encoding ordinal variables
* Decision on how to split into in/out of sample
### [Exploratory Data Analysis](https://github.com/simondyates/HousePrices/wiki/Exploratory-Data-Analysis)
* Visualizations
* Computation of informative (non-model) metrics
* Checks for violation of regression assumptions (non-normality, autocorrelation, heteroskedasticity)
* Time dependence (trend, seasonality)
### [Feature Engineering and Selection](https://github.com/simondyates/HousePrices/wiki/Feature-Engineering-and-Selection)
* Creation of additional features (e.g. combinations, powers, transformations)
* Metrics to assess likely independent contribution of a feature (including powers) to a model
* Decision on appropriate normalization of features
### [Model Fitting](https://github.com/simondyates/HousePrices/wiki/Model-Fitting)
* Choice of model families to analyze
_For each model family:_
* Hyperparameter tuning via CV on train
* Fitting on train
### [Model Assessment](https://github.com/simondyates/HousePrices/wiki/Model-Assessment)
* Computation of model test stats (model dependent e.g. coefficient t stats, regression F stat, AIC etc.)
* Selection of best model, accounting for complexity/simplicity
* Test this (ONLY!) on oos
### [Presentation of Analysis Results](https://github.com/simondyates/HousePrices/wiki/Presentation-of-Analysis-Results)
* Motivation: why do we care?
* Research questions of interest
* Methods and results discussion
* Graphical presentation of EDA
* Accuracy of oos predictions, model weaknesses and potential improvements
* Most predictive features / answers to other research questions
* Challenges and Ideas for future work
* Recommendations based on analysis (e.g. building a garage can add $Xk to value in these areas …; value of data to a realtor or seller)
### [Presentation Preparation](https://github.com/simondyates/HousePrices/wiki/Presentation-Preparation)
* Agreeing which speakers address which content
* Rehearsal I and II