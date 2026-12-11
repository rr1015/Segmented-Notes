

> [!NOTE]+
> Find: (?mi)^(\s*>\s*)\[!\s*info\s*\](?:\+)?\s*\R(?=\s*>\s*)
> Replace: \1[!note]+\r\n
> 
> Finds
> ```
> > [!info]+
> >
> 
> > [!INFO]+
> >
> 
> > [!info]
> >
> 
> > [!INFO]
> >
> 
> ```
> 
> Converts to
> ```
> > [!note]+
> ```


> [!NOTE]+
> 
> Find: (?mi)^(\s*>\s*)\[!\s*note\s*\]\+?[ \t]+([^\s\r\n][^\r\n]*)\R(?=\s*>\s*)
> Replace: \1[!info]+ \2\r\n
> 
> From: > [!note]+ With Title
> To: > [!info]+ With Title



