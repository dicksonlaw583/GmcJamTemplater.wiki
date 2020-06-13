## Writing Comments

Comments can be written as usual. You can also include GMC BBCode as-is into your comments, which will appear as GMC-compatible styling when rendered to your clipboard.

**Example:**
```
[i]This is an example comment.[/i]
```

**Result:**

_This is an example comment._

## Attaching Variables to Entries

Variables can be attached to entries using lines in this form:

```
#variable=value#
```

The value will be automatically converted to a real value if able; otherwise the value remains as a string.

**Example:**
```
#Demerits=1.5#
```
This variable can then be accessed as `@Demerits@` in the template, or `entry[? "Demerits"]` in the `__JAM_PER_ENTRY__` processing hook script.