# Task 4: Dynamic Unit Scaling Across the SAC Dashboard Using Buttons and Radio Buttons
## Description

Develop a centralized dynamic unit-scaling functionality in SAP Analytics Cloud (SAC) that allows users to change the numerical display units across an entire dashboard using either individual buttons or a radio button group.

The dashboard may contain 15–20 different widgets, including numeric KPIs, charts, tables, and other visualizations. Users should be able to switch between Billion, Million, and Thousand, and the selected unit should be reflected consistently across all relevant widgets without manually changing the formatting of each widget.
## Functional Requirements
## 1. Unit Selection Using Buttons
- Create three individual buttons on the SAC story:
  - Billion
  - Million
  - Thousand
- When a user clicks any button, the entire dashboard should dynamically update its numerical display based on the selected unit.
- Only the selected unit should be applied across all relevant widgets.
## 2. Unit Selection Using Radio Buttons
- Create a radio button group with three options:
  - Billion
  - Million
  - Thousand
- Allow users to select one unit at a time.
- When the selected radio button changes, all relevant dashboard widgets should automatically update their numerical display.
- Implement the functionality using radio button selection events and scripting.
## 3. Dynamic Dashboard Scaling

The selected unit should be applied consistently across all relevant numerical widgets, including:
- Numeric KPIs.
- Charts and visualizations.
- Tables.
- Other numerical representations.

## 4. Centralized Unit Management
- Maintain a common variable or application-level state to store the currently selected display unit.
- Use a centralized scripting approach to handle the unit conversion and formatting logic.
- Both buttons and radio buttons should trigger the same underlying unit-scaling functionality.
- Avoid duplicating the conversion logic for individual widgets wherever possible.
## 5. Default Unit on Initialization
- Define a default display unit when the story is opened.
- For example, Billion can be selected by default.
- Ensure that the buttons and radio button group reflect the same selected unit during initialization.
## 6. Number Formatting and Scaling
- Apply the appropriate scaling factor based on the selected unit.
- Maintain consistent decimal precision and number formatting across the dashboard.
- Ensure that the unit indicator (B, M, K or the full unit name) is clearly reflected wherever applicable.
## Expected Outcome
Users should be able to control the numerical display of the entire SAC dashboard through either three individual buttons or a single radio button group.
