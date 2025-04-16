## Introduction

This document is outline for testing Metro Model software. The goal is to validate the functionality and performance inside the web application which consists of Models, Frontend and End to End testing.

## Objectives

* Ensure behavior of the HomePage
* Verify behavior of the graph in DetailPage
* Confirm behavior of machine learning models

## Scope

### In Scope

* Frontend UI functionality and elements
* Machine learning models
* Full end to end testing

### Out of Scope

* Frontend UI design feedback
* Load and Performance testing

## Test Items

* Frontend: Rendering, filtering and navigation
* Models: Predicting and mapping
* End to End: Graph rendering and labels checking

## Test Cases Summary

ID | Description | Test Type | Status
-- | -- | -- | --
TF1 | Renders all train lines on HomePage | Functional / Positive | Passed
TF2 | Filters train lines with a search query | Functional / Positive | Passed
TF3 | Displays “no result” message on invalid search | Functional / Negative | Passed
TF4 | Navigates to detail page on "View" button click | Functional / Positive | Passed
TM1 | Naive Bayes model prediction test | Model / Positive | Passed
TM2 | Mapping results using Quantile Regression | Model / Positive | Passed
TM3 | Predict Passenger Count using Quantile Regression | Model / Positive | Passed
TE1 | Verify graph presence on DetailPage | E2E / Positive | Passed
TE2 | Validate graph labels | E2E / Positive | Passed
TE3 | Validate updated labels after dropdown change | E2E / Positive | Passed
