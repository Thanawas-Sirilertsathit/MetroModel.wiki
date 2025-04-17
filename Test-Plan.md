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

## Automatic testing tools involved
* Selenium
* Python unittest
* Vitest

## Test Approach

* For Frontend and Models, tests will be conducted automatically by Github CI (Github workflow).
* For E2E test, test will be conducted manually to run but it will verify automatically.

## Test Types
* Functional testing: Verify application features
* E2E testing: Simulate flow from frontend to backend
* Positive testing: Ensure correct behavior with valid input
* Negative testing: Verify system to handle edge input or invalid input

## Test Cases Summary

ID | Description | Test Type | Status
-- | -- | -- | --
TF1 | Renders all train lines on HomePage | Functional / Positive | Passed
TF2 | Filters train lines with a search query | Functional / Positive | Passed
TF3 | Displays “no result” message on invalid search | Functional / Negative | Passed
TF4 | Navigates to detail page on "View" button click | Functional / Positive | Passed
TM1 | Naive Bayes model prediction test | Functional / Positive | Passed
TM2 | Mapping results using Quantile Regression | Functional / Positive | Passed
TM3 | Predict Passenger Count using Quantile Regression | Functional / Positive | Passed
TE1 | Verify graph presence on DetailPage | E2E / Positive | Passed
TE2 | Validate graph labels | E2E / Positive | Passed
TE3 | Validate updated labels after dropdown change | E2E / Positive | Passed

## Test Environment

* Frontend: Vue server and components
* Backend: Django server
* Test Data: EXAMPLE_DATA in constant.py
* Tools for E2E testing: Selenium and script in e2e_test folder
* Github CI: Vitest and Unittest (Github workflow)
