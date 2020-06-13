## Processing Hook Scripts

GMC Jam Templater has 3 hook scripts that allow you to specify additional processing logic in GML.

- `__JAM_PREPROCESS__(entryVars, globalVars)`: Edit this script to set up additional properties before making per-entry changes.
- `__JAM_PER_ENTRY__(entry, globalVars)`: Edit this script to make changes to each entry in turn. *If you wish to set up automated entry sorting, you must calculate and set `entry[? "Score"]` here!*
- `__JAM_POSTPROCESS__(entryVars, globalVars)`: Edit this script to make final touch-ups or calculate summaries/stats after per-entry changes and sorting are complete.

## Sorting

To enable automated entry sorting:

- Uncomment the `globalVars[? "SortByScore"] = true;` line in `__JAM_PREPROCESS__`.
- Calculate a score value and assign it to `entry[? "Score"]`.

All entries will then be sorted in descending order, according to their respective value in `Score`.

**Example:**
```
var overall = entry[? "Overall"]-1,
	theme = entry[? "Theme"]-1,
	concept = entry[? "Concept"]-1,
	presentation = entry[? "Presentation"]-1,
	story = entry[? "Story"]-1;
entry[? "Score"] = (2*overall+theme+concept+presentation+story)/(8+4*(sign(theme)+sign(concept)+sign(presentation)+sign(story)));
```

## Processing Order

1. All built-in global and entry variables are loaded.
2. `__JAM_PREPROCESS__` runs with the list of all entries and the map of all global variables.
3. For each loaded entry, `__JAM_PER_ENTRY__` is called with that entry and the map of all global variables.
4. If `SortByScore` was set in `__JAM_PREPROCESS__`, the list of entries is sorted by `Score`.
5. `__JAM_POSTPROCESS__` runs with the list of all entries and the map of all global variables.
6. The template is rendered and copied to the clipboard.
