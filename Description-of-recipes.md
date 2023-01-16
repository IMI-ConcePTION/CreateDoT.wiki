## Contents of the description

* DD-based recipes
     1. Units of presentations per day
     2. Active substance amount per day
     3. Amount of pharmaceutical product per day
* Fixed duration-based recipes
     1. Fixed record duration
     2. Fixed medicinal product unit duration
* [Appendix: computing the total substance amount per medicinal product](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Description-of-recipes#appendix-computing-the-total-substance-amount-per-medicinal-product). 

[Back to the Wiki Contents](https://github.com/IMI-ConcePTION/CreateDoT/wiki#contents)

## DD-based recipes

The calculation of DOT relies on a specific daily dose (DD) that the investigator chooses to adopt. The DD can correspond to a defined number of units of presentation  (e.g. 1 tablet of low-dose aspirin), a defined amount of active substance (e.g. 10 milligrams of aspirin) or a defined amount of pharmaceutical product corresponding to a portion of the content of a multi-dose container (e.g. 10 millilitres of cough syrup). 
Depending on the type of DD chosen, only one of the three available DD-based recipes will be applicable to calculate DOT for a specific medicinal product.

Notably, the investigator can choose as the DD the actual prescribed daily dose, whenever available in the MEDICINE table, or to make an assumption and use either the Defined Daily Dose assigned by the WHO or any other assumed DD that, for instance, can be established by the investigator based on the target population of users, the expected indication of use and the information from the Summary of Product Characteristics (SmPCs).


### Units of presentations per day

This recipe can be used when the chosen DD correspond to one or more units of presentation of the medicinal product of interest (e.g., one or more tablets).
It allows calculating the days of treatment of a prescribed/dispensed medicinal product based on the total number of units of presentation contained in the medicinal product, divided by the number of units of presentation to be taken daily according to the chosen DD (e.g., 2 tablets per day).  

The recipe also calculates the CALCULATED_DD, i.e., the amount of active substance corresponding to the amount of pharmaceutical product chosen as DD.

The recipe can be used only if the DD chosen by the investigator is homogeneous with respect to the unit of presentation that describes the medicinal product of interest (e.g., both are described in terms of tablets). In case this rule does not hold, one of the two other DD-based recipes should be used.  

The DoT is calculated as:

`$$`\textrm{DoT} = \frac{(\textrm{number of units of medicinal products)}\times \textrm{(number of units of presentation contained in each unit of medicinal product)}}{\textrm{DD}}`$$`

The CALCULATED_DD is obtained as follow:

`$$`\textrm{CALCULATED DD} = \frac{\textrm{(number of units of medicinal product)}\times \textrm{(total substance amount per medicinal product)}}{\textrm{DoT}}`$$`

The calculation of “total substance amount per medicinal product” is described in the [Appendix](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Description-of-recipes#appendix-computing-the-total-substance-amount-per-medicinal-product).

_Examples of recipe Units of presentations per day_

* ELIQUIS is a direct anticoagulant, apixaban. It is available as tablets for oral administration, which may have different strengths (2.5mg or 5mg). The recommended posology is 2 tablets per day for apixaban, independently from the specific strength. Therefore, a DD of 2 tablets may be chosen by the investigator. The medicinal product labelled "ELIQUIS*20CPR RIV 2,5MG" in Italy contains 20 tablets (unit of presentation) of 2.5 mg: if the investigators chooses DD = 2 tablets/day, the DoT for one unit of this medicinal product is equal to 10 days, i.e. (1 unit X 20 tablets) / 2 tablets/day. The CALCULATED DD will be 5 mg, i.e.  (1 unit) x 50mg / 10 days

* LUMIGAN is an anti-glaucoma eye drops, bimatoprost. It available as eye drops in multiple single-dose containers. One single-dose container per day is recommended. Therefore, a DD of 1 single-dose container may be chosen by the investigator. The medicinal product labelled 'LUMIGAN*COLL30FL0,4ML 0,3MG/ML' includes 30 'containers' (units of presentation) of 1.4 ml, each including a concentration of active substance of 0.3mg/ml. If the investigaor chooses DD = 1 single-dose container/day, the DoT for 2 units of medicinal product will be equal to 60 days, i.e. (2 units of medicinal product) X (30 containers) / 1 container/day. The CALCULATED DD will be 1.2 mg, i.e. (1 unit of medicinal product) x (36 mg) / 30 days

### Active substance amount per day

This recipe can be used when the chosen DD is a portion of the total active substance amount contained in the medicinal product of interest.

It allows calculating the days of treatment of a drug utilization record based on the total amount of active substance contained in the corresponding medicinal product(s) divided by the active substance amount to be taken daily according to the chosen DD (e.g. 10 mg per day).  

It can be used only if the unit of measure of the chosen DD (e.g. 10 mg) is equal to the unit of measure that describes the total active substance amount in the medicinal product of interest (e.g. 100 mg). In case this rule does not hold, one of the two other DD-based recipes might be used.

Note: Homogeneous unit of measure with different order of magnitude should be converted upfront locally (e.g. litres vs millilitres).

The DoT is calculated as:
```
DoT = (Number of unit of medicinal product) X (total substance amount per unit of medicinal product) / (daily dose)
```
The calculation of “total substance amount per medicinal product” is described in the [Appendix](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Description-of-recipes#appendix-computing-the-total-substance-amount-per-medicinal-product).
_Examples of recipe Active substance amount per day_

In both examples, the relevant DDDs assigned by the WHO, which correspond to a specific amount of active substance, are used as the assumed DD.  

* ATENOLOLO AHCL is a cardiovascular drug used for treating hypertension and other cardiovascular conditions, atenolol.  It is a tablet-containing medicinal product, and information on the amount of active substance contained in each tablet is available. Therefore, the total active substance amount contained in the medicinal product is calculated multiplying the active substance amount contained in one tablet by the total number of tablets contained in one unit of medicinal product, i.e. 50 X 50 = 2500. Then, DoT for one unit of ATENOLOLO AHCL*50CPR 50MG will be equal to: 1 unit of medicinal product X 2500 mg / 75 mg/day = 33.33 days.

* DEPAKIN is an antiepileptic drug, valproate. It is a medicinal product presented as multi-dose container of an oral solution (i.e. a liquid), and information on the concentration of the active substance contained in the oral solution is available. Thereore, the total active substance amount contained in the medicinal product is calculated multiplying the concentration of the active substance amount in the oral solution by the total amount of oral solution contained in one unit of medicinal product, i.e. 200 X 40= 8000. Then, DoT for 2 units of DEPAKIN*OS FL 40ML 200MG/ML will be equal to: 2 units of medicinal product X 8000 mg / 1500 mg/day = 10.66 days.

### Amount of pharmaceutical product per day

The recipe allows calculating DoT of a drug utilization record based on the total amount pharmaceutical product contained in the relevant medicinal product (100mg of cream) divided by the amount of pharmaceutical product to be taken daily according to the chosen DD (e.g. 5 mg of cream/day).  
The recipe also calculates the CALCULATED_DD, i.e. the amount of active substance corresponding to the amount of pharmaceutical product chosen as DD.
It can be applied only if the unit of measure of the chosen DD (e.g. mg) is equal to the unit of measure that describes the total amount of pharmaceutical formulation contained in the medicinal product of interest (e.g. mg). 
In case this rule does not hold one of the two other DD-based recipes might be used.
Note: Homogeneous unit of measures with different order of magnitude should be converted upfront locally (e.g. g vs mg).
The DoT is calculated as:
```
DoT = (Number of units of medicinal products prescribed/dispensed) X (total amount of pharmaceutical formulation contained in the medicinal product / (daily dose)
```
The CALCULATED_DD is obtained as follow:
```
CALCULATED_DD = (total substance amount per medicinal product*) X (number of units of the medicinal product) / (DOT)
```
The calculation of “total substance amount per medicinal product” is described in the [Appendix](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Description-of-recipes#appendix-computing-the-total-substance-amount-per-medicinal-product).

_Examples of recipe Amount of pharmaceutical product per day_


* Clobetasol is a corticosteroid. It is a multi-dose tube containing 30 g of cream of to be applied on the skin. The chosen DD correspond to 2 grams of cream/day. Therefore, DoT for one unit of Clobesol will be equal to: 1 unit of medicinal product X 30g / 2g/day= 15 days. The CALCULATED DD will be 1 mg, i.e. 1 unit of medicinal product X 15mg / 15 days

* Droptimolis an antiglaucoma drug, timolol. It is a multi-dose container of eye drops. According to the recommendation of the WHO for establishing a DDD, two eye drops (one in each eye) correspond to 0.1 ml. Therefore, assuming that Droptimol is administered twice daily, a DD of 0.2 ml eye drop solution may be chosen.  Therefore, DoT for a 2 units of Droptimol will be equal to: 2 X 5 / 0,2 ml=50 days. The CALCULATED DD will be 0.5 mg, i.e. 2 unit of medicinal product X 12.5mg / 50 days



## Fixed duration-based recipes

###  Fixed record duration

### Fixed medicinal product unit duration 


## Appendix: computing the total substance amount per medicinal product

To calculate the “total substance amount per medicinal product”, two different sets of parameters can be used depending on the descriptors of the medicinal product of interest that are available in the PRODUCTS table:

* if the “active substance amount per unit of presentation” is available, the total amount of active substance contained in the medicinal product of interest is obtained multiplying the active substance amount contained in one unit of presentation by the total number of unit of presentations contained in one unit of the medicinal product of interest;

* if the “concentration of the active substance” contained in the medicinal product is available, the total amount of active substance in the medicinal product of interest is obtained multiplying the concentration of the active substance contained in the medicinal product by the total amount of pharmaceutical product contained in the medicinal product.