# ArcGIS_Arcade

A short project of producing maps and pop ups with ArcGIS Arcade feature

## Project: Renewable Power Plants in North America

This project is to delve deeper about ArcGIS Arcade, an expression language that is lightweight, portable, and secure to customize content and map, created by Esri for ArcGIS applications. With ArcGIS Arcade, it seems to become easier to make annotations for the maps.

There are two datasets involved in this project: renewable power plants in North America and the consequtive administrative boundaries. Upon exploring those datasets, two questions surfaced:
- Where are the renewable plants, their capacity, and their primary energy source?
- For wider study, how much renewable capacity does each state/province have?

## Data (with link)
- Renewable Power Plants (1 MW or more) in North America: [Renewable Energy Power Plants - North American Cooperation on Energy Information / Renewable Power Plants (1 MW+)](https://geoappext.nrcan.gc.ca/arcgis/rest/services/NACEI/energy_infrastructure_of_north_america_en/MapServer/28)
- State boundaries: [World Administrative Divisions](https://services.arcgis.com/P3ePLMYs2RVChkJx/arcgis/rest/services/World_Administrative_Divisions/FeatureServer/0)

## What I built

Two major outputs obtained: pop-ups for power plants and the state where they stand. 

For the plants pop-up, I want to show:
- the plant's capacity,
- the type of energy they primary produce, and
- the percentage of green/renewable energy generated.

To produce this, I used these attributes from the power plant's dataset: Total Capacity (MW), Total Renewable Capacity (MW) and Primary Energy Source. 

For the state pop-up, I want to show for each corresponding state:
- the number of plants,
- total capacity produced by plants, and
- the percentage of renewable energy

I also need a boundary layer to determine the boundaries of each state/province, so I used the world administrative divisions dataset. For the attributes I used, it's similar with the attributes I used for plants pop-up, and also the State/Province/Territory attribute from the divisions dataset. The plants are matched to a state by location, using a specific query through Arcade.

To give you an idea, here are the results:

#### Overview Map

![Map overview](images/overview.png)

I know it seems a bit too zoomed-out, but it's to show the geographical scope of the dataset, which is North America. On the left, you can see the legend, which shows the state boundaries and categories of the plants. For the categories, I want to show which plants are less than 50% renewable, 50% to under 100% renewable, and 100% renewable. Put the 100% renewable as a green dot that is smaller than other categories, since I want to focus more on the other categories.

#### Plants Pop Up

![Plants Pop Up](images/plant_pop_up.png)

From the image above, we can see that the pop up tells a power plant named Springerville about its primary energy source, total capacity, and the percentage of renewable energy it made.

#### State Pop Up

![State Pop Up](images/state_pop_up.png)

From the state pop-up image, it shows some information regarding renewable energy in Arizona. Based on the dataset, which is renewable power plants of 1 MW or more capacity, Arizona has 88 renewable power plants, with 8,009 MW as sum of all those plants' total capacity, and that 77.7% of their total capacity is renewable.

In summary:

| Feature | Expression | What It Does |
|---|---|---|
| Colour categories | [style](expressions/style.arcade) | See map above |
| Labels | [label](expressions/label.arcade) | ![Label](images/label.png) |
| Plant pop-up | [plant](expressions/plant-popup.arcade) | ![Plant](images/plant-popup.png) |
| State pop-up | [state](expressions/state-popup.arcade) | ![State](images/state-popup.png) |

[The Map in ArcGIS](https://arcg.is/0LfnCP2)

## Testing and problem-solving
- Legend showed an extra "Other": [cause, fix]
- State results differed between runs: [what you compared and found]
- Idaho: 3,917 of 3,937 MW renewable (99.5%)

## Limitations
- Only renewable plants are included, so this isn't each state's overall energy mix.
- It shows capacity, not electricity generated or used.

## Next steps
- Shade states by renewable capacity.
- Add an attribute rule in ArcGIS Pro.

## Acknowledgements:
Renewable Power Plants: North American Cooperation on Energy Information (NACEI), August 2017
World Administrative Boundaries: Esri; Garmin International, Inc.
