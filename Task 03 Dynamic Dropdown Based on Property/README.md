# Task 03: Dynamic Product Dropdown Based on Demand Property
## Description

Develop a dynamic product selection dropdown in SAP Analytics Cloud (SAC) that displays only products classified as High Demand based on a custom property maintained in the Product dimension. When a user opens the story, the dropdown should automatically populate with only high-demand products. Upon selecting a product, the relevant tables and charts in the story should dynamically filter to display data for the selected product.
## Functional Requirements
1. Product Dimension Property
  - Maintain a custom property named Demand in the Product dimension.
  - Classify products into different demand categories:
    - High Demand
    - Low Demand
    - No Demand
  - Each product should have its corresponding demand category maintained in the property.
2. Dynamic Dropdown Creation
- Create a dropdown or input control for the Product dimension in the SAC story.
- On story initialization, dynamically retrieve or filter the Product dimension members based on the Demand property.
- Only products classified as High Demand should be available for selection in the dropdown.
- Products belonging to Low Demand and No Demand categories should not be displayed.
3. Product Selection and Dynamic Filtering
- Allow users to select a product from the dropdown.
- Once a product is selected, automatically apply the selected product as a filter to the relevant table(s) and chart(s).
- Ensure that the displayed data reflects only the selected product.
- The filtering should update dynamically whenever the user changes the product selection.
4. Dynamic Property Updates
- If a product's Demand property changes from Low Demand to High Demand, it should become available in the dropdown when the story is initialized again.
- Similarly, products whose demand classification changes from High Demand to another category should no longer be available.
## Expected Outcome
Whenever a user opens the SAC story, the Product dropdown should contain only products whose Demand property is maintained as High Demand.

Selecting any product from the dropdown should automatically filter the relevant tables and charts to display data corresponding to that product only.
