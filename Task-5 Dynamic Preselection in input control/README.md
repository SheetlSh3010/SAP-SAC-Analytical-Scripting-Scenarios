# Task 5: Dynamic Preselection of High-Demand Products in SAC Input Control
## Description

Develop a dynamic Product Dimension Input Control in SAP Analytics Cloud (SAC) that automatically preselects all products classified as High Demand based on a custom property maintained in the Product dimension.

Unlike a dropdown, where the available members can be dynamically restricted, a standard SAC Input Control may display all dimension members. The objective is to configure the Input Control so that all High Demand products are automatically selected when the story is initialized, while other products remain unselected.

The selected products should then control the filtering of the relevant tables and visualizations in the story.
## Functional Requirements
## 1. Product Dimension Property
- Maintain a custom property named Demand in the Product dimension.
- Classify products into the following categories:
  - High Demand
  - Low Demand
  - No Demand
- Use this property to dynamically identify High Demand products.
## 2. Input Control Creation
- Create an Input Control based on the Product dimension.
- Enable multiple-member selection.
- The Input Control may display all available Product dimension members.
- The objective is to ensure that only High Demand products are preselected when the story opens.
## 3. Dynamic Preselection on Story Initialization
- On story initialization, retrieve the Product dimension members whose Demand property is maintained as High Demand.
- Dynamically identify all matching product members.
- Automatically select all identified High Demand products in the Product Input Control.
- Ensure that Low Demand and No Demand products are not included in the initial selection.
## 4. Dynamic Table and Chart Filtering
- Connect the Product Input Control to the relevant tables and charts.
- Once the High Demand products are preselected, the connected widgets should display data for those products only.
- If the user manually changes the selection in the Input Control, the connected widgets should update accordingly.
## 5. Dynamic Property Updates
- If a product's Demand property changes from Low Demand to High Demand, it should automatically be included in the preselection when the story is initialized again.
- Similarly, products whose classification changes from High Demand to Low Demand or No Demand should no longer be preselected.
- Avoid hardcoding individual product IDs or member names in the script.
## Expected Outcome
Whenever a user opens the SAC story, the Product Input Control should automatically preselect all products classified as High Demand based on the dimension property.

Although all Product dimension members may remain visible in the Input Control, only High Demand products should be selected initially.
