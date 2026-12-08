# ArcGIS_Arcade
A short project of producing maps and pop ups with ArcGIS Arcade feature


# Renewable Power Plants in North America: an ArcGIS Arcade Project

[One or two sentences on what the map shows.] [Link to the public map]

![Map overview](images/overview.png)

## Questions
- Where are the renewable plants, and which also use other sources?
- How much renewable capacity does each state or province have?

## Data
- Plants (1 MW or more): [publisher, link, reference period]
- State boundaries: [layer name, link]

## What I built
| Feature | Expression | Example |
|---|---|---|
| Colour categories | [style](expressions/style.arcade) | See map above |
| Labels | [label](expressions/label.arcade) | ![Label](images/label.png) |
| Plant pop-up | [plant](expressions/plant-popup.arcade) | ![Plant](images/plant-popup.png) |
| State pop-up | [state](expressions/state-popup.arcade) | ![State](images/state-popup.png) |

## Testing and problem-solving
- Legend showed an extra "Other": [cause, fix]
- State results differed between runs: [what you compared and found]
- Idaho: 3,917 of 3,937 MW renewable (99.5%)

## Limitations
- Only renewable plants are included, so this isn't each state's overall energy mix.
- It shows capacity, not electricity generated or used.
- Quebec state-name matching has not been verified.

## Next steps
- Shade states by renewable capacity.
- Add an attribute rule in ArcGIS Pro.
