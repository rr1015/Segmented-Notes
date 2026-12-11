---
tags:
  - rcCC
  - Clinical_Chemistry
---
> [!infobox|right wikipedia]+ 
> # Steps in Automated Analysis
> 

|     |                       |                                                                                                                                                                                                                                 |
| --- | --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | **Sample ID**         | Usually by **bar code reader**                                                                                                                                                                                                  |
| 2   | **Test selection**    | Usually communicated by **LIS**                                                                                                                                                                                                 |
| 3   | **Sampling**          | Usually **closed-tube sampling** from primary collection tubes. <br>- Some analyzers have **short sample & clot detection**                                                                                                     |
| 4   | **Reagent delivery**  | - Usually by **syringes**, **pumps**, or **pressurized reagent bottles**. <br>- Vitros uses **dry slides**. <br>- Some offer **reagent inventory**                                                                              |
| 5   | **Chemical reaction** | **Mixing & incubation**                                                                                                                                                                                                         |
| 6   | **Measurements**      | **Visible & UV spectrophotometry**, **ion selective electrodes**, **fluorescence polarization**, **chemiluminescence**, **bioluminescence**. <br>- Most offer **automatic dilution** & **retesting** when linearity is exceeded |
| 7   | **Data handling**     | Concentration derived from **calibration curve** stored in analyzer                                                                                                                                                             |
| 8   | **Reporting**         | Usually reported to LIS through **interface**                                                                                                                                                                                   |
| 9   | **Troubleshooting**   | Can be done remotely by **modem** on many analyzers                                                                                                                                                                             |

# Steps in Automated Analysis

> [!NOTE]+
> In clinical chemistry, automation is the mechanization of the steps in the procedure. The major processes performed by an automated analyzer can be divided into: (a) specimen identification and preparation, (b) chemical reaction, and (c) data collection and analysis.

> [!example]+ # Identification and Preparation
> 
> 
> > [!info]- 1. Sample Identification
> > 
> > - this is usually done by reading the bar code
> > - this information can be entered manually
> 
> > [!info]- 2. Determine test(s) to Perform
> > 
> > 
> > - the LIS communicates to the analyzer which test(s) have been ordered
> > 
> > 
> > 
> > 
> > |                              |                                                                                           |
> > | ---------------------------- | ----------------------------------------------------------------------------------------- |
> > | **01 Specimen Preparation**  | Robotics (Front-end automation)                                                           |
> > | **02 Sample Identification** | - Bar Code<br>- Manual entry<br>- LIS communicates to the analyzer which tests to perform |
> > 
> > 
> > 
> > > [!NOTE]+
> > > - preparation of the sample for analysis has been and remains a manual process in most laboratories
> > > - an alternative to manual preparation is to automate this process by using robotics or front-end automation to handle the specimen through these steps and load the specimens onto the analyzer
> > > - the sample must be properly identified and its location in the analyzer must be monitored throughout the test
> > > - the simplest means of identifying a sample is by placing a manually labelled sample cup in the numbered analysis position on the analyzer in accordance with a manually prepared worksheet or a computer-generated load list
> > > - the most sophisticated approach that is commonly used today employs a barcode label affixed to the primary collection tube: this label contains patient demographics and also may include test requests
> > > - the barcode labelled tubes are then transferred to the loading zone of the analyzer where the barcode is scanned, and the information is stored in the computer's memory
> > > - the analyzer is then capable of monitoring all functions of identification, test orders and parameters, and sample position
> > > - certain analyzers make take requests downloaded from the LIS and run them when the appropriate sample is identified and ready to be pipetted
> > 
> > 
> 

> [!example]+ # Chemical Reaction
> 
> > [!info]- 3. Reagents Systems and Delivery
> > - one or more reagents can be dispensed into the reaction cuvet
> > - *monitors carousel*
> > - *chain driven pulley*
> > - *proboscis*
> > - most automated systems employ motorized carousel to hold the reagents
> > - they have dedicated reagent probes for reagent delivery
> > - other systems use chain driven pulley
> > - for the drive slide technology, it uses proboscis
> > - ![[Pasted image 20260611003600.png]]
> > 
> 
> > [!info]- 4. Specimen Measurement and Delivery
> > 
> > - a small aliquot of the sample is introduced into the reaction cuvet
> > - *circular carousels*
> > - *rectangular racks*
> > - most instruments use either circular carousels or rectangular racks as specimen containers for holding disposable sample cups or primary sample tubes in the loading or pipetting zone of the analyzer
> > - these cups or tubes holds standards, controls, and patient specimens to be pipetted into the reaction chambers of the analyzers
> > - the slots in the trays or racks are usually numbered to aid in sample identification
> > - the trays or racks move automatically in one position steps at pre-selected speeds: this is generally accomplished through aspiration of the sample into a probe
> > - when a discrete instrument is in operation, the probe automatically dips into each sample cup and aspirates a portion of the liquid
> > - after a pre-set, computer-controlled time interval, the probe quickly rises from the cup
> > - sampling probes on instruments using specific sampling cups are programmed or adjusted to reach a prescribed depth in those cups to maximize the use of available sample
> > - the cleaning of the probe and tubing after each dispensing to minimize the carry-over of one sample into the next is a concern for many instruments
> > - ![[Pasted image 20260611003715.png]]
> > 
> 
> > [!info]- 5. Chemical/Clinical Reaction Phase
> > - the sample and reagents are mixed and incubated
> > - dilution: pumps and syringes
> > - mixing: glass coils, breaker mixer, rotors
> > - incubation: electronic circuits, waterbath
> > - **reaction vessels**: plastic cuvettes (for most systems), sealed plastic bags (DuPoint ACA?), multi-layer thin film slide (EctoChem?)
> 

> [!example]+ # Data Collection and Analysis
> 
> > [!info]- 6. Measurement Phase
> > - accurate calibration is essential to obtaining accurate information
> > - multiple instruments that measure the same constituent in the lab should be calibrated so that the results are compatible
> > - automated instruments, once calibrated, provide long term stability of standard curve: they require only monitoring
> > - some instruments are self-calibrating
> > - most systems use photometry to measure the activity of the analyte being tested
> > - optical readings may be initiated before or after all reagents have been added
> > - **photometry (most systems)**: measure the activity of the analyte being tested
> > - **electrochemistry (for electrolytes)**
> 
> > [!info]- 7. Signal Processing and Data Handling
> > - the analyte concentration is estimated from a calibration curve that is stored in the analyzer
> 
> 
> > [!info]- 8. Send Result(s) to Lis
> > - the analyzer communicates results for the ordered tests to the LIS
> 
>

[[CC Part II#Steps in Automated Analysis|*]]