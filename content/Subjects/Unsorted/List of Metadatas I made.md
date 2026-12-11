```dataviewjs
let pages = dv.pages(`"${dv.current().file.folder}"`);
let keys = new Set();

for (let page of pages) {
  for (let key of Object.keys(page).filter(t => t != "file")) keys.add(key);
}

dv.list(Array.from(keys));
```
