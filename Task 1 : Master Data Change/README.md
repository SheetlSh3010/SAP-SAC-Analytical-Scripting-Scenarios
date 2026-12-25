# Task 01: Master Data Change Using Data Action with Dynamic Source and Target Parameters
## Description

Develop an interactive Master Data Change functionality in SAP Analytics Cloud (SAC) using Data Actions, where users can select a cell or dimension member from a table to dynamically populate the source parameters and select the target parameters through input controls or dropdowns.

### Functional Requirements
1. Table Selection and Button Trigger
   - Create an SAC table displaying the relevant planning or master data dimensions and measures.
   - Allow users to select a specific cell or dimension member from the table.
   - Provide a button named Master Data Change.
   - When the user selects a cell/member and clicks the button, a popup should open.
2. Popup Design and Layout
   
   Design the popup with two sections side by side:
   
   A. Source Parameters (Left Section)
   - Display the source parameters based on the selected table cell/member.
   - Automatically populate the relevant dimension members and parameter values using the selected cell's context.
   - Source fields should be prefilled and should not require manual user selection, unless editing is explicitly required.
   B. Target Parameters (Right Section)
   - Provide input controls or dropdowns for the target parameters.
   - Allow users to select the required target dimension members or values.
   - Ensure that the available target selections are based on the relevant dimension members and business requirements.
3. Data Action Execution
   - Provide a Run button inside the popup.
   - On clicking Run, pass the source and target parameter values to the configured Data Action.
   - Execute the Data Action using the selected parameter values.
   - Display an appropriate success or error message after execution.
4. Expected Outcome
   - Users should be able to initiate a master data change directly from the table without manually entering source parameters.
   - The selected cell's context should automatically determine the source parameters.
   - Users should only need to select the target values and execute the Data Action.
   - The overall process should be interactive, dynamic, and user-friendly.
