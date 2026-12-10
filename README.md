# ArcGIS_Arcade

A short project of producing maps and pop ups with ArcGIS Arcade feature

## Project: Renewable Power Plants in North America

This project is to delve deeper about ArcGIS Arcade, an expression language that is lightweight, portable, and secure to customize content and map, created by Esri for ArcGIS applications. In this project, I used Arcade in defining styling, labeling, and pop-ups of the maps.

There are two datasets involved in this project: renewable power plants in North America and the consequtive administrative boundaries. Upon exploring those datasets, two questions surfaced:
- Where are the renewable plants, their capacity, and their primary energy source?
- For wider study, how much renewable capacity does each state/province have?

## Data (with link)
- Renewable Power Plants (1 MW or more) in North America: [Renewable Energy Power Plants - North American Cooperation on Energy Information / Renewable Power Plants (1 MW+)](https://geoappext.nrcan.gc.ca/arcgis/rest/services/NACEI/energy_infrastructure_of_north_america_en/MapServer/28)
- State boundaries: [World Administrative Divisions](https://services.arcgis.com/P3ePLMYs2RVChkJx/arcgis/rest/services/World_Administrative_Divisions/FeatureServer/0)

## What I built

Two major outputs obtained: pop-ups for power plants and the state where they stand. 

For the plants pop-up, I want to show:
- the plant's name and capacity,
- the primary energy source, and
- the percentage of green/renewable energy.

To produce this, I used these attributes from the power plant's dataset: Total Capacity (MW), Total Renewable Capacity (MW) and Primary Energy Source. 

For the state pop-up, I want to show for each corresponding state:
- the number of plants,
- sum of total capacity of plants, and
- the percentage of renewable energy

I also need a boundary layer to determine the boundaries of each state/province, so I used the world administrative divisions dataset. For the attributes I used, it's similar with the attributes I used for plants pop-up. For the state, I did plant-to-state spatial matching with Intersects function.

To give you an idea, here are the results:

### Overview Map

![Map overview](images/overview.png)

This map shows the geographical scope of the dataset, which is North America. On the left, you can see the legend, which shows the state boundaries and categories of the plants. For the categories, I want to show which plants are less than 50% renewable, 50% to under 100% renewable, and 100% renewable. Put the 100% renewable as a green dot that is smaller than other categories, since I want to focus more on the other categories.

### Plants Pop Up

![Plants Pop Up](images/plant_pop_up.png)

From the image above, we can see that the pop up tells a power plant named Springerville about its total capacity, the percentage of renewable capacity, and if the renewable percentage is below 50%, its primary renewable energy source will be shown, and the percentage will turn red.

### State Pop Up

![State Pop Up](images/state_pop_up.png)

From the state pop-up image, it shows some information regarding renewable energy in Arizona. Based on the dataset, which is renewable power plants of 1 MW or more capacity, Arizona has 88 renewable power plants, with 8,009 MW as sum of all those plants' total capacity, and that 77.7% of their total capacity is renewable.

In summary:

| Feature | What it does | Fields used | Code |
|---|---|---|---|
| Color categories | Groups plants as below 50%, 50% to under 100%, and 100% renewable; returns a category, or "No data" if values are missing | Total Capacity (MW), Total Renewable Capacity (MW) | [color_categories.txt](code/color_categories.txt) |
| Labels | Shows plant name and capacity (MW), visible when zoomed in | Facility Name, Total Capacity | [labels.txt](code/labels.txt) |
| Plant pop-up | Shows total capacity, main energy source, and renewable share; adds the primary renewable source and red-color to the share when the share is below 50% | Primary Energy Source, Primary Renewable Energy Source, capacity fields | [plant_pop_up.txt](code/plant_pop_up.txt) |
| State pop-up | Finds the plants inside the clicked state or province and shows their count, total capacity and renewable share | State name (boundary layer), plant capacity fields | [state_pop_up.txt](code/state_pop_up.txt) |

#### To see the interactive maps:

[The Map in ArcGIS Map Viewer](https://arcg.is/0LfnCP2)

_(Opens in ArcGIS Map Viewer, no sign-in needed. Click a plant or a state for its pop-up.)_

## Some dilemmas and how I solved it

#### Legend showed an extra "Other"

Before the current color categories, I've tried using the Primary Energy Source field. It has 10 categories, but if I looked at the legend, there were 11 categories (sorry I did not take a screenshot). There were 2 'Other' categories. The dataset indeed has its own 'Other' category, but how can there be another one? It seems that the second 'Other' category came from the Map Viewer's built-in group for blank or unmatched values. The field itself has no blank values. To avoid the confusion, I switched to the renewable-share categories used in the final map.

#### State results differed between runs

While building the state pop-up, I noticed that some totals shown in the expression editor were different from the ones in the pop-up. For example, Idaho's renewable capacity appeared as 3,861 MW in one place and 3,917 MW in another. After repeating the check at different zoom levels, the pop-up gave consistent results: Idaho has 3,917 MW of renewable capacity out of 3,937 MW total (99.5%). This may be related to the spatial-query point under Limitations, but I haven't confirmed it.

#### Formatting did not work in an attribute expression

Bold and coloring style did not appear when I used an attribute expression available in the Pop-ups toolbar. I moved the code into an Arcade content block, which supports the formatting.

## Limitations

- Only renewable plants are included, and those with capacity of 1 MW or more, so this isn't each state's overall energy mix.
- It shows as capacity, rather than generated electricity or used.
- Plants are matched to states by a spatial query, that is Intersects, so the count of plants of each state might differ with the actual.
- Plant dataset referenced in 2017.

## Next steps

- Shade states by renewable capacity.
- Add an attribute rule in ArcGIS Pro.

## Acknowledgement
Renewable Power Plants Dataset: North American Cooperation on Energy Information (NACEI), August 2017.
Administrative Divisions Dataset: Esri; Garmin International, Inc.
