# Task 02: Dynamic Story Filter Based on Active Budget Year Property

## Description

Develop a dynamic filtering mechanism in SAP Analytics Cloud (SAC) that automatically identifies and applies the active Budget Year whenever a user opens or initializes a story. The active year should be determined based on a custom property maintained in the Budget Year dimension, eliminating the need for users to manually select the relevant budget year.

## Functional Requirements
1. Active Budget Year Property
- Maintain a custom property named Active Budget Year in the Budget Year dimension.
- Mark the currently active budget year with Y in this property.
- For example, if 2026 is the active budget year, maintain Y against the 2026 dimension member.
2. Story Initialization
- When a user opens the SAC story, the application should automatically identify the budget year for which the Active Budget Year property is maintained as Y.
- Retrieve the corresponding Budget Year dimension member dynamically.
3. Dynamic Story Filter
- Automatically apply the identified budget year to the story-level filter for the Budget Year dimension.
- The selected year should be visible as the preselected value in the story filter.
- Users should not need to manually select the active budget year every time they open the story.
4. Dynamic Year Updates
- When the active budget year changes in the dimension property, the story should automatically pick up the newly maintained year upon its next initialization.
- Avoid hardcoding specific budget years in the application script.
## Expected Outcome
Whenever a user opens the SAC story, the Budget Year story filter should automatically be populated with the year marked as active (Y) in the Budget Year dimension property.
