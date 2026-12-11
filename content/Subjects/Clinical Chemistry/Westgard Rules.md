---
tags:
  - rcCC
  - Clinical_Chemistry
cssclasses:
aliases:
  - Westgard Multirules
---
> [!infobox|right wikipedia]+ 
> # Westgard Rules
> 

> [!NOTE]+
> - A series of control rules used to **interpret control data.**


|     |                                                                                                                                                                                                                             |                                      |
| --- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------ |
| 1₂s | - one control value exceeds ± 2SD from the mean<br>- refers to the control rule that is commonly used with a Levey-Jennings chart when the control limits are set as the mean ± 2 SD                                        | ![[Pasted image 20260523214718.png]] |
| 1₃s | - one control value exceeds ± 3SD from the mean<br>- reject when observed<br>- MT must consider controls in the run (within run) and previous runs (across run)<br>- this rule is applied within the run only               | ![[Pasted image 20260523214754.png]] |
| 2₂s | - two consecutive control values exceed the same limit either ± 2SD<br>- the rule can apply to two different control materials in the same run or two successive analyses of the same material                              | ![[Pasted image 20260523214941.png]] |
| R₄s | - the numerical difference between two control values within the same run exceeds 4 SD<br>- one material could show a value greater than -2 SD while the other may provide a value in excess of +2 SD                       | ![[Pasted image 20260523215021.png]] |
| 4₁s | - four consecutive control results exceed either ± 1SD<br>- the values must all be in the same direction                                                                                                                    | ![[Pasted image 20260523215044.png]] |
| 10ₓ | - ten consecutive control results all lie on the same side of the mean either on the +SD or -SD<br>- may not require rejection of the run, rather, it can be an indicator to perform instrument maintenance and calibration | ![[Pasted image 20260523215114.png]] |

# Types of Error Based on Westgard (TEA): Total Error Approach

> [!multi-column]+
> 
> > [!info]+ # Random Error
> > - imprecision or random variance
> > - can be due to chance alone
> > - does not cause a change of accuracy
> > - affects precision that requires an investigation
> > - basis for disagreement between repeated measurement
> > - source is easy to identify through QC techniques but more difficult to pinpoint the specific problems due to incorrect measurements
> > - can cause variations which may both occur in both directions
> > - occurs without a real pattern
> > - includes:
> > 	- 12s
> > 	- 13s
> > 	- R4s
> 
> > [!info]+ # Systematic Error
> > - inaccuracy or variance
> > - affects accuracy if left uncorrected
> > - may influence results to be consistently higher or lower than the real value
> > - seen as a trend in the data
> > - includes:
> > 	- 22s
> > 	- 41s
> > 	- 10x

# Factors Contributing to Errors

| Basis                                             | Random Error (RE)                                                                                                                                                                                 | Systematic Error (SE)                                                                               |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| **Sample**                                        | - mislabelling<br>- sample characteristic (lipemia, hemolysis)                                                                                                                                    | sample instability                                                                                  |
| **Technical Error**                               | faulty techniques or variations in:<br>- Faulty pipetting due to unskilled or inexperienced analyst<br>- improper mixing of sample and reagent<br>- improper timing of test<br>- dirty glasswares | implementation of new pipetting device<br>                                                          |
| **Instrument Interferences or Mechanical Change** | - Fatigue light source <br>- voltage fluctuation not compensated for by the instrument circuitry<br>- Dirty instrument                                                                            | - Fatigue photocell<br>- Instrument drift<br>- Failing instrument                                   |
| **Standard Reagents**                             | contamination of reagents                                                                                                                                                                         | deterioration caused by:<br>- Improperly made reagents, improper mixing<br>- Change in STD material |
| **Standardization or Calibration Procedure**      |                                                                                                                                                                                                   | improper calibration of either:<br>- assay procedure<br>- instrument                                |

# Causes of Shift and Trend

| Criteria of Differentiation | Shift                                                                                                                   | Trend                                   |
| --------------------------- | ----------------------------------------------------------------------------------------------------------------------- | --------------------------------------- |
| **Standard Reagent**        | - New STD prepared at a lower concentration<br>- New lot number<br>- Deteriorating STD but maintaining a constant level | Changes in concentration                |
| **Reagent**                 | - Shifted to a new level of sensitivity<br>- New lot number                                                             | Deterioration of one or two of reagents |
| **Instrument**              | slight malfunction that results in an immediate & somewhat permanent change in performance                              |                                         |
| **Assay Procedure**         | introduction of something new into the assay procedure                                                                  | Incomplete protein precipitation        |

> [!important]+ Troubleshooting Steps
> 
> 1. Analyze control sample outside the ± 2SD range or which are out of control
> 2. Prepare new control specimen (allow adequate time for complete dissolution of the mixture)
> 3. rerun new control
> 4. if results are out-of-control, perform basic daily maintenance
> 	- check wavelength or other instrument setting
> 	- calibration and schedule records may point for a new standard curve
> 	- adequate record should be kept on each step
> 	- good documentation will permit easier correction of the problem later
> 	- making new reagents: reagents that are close to their expiration date should be discarded and remade
> 5. unacceptable control values may also indicate that the instrument needs to be **recalibrated**: a step that is supposed to be done or scheduled periodically
> 6. in the event recalibrated does not solve the problem, call lab personnel with more technical experience or obtain help from expert (usually manufacturer's technical staff)
> 
> ![[Pasted image 20260523215955.png]]



> [!NOTE]-
> 
> |  |                                      |                                                                                                                                                                                   |
> | ---------- | ------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
> | **1₂ₛ**    | ![[Pasted image 20231223120224.png]] | - **One control** observation exceeding the mean **+-2s**.<br>- A **warning rule** that initiates testing of control data by other rules.                                         |
> | **1₃ₛ**    | ![[Pasted image 20231223120242.png]] | - **One control** observation exceeding the mean **+-3s**.<br>- Allows high sensitivity to **random error.**                                                                      |
> | **2₂ₛ**    | ![[Pasted image 20231223120316.png]] | - **Two control** observations **consecutively** exceeding the same +2s or -2s.<br>- Allows high sensitivity to **systematic error**.                                             |
> | **R₄ₛ**    | ![[Pasted image 20231223120249.png]] | - **One control** exceeding the +2s and **another** exceeding the -2s.<br>- Allows detection of **random error**.                                                                 |
> | **4₁ₛ**    | ![[Pasted image 20231223120249.png]] | - **Four consecutive control** observations exceeding +1s or -1s.<br>- This allows the detection of **systematic error.**                                                         |
> | **10x**    | ![[Pasted image 20231223120340.png]] | - **Ten consecutive control** observations falling on **one side or the other of the mean** (no requirement for SD size).<br>- This allows the detection of **systematic error.** |
> 

[[CC Part I#WESTGARD RULES|*]]