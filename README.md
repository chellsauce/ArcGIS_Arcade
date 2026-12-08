# ArcGIS_Arcade

A short project of producing maps and pop ups with ArcGIS Arcade feature

## Project: Renewable Power Plants in North America

This project is to delve deeper about ArcGIS Arcade, an expression language that is lightweight, portable, and secure to customize content and map, created by Esri for ArcGIS applications. 

There are two datasets involved in this project: renewable power plants in North America and the consequtive administrative boundaries.

## Questions

Upon exploring those datasets, two questions surfaced:
- Where are the renewable plants, their capacity, and their primary energy source?
- For wider study, how much renewable capacity does each state/province have?

## Data (with link)
- Renewable Power Plants (1 MW or more) in North America: [Renewable Energy Power Plants - North American Cooperation on Energy Information / Renewable Power Plants (1 MW+)](https://geoappext.nrcan.gc.ca/arcgis/rest/services/NACEI/energy_infrastructure_of_north_america_en/MapServer/28)
- State boundaries: [World Administrative Divisions](https://services.arcgis.com/P3ePLMYs2RVChkJx/arcgis/rest/services/World_Administrative_Divisions/FeatureServer/0)

## What I built
| Feature | Expression | Example |
|---|---|---|
| Colour categories | [style](expressions/style.arcade) | See map above |
| Labels | [label](expressions/label.arcade) | ![Label](images/label.png) |
| Plant pop-up | [plant](expressions/plant-popup.arcade) | ![Plant](images/plant-popup.png) |
| State pop-up | [state](expressions/state-popup.arcade) | ![State](images/state-popup.png) |

![Map overview](images/overview.png)

![State Map](images/state_pop_up.png)

![Plant Map](images/plant_pop_up.png)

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
