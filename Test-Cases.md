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
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>T-F1</td>
      <td>Renders all train lines when enter the HomePage</td>
      <td>Enter the HomePage and count the number of train line cards</td>
      <td>Train lines are cards and listed in the HomePage</td>
      <td>-</td>
      <td>8 for all train line cards</td>
      <td>8 for all train line cards</td>
      <td>Positive test case</td>
      <td>Passed</td>
    </tr>
    <tr>
      <td>T-F2</td>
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
    </tr>
    <tr>
      <td>T-F3</td>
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
    </tr>
  </tbody>
</table>
