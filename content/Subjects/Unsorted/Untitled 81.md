


```dataview
TABLE ("![[" + trymeta + "]]") as sample
FROM #dataview  
SORT DESC
```


```dataviewjs
dv.pages('"#dataview"').where(k => k.trymeta == "exampleProject").forEach(i => {dv.el("p","![[" + i.file.link.path + "]]")})
```







