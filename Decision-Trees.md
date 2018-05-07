This step of capturing patterns from data is called **fitting** or **training** the model.The data used to fit the model is called the training data.

    The point at the bottom where we make a prediction is called a leaf.
### How does the tree know what splits to make? 
There are several different approaches to building decision trees. The The most common is to pick the **feature and value** that will split our data into sub-groups that are as **homogenous** as possible. So if you're trying to predict the weight of a set of birds made up of ostriches and hummingbirds, it makes sense to split the dataset based on the species of the birds since the weights of the ostriches are closer to each other than to the weights of the hummingbirds.

    # load in packages we'll use
    library(tidyverse) # utility functions
    library(rpart) # for regression trees
    library(randomForest) # for random forests

    # read the data and store data in DataFrame titled melbourne_data
    melbourne_data <- read_csv("../input/melb_data.csv")
### Prediction target

1. Choose which column you want to predict. This column is called the prediction target. For this example, we'll be predicting the "Price" variable.

2. Select the target variable you want to predict. You can get a list of the columns in a data frame using the function col_names(), which is done for you in the cell below.
Fit a model that can predict your target variable using the following predictors:

     LotArea
     YearBuilt
     Condition1 (how close to the main road the house is)
     FullBath
     BedroomAbvGr
     TotRmsAbvGrd
3. Make a few predictions with the predict() function and print them out.

4. Optional: Plot the decision

### Build your model
    - Define: what type of model will it be? A decision tree? Some other type of model? Some other parameters of the model type are specified too.
    -Fit: Capture patterns from provided data. This is the heart of modeling
    - Predict: 
    - Evaluate: Determine how accurate the model's predictions are.
### rpart() function

    prediction_target ~ predictor1 + predictor2 + preditor3

     #train a decision tree based on our dataset 
     fit <- rpart(Price ~ Rooms + Bathroom + Landsize + BuildingArea +
             YearBuilt + Lattitude + Longtitude, data = melbourne_data)

    # plot our regression tree 
    plot(fit, uniform=TRUE)
    # add text labels & make them 60% as big as they are by default
    text(fit, cex=.6)

    print("Making predictions for the following 5 houses:")
    print(head(melbourne_data))

    print("The predictions are")
    print(predict(fit, head(melbourne_data)))

    print("Actual price")
    print(head(melbourne_data$Price))

### How do we know if our model is good?
**Mean Absolute Error** (also called MAE)

    error=actual−predicted
With the MAE metric, we take the absolute value of each error. This converts each error to a positive number. We then take the average of those absolute errors. This is our measure of model quality. In plain English, it can be said as

    On average, our predictions are off by about X.
We can get the MAE for our model using the mae() function, from the modelr package. The mae() function takes in a model and the dataset to test it against.

    # package with the mae function
    library(modelr)

    # get the mean average error for our model
    mae(model = fit, data = melbourne_data)
### Overfitting VS Underfitting

**overfitting**, where a model matches the training data almost perfectly, but does poorly in validation and other new data.
When a model fails to capture important distinctions and patterns in the data, so it performs poorly even in training data, that is called **underfitting**.

_maxdepth_

provides a very sensible way to control overfitting vs underfitting. The more leaves we allow the model to make, the more we move from the underfitting area in the above graph to the overfitting area.

***
### Random forests

    # fit a random forest model to our training set
    fitRandomForest <- randomForest(Price ~ Rooms + Bathroom + Landsize + BuildingArea +
             YearBuilt + Lattitude + Longtitude, data = splitData$train)

    # get the mean average error for our new model, based on our test data
    mae(model = fitRandomForest, data = splitData$test)