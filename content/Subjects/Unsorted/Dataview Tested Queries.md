---
Nucleus:
  - sanpl
---
# Get specific tags inside the body of a note

```dataview
TABLE L.text AS "tips"
FROM #Hematology 
FLATTEN file.lists AS L
WHERE contains(L.tags, "#tips")
LIMIT 2
```
# Group cell stages by specific characteristics
```dataview
TABLE rows.Nucleus, rows.Size, rows.file.link
FROM #stage and #rbc 
WHERE Cytoplasm
SORT size ASC
FLATTEN NC-Ratio AS groups GROUP BY groups
LIMIT 2
```

# Group methods under the same assay 
```dataview
TABLE rows.file.link as "Method"
FROM #Hematology 
WHERE contains(file.tags, "shp") AND contains(file.tags, "method")
GROUP BY assay as "Assay"
SORT asc
LIMIT 2
```

# Query specific keywords that are found inside of the note
```dataview
table without id L.text, file.name
FROM #Hematology 
flatten file.lists as L
where contains(L.text, "neutrophil")
LIMIT 2
```

# Group according incoming links to note
```dataview
TABLE rows.file.link as "Method"
FROM #method and #shp
GROUP BY file.inlinks as "Assay"
LIMIT 2
SORT asc
```

```dataview
LIST
FROM #Hematology/cbc 
WHERE !contains(file.tags, "hb") and !contains(file.tags, "hct") and !contains(file.tags, "rbcindices")
SORT file.link asc
LIMIT 2
```

# Show metadata inside notes
 `$= dv.current().nucleus`
`=this.nucleus`

# query contents of specific headers
```dataview 
TABLE rows.bullets.text as "References" 
FROM #Hematology  
FLATTEN file.lists as bullets 
WHERE meta(bullets.section).subpath = "Methemoglobin" or meta(bullets.section).subpath = "Sulfhemoglobin" or meta(bullets.section).subpath = "Carboxyhemoglobin" 
SORT file.link desc 
GROUP BY file.link
LIMIT 1
```


this code below breaks the websites, idk  where i got this
> [!info]- LEUKOCYTE NOTES
> ```dataview
> TABLE rows.L.text  
> FROM #Hematology/wbc  
> WHERE file.lists 
> FLATTEN file.lists as L 
> WHERE meta(L.section).subpath = "ADDITIONAL NOTES" and !contains(file.tags, "neutro")
> GROUP BY file.link
> SORT rows.file.link desc
> ```


