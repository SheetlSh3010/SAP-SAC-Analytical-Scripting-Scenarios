# Task 06: Dynamic Table Edit Mode with Save Functionality Using Buttons
## Description

Develop an interactive planning table in SAP Analytics Cloud (SAC) that allows users to switch between View Mode and Edit Mode using two buttons. By default, the Sales data in the table should be displayed in a non-editable state. When the user clicks the Edit button, the Sales measure should become editable, with a visual distinction between editable and non-editable cells.

After making the required changes, users should be able to click the Save button to publish or save the updated Sales values to the corresponding planning version.
## Functional Requirements
## 1. Button Creation

Create two buttons on the SAC story:
- Edit: Enables editing of Sales values in the planning table.
- Save: Saves the changes made by the user to the selected planning version.
## 2. Default View Mode
- When the story is initialized, the table should open in View Mode.
- Sales values should be displayed as non-editable.
- Users should not be able to modify planning data until Edit Mode is enabled.
## 3. Enable Edit Mode

- When the user clicks the Edit button:
- Enable data entry for the Sales measure in the table.
- Make the relevant Sales cells editable.
- Change the background colour or visual formatting of editable cells to distinguish them from non-editable cells.
- Ensure other measures or dimensions remain non-editable.
## 4. Save Functionality
- After entering or modifying Sales values, the user should click the Save button.
- Save or publish the entered planning data to the appropriate planning version.
- Display a success or error message based on the save operation.
- After a successful save, return the table to View Mode.
## 5. Version-Specific Data Saving
- Ensure that the changes are saved to the intended planning version.
- The solution should support the relevant planning version configuration, such as Budget or Forecast.
- Users should be able to verify that the updated Sales values are reflected in the selected version.
## Expected Outcome
The table should initially display Sales values in a non-editable format.

## View Mode
- Sales values cannot be modified.
- Editable formatting is disabled.
  
## Edit Mode
- Clicking Edit enables Sales data entry.
- Editable cells are visually highlighted.
- Users can modify Sales values.
  
## Save
- Clicking Save persists the changes to the selected planning version.
- A confirmation message is displayed.
- The table returns to View Mode after successful saving.
