---
tags:
  - CCascpi
  - Clinical_Microscopy
---
> [!infobox|right wikipedia]+ 
> # Adrenal Function Assessment
> 
> - [[Hormones Produced by the Adrenal Cortex]]
> - [[Hormones Produced by the Adrenal Medulla]]
> - [[Selected Adrenal Gland Conditions]]


> [!note]+
> - Only cortisol stimulates the hypothalamus for hormone production
> - Aldosterone is responded by RAAS
> 
> ```mermaid
> 
> flowchart TD
>   %% HPA axis
>   Hyp[Hypothalamus] --> CRH((CRH))
>   CRH --> Pit[Pituitary]
>   Pit --> ACTH((ACTH))
>   ACTH --> Adrenal[Adrenal Glands]
> 
>   %% Medulla subgraph
>   subgraph med[Medulla]
>     Cate((Epinephrine & Norepinephrine))
>     Dop((Dopamine))
>   end
> 
>   %% Cortex subgraph with its 3 zones
>   subgraph ctx[Cortex]
>     ZG[Zona Glomerulosa] --> Ald((Aldosterone))
>     ZF[Zona Fasciculata] --> Cort((Cortisol))
>     ZR[Zona Reticularis] --> And((Androgens))
>   end
> 
>   %% Link Adrenal node to the two parts
>   Adrenal --- med
>   Adrenal --- ctx
> 
> ```