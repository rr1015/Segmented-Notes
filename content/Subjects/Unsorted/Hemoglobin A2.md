---
tags: Hemoglobin/hb/variants
dg-publish: true
---
## Hemoglobin A2
- Stage-of-life:: "**Adult**", "**Neonates**"
<!--ID: 1708825864536-->

- Structure:: "**2 alpha**", "**2 delta**"
<!--ID: 1708825864558-->

- Concentration:: **2 - 3%**
<!--ID: 1708787748843-->


# Summary


> [!NOTE]- By STAGE OF LIFE and CONCENTRATION
> ```dataview
> TABLE rows.concentration as "Concentration", rows.file.link as "Variant"
> FROM #Hemoglobin/hb/variants 
> GROUP BY stage-of-life as "Stage of Life"
> SORT rows.file.link asc
> ```

> [!NOTE]- By STRUCTURE
> ```dataview
> TABLE WITHOUT ID file.link, structure, concentration, stage-of-life
> FROM #Hemoglobin/hb/variants 
> SORT structure asc
> ```
