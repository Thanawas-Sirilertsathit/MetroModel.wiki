<table border="1">
  <thead>
    <tr>
      <th>Test Case ID</th>
      <th>Test Case Description</th>
      <th>Test Steps</th>
      <th>Precondition</th>
      <th>Test Data</th>
      <th>Expected Result</th>
      <th>Actual Result</th>
      <th>Test Type</th>
      <th>Status</th>
      <th>Test Scenario</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>TF1</td>
      <td>Renders all train lines when enter the HomePage</td>
      <td>Enter the HomePage and count the number of train line cards</td>
      <td>Train lines are cards and listed in the HomePage</td>
      <td>-</td>
      <td>8 for all train line cards</td>
      <td>8 for all train line cards</td>
      <td>Positive test case</td>
      <td>Passed</td>
      <td>Frontend</td>
    </tr>
    <tr>
      <td>TF2</td>
      <td>Filters train lines based on search query</td>
      <td>Enter the HomePage and type in Search box at the top right</td>
      <td>
        1. Train lines are cards and listed in the HomePage<br>
        2. Have a working search bar implemented
      </td>
      <td>BTS</td>
      <td>Card with title = BTS (Green line) remains in the page</td>
      <td>Card with title = BTS (Green line) remains in the page</td>
      <td>Positive test case</td>
      <td>Passed</td>
      <td>Frontend</td>
    </tr>
    <tr>
      <td>TF3</td>
      <td>Shows no results message when no match</td>
      <td>Enter the HomePage and type in Search box at the top right</td>
      <td>
        1. Train lines are cards and listed in the HomePage<br>
        2. Have a working search bar implemented
      </td>
      <td>XYZ</td>
      <td>Card with title = No matching train line found! remains in the page</td>
      <td>Card with title = No matching train line found! remains in the page</td>
      <td>Negative test case</td>
      <td>Passed</td>
      <td>Frontend</td>
    </tr>
    <tr>
      <td>T-F4</td>
      <td>Navigates to detail page on View button click</td>
      <td>Enter the HomePage then press View button in the train line card</td>
      <td>
        1. Train lines are cards and listed in the HomePage<br>
        2. Have a working View button implemented
      </td>
      <td>First train line card (SRT)</td>
      <td>Navigate to /detail/1</td>
      <td>Navigate to /detail/1</td>
      <td>Positive test case</td>
      <td>Passed</td>
      <td>Frontend</td>
    </tr>
    <tr>
      <td>TM1</td>
      <td>Naive Bayes prediction test for a train line</td>
      <td>
        1. Create a Naive Bayes model such as ARLNaiveBayes<br>
        2. Train the model<br>
        3. Input the EXAMPLE_DATA and use it to predict the result
      </td>
      <td>
        Having a working Naive Bayes model
      </td>
      <td>EXAMPLE_DATA in constant.py</td>
      <td>The result array with length equals to EXAMPLE_DATA</td>
      <td>The result array with length equals to EXAMPLE_DATA</td>
      <td>Positive test case</td>
      <td>Passed</td>
      <td>Models</td>
    </tr>
    <tr>
      <td>TM2</td>
      <td>Rating map for Quantile Regression test for a train line</td>
      <td>
        1. Create a Naive Bayes model such as ARLNaiveBayes<br>
        2. Train the model<br>
        3. Input the EXAMPLE_DATA and use it to predict the result<br>
        4. Use the output from Naive Bayes to put into the Quantile Regression for mapping the result
      </td>
      <td>
        Having a working Naive Bayes and Quantile Regression model
      </td>
      <td>EXAMPLE_DATA in constant.py</td>
      <td>Column Passenger Rating appears in the output</td>
      <td>Column Passenger Rating appears in the output</td>
      <td>Positive test case</td>
      <td>Passed</td>
      <td>Models</td>
    </tr>
    <tr>
      <td>TM3</td>
      <td>Quantile Regression prediction test for a train line</td>
      <td>
        1. Create a Naive Bayes model such as ARLNaiveBayes<br>
        2. Train the model<br>
        3. Input the EXAMPLE_DATA and use it to predict the result<br>
        4. Use the output from Naive Bayes to put into the Quantile Regression for mapping the result<br>
        5. Use the output of Quantile Regression to predict the value of Passenger Count
      </td>
      <td>
        Having a working Naive Bayes and Quantile Regression model
      </td>
      <td>EXAMPLE_DATA in constant.py</td>
      <td>The result array with length equals to EXAMPLE_DATA</td>
      <td>The result array with length equals to EXAMPLE_DATA</td>
      <td>Positive test case</td>
      <td>Passed</td>
      <td>Models</td>
    </tr>
    <tr>
      <td>TE1</td>
      <td>Verify presence of graph in DetailPage</td>
      <td>
        1. Run both backend and frontend server<br>
        2. Run the script inside the e2e_test folder<br>
        3. The script will open the browser of HomePage and go into DetailPage<br>
        4. Check the existence of the graph inside the DetailPage
      </td>
      <td>
        Having a working frontend and backend
      </td>
      <td>BTS in search query HomePage</td>
      <td>Graph existence</td>
      <td>Graph existence</td>
      <td>Positive test case</td>
      <td>Passed</td>
      <td>End to End</td>
    </tr>
    <tr>
      <td>TE2</td>
      <td>Verify correctness of labels in the graph in DetailPage</td>
      <td>
        1. Run both backend and frontend server<br>
        2. Run the script inside the e2e_test folder<br>
        3. The script will open the browser of HomePage and go into DetailPage<br>
        4. Check the labels of the graph
      </td>
      <td>
        Having a working frontend and backend
      </td>
      <td>BTS in search query HomePage</td>
      <td>X-axis label = Time (Hour) Y-axis label = Passenger Count</td>
      <td>X-axis label = Time (Hour) Y-axis label = Passenger Count</td>
      <td>Positive test case</td>
      <td>Passed</td>
      <td>End to End</td>
    </tr>
    <tr>
      <td>TE3</td>
      <td>Verify correctness of labels in the graph in DetailPage after changing dropdown option</td>
      <td>
        1. Run both backend and frontend server<br>
        2. Run the script inside the e2e_test folder<br>
        3. The script will open the browser of HomePage and go into DetailPage<br>
        4. Change the dropdown option and check the labels of the graph
      </td>
      <td>
        Having a working frontend and backend
      </td>
      <td>BTS in search query HomePage</td>
      <td>X-axis label = Time (Hour) Y-axis label = selected attribute</td>
      <td>X-axis label = Time (Hour) Y-axis label = selected attribute</td>
      <td>Positive test case</td>
      <td>Passed</td>
      <td>End to End</td>
    </tr>
  </tbody>
</table>
