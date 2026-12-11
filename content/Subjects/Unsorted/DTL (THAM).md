> [!infobox|right wikipedia]+ 
> # DTL (THAM)
> 


# Mobile General Process Flow

```mermaid 
graph
subgraph "Before mobile day" 
  A1["Apply permit for mobile when sent in GC"] --> B1["Prepare materials for mobile team to bring"]
  B1 --> C1["Inform MTOD's to facilitate mobile team when picking up materials."]
end

```


```mermaid
graph
subgraph "During mobile day"
  A2["Chat to get updates from Ms. Stella on the number of clients catered"] --> B2["Open mobile DT kits based on clients catered."]
  B2 --> C2["Download mobile data and upload to IDTOMIS."]
  C2 --> D2["Make transmittal letter before client verification"]
  D2 --> E2["Client Consent. Have custom code be written on the CCF forms."]
  E2 --> F2["Initial Screening."]
  F2 --> G2["Print results."]
  G2 --> H2["File CCF."]
  H2 --> I2["Print transmittal (company and laboratory), results sheet, individual results. Deliver to 2nd floor."]
  I2 --> J2["Upload billing to Zoho."]
end
```

- Before mobile day
	- Apply permit for mobile when sent in GC
	- Prepare materials for mobile team to bring
	- Inform MTOD's to facilitate mobile team when picking up materials.
- During mobile day
	- Chat to get updates from Ms. Stella on the number of clients catered
	- Open mobile DT kits based on clients catered.
	- Download mobile data and upload to IDTOMIS.
	- Make transmittal letter before client verification
	- Client Consent. Have custom code be written on the CCF forms.
	- Initial Screening. 
	- Print results.
	- File CCF.
	- Print transmittal (company and laboratory), results sheet, individual results. Deliver to 2nd floor.
	- Upload billing to Zoho.

# Transferring mobile data (.sql) to IDTOMIS


```mermaid
graph TD


A("1. Upload mobile data (.sql) from remote laptop to DTL email.") --> B
B("2. Download mobile data (.sql) from DTL email to DTL computer.") --> C
C("3. Upload mobile data (.sql) to IDTOMIS:") 



subgraph A

direction RL

C --> D

D("1. DTO
1. Upload RCO data
2. Browse file
3. Select mobile data (.sql)
4. Upload")

end

```

# IDTOMIS

1. Release DTO
2. Batch client verification
3. Verify 
	- Before clicking, make transmittal letter 
	- Put sign on computer to not disturb since verification process takes a while to finish.
	- Always alphabetized
## Client Consent
1. Done after transmittal letter
2. Release
3. Print
4. Wet signature

# Transmittal letter
1. Open mobile folder
2. Open month folder
3. Open recent mobile transmittal (found in desktop)
4. Make a new copy by clicking save as and rename to current mobile.
5. Delete patient information
6. Change date
7. Go back to IDTOMIS (window seen before clicking verify)
8. ctrl + A, ctrl + C 
9. Paste in excel 
10. Print transmittal form - 2 copies (1 lab, 1 company)

# Notes

## Mobile
- Not transmitted 
	- code is not arranged
	- with Permit no. - from mobile
	- without Permit no. - walk-in
- Positive samples 
	- put in freezer
	- pack for confirmatory
- Discard negative samples immediately
- Send results and transmittal to mobile team
- Always log when releasing
- Yellow folder (Negative)
- Blue notebook - mobile, positive, for confirmatory