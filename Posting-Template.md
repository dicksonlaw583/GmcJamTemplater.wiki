## The Posting Template

The posting template can be customized in the Included File `template.txt`, which by default is designed to look like the current GMC Jam Player's output.

## Printing Variables

Variables can be printed using embedded `@variable@` directives.

**Example:**
```
[b]Best use of Theme:[/b] @BestThemeName@
```

**Result:**

**Best use of Theme:** Sugar and Spice by Alice Anderson

## Looping Through Entries

You can use the `#foreach#` and `#endforeach#` directives to print template content once per entry specified. This can be used to create ranking and comment lists.

- `#foreach#`: Repeat for all ranked entries.
- `#foreach a...b#`: Repeat for all ranked entries from `a` to `b`.
- `#foreach unranked#`: Repeat for all unranked entries.
- `#foreach unranked a...b#`: Repeat for all unranked entries from `a` to `b`.

When specified, rank positions can either be positive to count top-down (e.g. 1 for first, 2 for second, etc.) or negative to count bottom-up (e.g. -1 for last, -2 for second-last, etc.).

**Example:**
```
[b]My Top 3[/b]
[list]
#foreach 1...3#
[*] @Title@
#endforeach#
[/list]

[b]My Bottom 3[/b]
[list]
#foreach -1...-3#
[*] @Title@
#endforeach#
[/list]
```

**Result:**

**My Top 3**
- Game A
- Game B
- Game C

**My Bottom 3**
- Game Z
- Game Y
- Game X

## Global Variables

These built-in variables can be used anywhere in the posting template.

| **Variable** | **Description** |
| :-- | :-- |
| `@BestConceptName@` | The name and author of the entry you voted for Best Concept |
| `@BestDevlogName@` | The name and author of the entry you voted for Best Devlog |
| `@BestPresentationName@` | The name and author of the entry you voted for Best Presentation |
| `@BestThemeName@` | The name and author of the entry you voted for Best Use of Theme |
| `@BestStoryName@` | The name and author of the entry you voted for Best Story |
| `@JamTheme@` | The current GMC Jam Session's theme |
| `@JamTitle@` | The name of the current GMC Jam Session |
| `@RankedEntries@` | The total number of ranked entries |
| `@UnrankedEntries@` | The total number of unranked entries |

## Entry Variables

These built-in variables are only usable between `#foreach#` and `#endforeach#` directives.

| **Variable** | **Description** |
| :-- | :-- |
| `@Authors@` | The authors of the current entry |
| `@Comment@` | The comment given to the current entry |
| `@Concept@` | The numeric value of the "Concept" rating in the current entry (1-5) |
| `@ConceptLabel@` | The text value of the "Concept" rating in the current entry (N/A-Poor-OK-Good-Great) |
| `@Overall@` | The numeric value of the "Overall" rating in the current entry (1-5) |
| `@OverallLabel@` | The text value of the "Overall" rating in the current entry (N/A-Poor-OK-Good-Great)  |
| `@Presentation@` | The numeric value of the "Presentation" rating in the current entry (1-5) |
| `@PresentationLabel@` | The text value of the "Presentation" rating in the current entry (N/A-Poor-OK-Good-Great)  |
| `@Rank@` | The placement rank of the current entry (1...`N`) |
| `@Score@` | The ranking score of the current entry |
| `@Story@` | The numeric value of the "Story" rating in the current entry (1-5) |
| `@StoryLabel@` | The text value of the "Story" rating in the current entry (N/A-Poor-OK-Good-Great) |
| `@Theme@` | The numeric value of the "Theme" rating in the current entry (1-5) |
| `@ThemeLabel@` | The text value of the "Theme" rating in the current entry (N/A-Poor-OK-Good-Great)  |
| `@Title@` | The title of the current entry |
