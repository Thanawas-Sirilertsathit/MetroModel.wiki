# Test Scenario: Frontend

Verify the behavior of HomePage

## Description

### Preconditions

* Having HomePage in frontend with train line cards, search query and view button.

### Steps

* Check the number of cards in the HomePage
* Try using Search query
* Check the result when search not match with any train lines
* Navigate using the View button in the train line card

### Expected result

* 8 cards of train lines
* 1 card of train line after using search
* 1 card shows No matching train line
* Navigate to detail page

## Test cases involved

* TF1
* TF2
* TF3
 
# Test Scenario: Models

Verify the behavior of Data analytics models

## Description

### Preconditions

* Having Naive Bayes and Quantile Regression models of train line.

### Steps

* Create instance of models
* Train the models
* Predict the value using Naive Bayes
* Map the value by rating
* Predict the value using Quantile Regression

### Expected result

* The same size array with the original dataframe with prediction value of Passenger Rating
* Passenger Rating column
* The same size array with the original dataframe with prediction value of Passenger Count
 
## Test cases involved

* TM1
* TM2
* TM3

# Test Scenario: End to End

Verify the graph in DetailPage

## Description

### Preconditions

* Have a running backend and frontend in the background.

### Steps

* Open the HomePage
* Search for train line
* Go into DetailPage using View button
* Check the graph
* Check the graph labels
* Change the dropdown option and check the graph labels

### Expected result

* Graph existence
* X-axis label = Time (Hour) Y-axis label = Passenger Count
* X-axis label = Time (Hour) Y-axis label = selected attribute

## Test cases involved

* TE1
* TE2
* TE3
