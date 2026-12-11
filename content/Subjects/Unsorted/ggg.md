---
tags: z/r/c
---
```dataview
table
FROM #z
where contains(file.tags, "z") and contains(file.tags, "r")
```
