---
cssclasses:
tags:
  - rcHema
  - Hematology
---
> [!infobox|right wikipedia]+ 
> # Acquired Disorders of Coagulation and Fibrinolysis
> - [[Hepatic Disease]]
> - [[Vitamin K Deficiency]]
> - [[Disseminated Intravascular Coagulation]]
> ---
> - [[Primary Fibrinogenolysis]]
> - [[Secondary Fibrinolysis]]



# Primary vs Secondary Fibrinolysis

| #table-column      | Primary       | Secondary   |
| ------------------ | ------------- | ----------- |
| **Fibrinogen**     | **Decreased** | <           |
| **Fibrin monomer** | **None**      | **Present** |
| **Fibrin polymer** | ^             | ^           |
| **Stable clot**    | ^             | ^           |

---

|                         | **Primary Fibrinolysis**                         | **Secondary Fibrinolysis **         |
| ----------------------- | ------------------------------------------------ | ----------------------------------- |
| Trigger / Cause         | Excess plasmin activation without clot formation | Secondary to massive clot formation |
| Main substrate degraded | **Fibrinogen**                                   | **Fibrin (clots)**                  |
| ↓ Fibrinogen due to     | Destroyed by plasmin                             | Converted to fibrin                 |
| Clot presence           | **Absent**                                       | **Present**                         |
|                         | Liver Disease                                    | **DIC**                             |


> [!info]-
> ```mermaid 
> 
> flowchart LR
>   %% Triggers and activation
>   subgraph Triggers
>     TrTitle[Triggers and Causes]
>     A1[Endothelial tPA]
>     A2[Exogenous activators streptokinase or tumor uPA]
>     A3[Liver disease low alpha2 antiplasmin]
>   end
> 
>   subgraph Activation
>     ActTitle[Plasminogen to Plasmin]
>     T1[Plasminogen]
>     T2[Plasmin]
>   end
> 
>   TrTitle --> A1
>   TrTitle --> A2
>   TrTitle --> A3
>   A1 --> T1
>   A2 --> T1
>   A3 --> T1
>   T1 --> T2
> 
>   %% Inhibitors
>   subgraph Inhibitors
>     InTitle[Inhibitors]
>     I1[alpha2 antiplasmin]
>     I2[PAI1]
>   end
>   InTitle --> I1
>   InTitle --> I2
>   I1 -.-> T2
>   I2 -.-> T1
> 
>   %% Primary branch
>   subgraph Primary
>     PTitle[Primary fibrinolysis]
>     P1[No clot present]
>     P2[Plasmin acts in plasma]
>     P3[Fibrinogen degraded]
>     P4[Labs high FDPs normal Ddimer possible low fibrinogen]
>   end
>   T2 --> P2
>   P2 --> P3 --> P4
>   PTitle --> P1
>   P1 --> P2
> 
>   %% Secondary branch
>   subgraph Secondary
>     STitle[Secondary fibrinolysis]
>     S1[Widespread clotting present]
>     S2[Plasmin breaks crosslinked fibrin]
>     S3[FDPs and Ddimer increase fibrinogen consumed]
>     S4[Labs high FDPs high Ddimer low fibrinogen prolonged PT APTT]
>   end
>   T2 --> S2
>   S2 --> S3 --> S4
>   STitle --> S1
>   S1 --> S2
> 
>   %% Fibrinogen nodes
>   P3 --> FG1[Fibrinogen destroyed]
>   S3 --> FG2[Fibrinogen consumed to fibrin]
> 
>   classDef grp fill:#f8f9fa,stroke:#ccc
>   class Triggers,Activation,Inhibitors,Primary,Secondary grp
> 
> ```



[[Hematology - Handouts#^lyeb7j|*]]
[[Hematology - Handouts#^hnk7m5|*]]