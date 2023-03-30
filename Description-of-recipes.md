## Contents of the description

* [DD-based recipes](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Description-of-recipes#dd-based-recipes)
     1. [Units of presentations per day](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Description-of-recipes#units-of-presentations-per-day)
     2. [Active substance amount per day](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Description-of-recipes#active-substance-amount-per-day)
     3. [Amount of pharmaceutical product per day](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Description-of-recipes#amount-of-pharmaceutical-product-per-day)
* [Fixed duration-based recipes](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Description-of-recipes#fixed-duration-based-recipes)
     1. [Fixed record duration](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Description-of-recipes#fixed-record-duration)
     2. [Fixed medicinal product unit duration](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Description-of-recipes#fixed-medicinal-product-unit-duration)
* [Appendix: computing the total substance amount per medicinal product](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Description-of-recipes#appendix-computing-the-total-substance-amount-per-medicinal-product)
* [Glossary](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Glossary)

[Back to the Wiki Contents](https://github.com/IMI-ConcePTION/CreateDoT/wiki#contents)

## DD-based recipes

When using this family of recipes, the investigator must choose a specific daily dose (DD). There are three possible DD-based recipes which correspond to the three units of measure the investigator can chooses to quantify the DD. A DD can be expressed as: 
* a defined number of units of presentation (e.g., 1 tablet/day of atorvastatin), or 
* a defined amount of active substance (e.g., 150 mg/day of metoprolol), or 
* a defined amount of pharmaceutical product in a multi-dose container (e.g., 10 ml/day of cough syrup). 

Notably, the investigator may choose as the DD the actual <b>prescribed daily dose</b>, whenever available in the MEDICINES table. Another common option is to use the <b>Defined Daily Dose assigned by the WHO</b>. Other assumptions on the DD are possible, based on many elements: the target population of users, the expected indication of use, and/or the information from the Summary of Product Characteristics (SmPCs).

The three recipes are described below in detail, includsing examples.

[Back to the Contents of the description](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Description-of-recipes)

### Units of presentations per day

This recipe can be used when the chosen DD correspond to one or more units of presentation of the medicinal product of interest (e.g., one or more tablets).
It allows calculating the days of treatment of one single drug utilization record based on the total number of units of presentation contained in the medicinal product(s) that the record contains, divided by the number of units of presentation to be taken daily according to the chosen DD (e.g., 2 tablets per day).  

The recipe also calculates the CALCULATED_DD_active_subst, i.e., the amount of active substance corresponding to the amount of pharmaceutical product chosen as DD.

The recipe can be used only if the DD chosen by the investigator is homogeneous with respect to the unit of presentation that describes the medicinal product of interest (e.g., both are described in terms of tablets). In case this rule does not hold, one of the two other DD-based recipes should be used.  

The DoT is calculated as:

`$$`\textrm{DoT} = \frac{(\textrm{number of units of medicinal products)}\times \textrm{(number of units of presentation contained in each unit of medicinal product)}}{\textrm{DD}}`$$`

The CALCULATED_DD_active_subst is obtained as follow:

`$$`\textrm{CALCULATED DD active subst} = \frac{\textrm{(number of units of medicinal product)}\times \textrm{(total substance amount per medicinal product)}}{\textrm{DoT}}`$$`

The calculation of “total substance amount per medicinal product” is described in the [Appendix](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Description-of-recipes#appendix-computing-the-total-substance-amount-per-medicinal-product).

_Examples of the application of the recipe Units of presentations per day_

* The medicinal product labelled "ELIQUIS*20CPR RIV 2,5MG" in Italy contains 20 tablets (unit of presentation), each containing 2.5 mg of apixaban, a direct anticoagulant. Other medicinal products containing apixaban may have different strengths (2.5mg or 5mg). The recommended posology is 2 tablets per day for apixaban, independently from the specific strength. Therefore, a DD of 2 tablets/day may be chosen by the investigator. If so, the DoT for one unit of this medicinal product is equal to 10 days, i.e., (1 unit of medicinal product) x (20 tablets) / 2 tablets/day. The CALCULATED_DD_active_subst will be 5 mg/day, i.e., (1 unit of medicinal product) x 50mg / 10 days

* The medicinal product labelled 'LUMIGAN*COLL30FL0,4ML 0,3MG/ML' in Italy contains anti-glaucoma eye drops, in multiple single-dose containers. It includes 30 containers (units of presentation) of 1.4 ml, each including a concentration of active substance of 0.3mg/ml of bimatoprost. One single-dose container per day is recommended, therefore, a DD of 1 single-dose container may be chosen by the investigator: DD = 1 container/day. If so, the DoT for 2 units of medicinal product will be equal to 60 days, i.e., (2 units of medicinal product) x (30 containers) / 1 container/day. The CALCULATED DD will be 1.2 mg/day, i.e., (1 unit of medicinal product) x (36 mg) / 30 days

[Back to the Contents of the description](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Description-of-recipes)

### Active substance amount per day

This recipe can be used when the chosen DD correspond to a portion of the total active substance amount contained in the medicinal product of interest.

It allows calculating the days of treatment of a drug utilization record based on the total amount of active substance contained in the corresponding medicinal product unit(s) divided by the active substance amount to be taken daily according to the chosen DD (e.g., 10 mg per day).  

It can be used only if the unit of measure of the chosen DD (e.g., 10 mg) is equal to the unit of measure that describes the total active substance amount in the medicinal product of interest (e.g., 100 mg). If the unit of measure of the DD is a multiple or submultiple of the unit of measure of the total active substance amount (e.g., mg and g) conversion should be done before starting the calculation. In case the units are not homogeneous (e.g., mg and ml), one of the two other DD-based recipes might be used.

The DoT is calculated as:

`$$`\textrm{DoT} = \frac{(\textrm{number of units of medicinal products)}\times \textrm{(total substance amount per unit of medicinal product)}}{\textrm{DD}}`$$`

The calculation of “total substance amount per medicinal product” is described in the [Appendix](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Description-of-recipes#appendix-computing-the-total-substance-amount-per-medicinal-product).

_Examples of recipe Active substance amount per day_

In both examples, the relevant DDDs assigned by the WHO, which correspond to a specific amount of active substance, are used as the assumed DD.  

* The medicinal product labelled 'ATENOLOLO AHCL*50CPR 50MG' in Italy contains 50 tablets, each containing 50 mg of atenolol, a cardiovascular drug used for treating hypertension and other cardiovascular conditions. According to the WHO, the [DDD of atenol](https://www.whocc.no/atc_ddd_index/?code=C07AB03) is 75mg/day. The total active substance amount contained in the medicinal product is calculated multiplying the active substance amount contained in one tablet by the total number of tablets contained in one unit of medicinal product, i.e. 50 x 50mg = 2500mg. Then, if the investigator chooses as DD the DDD assigned by the WHO, the DoT for one unit of this medicinal product will be equal to: (1 unit of medicinal product) x (2500 mg) / 75 mg/day = 33.33 days.

* The medicinal product labelled 'DEPAKIN*OS FL 40ML 200MG/ML' in Italy contains one multi-dose container of 40ml of oral solution (i.e., a liquid), where an antiepileptic drug, valproate, has a concentration of 200mg/ml. According to the WHO, the [DDD of valproate](https://www.whocc.no/atc_ddd_index/?code=N03AG01) is 1.5g/day = 1500mg/day. The total active substance amount contained in the medicinal product is calculated multiplying the concentration of the active substance amount in the oral solution by the total amount of oral solution contained in one unit of medicinal product, i.e. 200 mg/ml x 40 ml = 8000 mg. Then, if the investigator chooses as DD the DDD assigned by the WHO, the DoT for 2 units of this medicinal product will be equal to: (2 units of medicinal product) x (8000 mg) / (1500 mg/day) = 10.66 days.

[Back to the Contents of the description](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Description-of-recipes)

### Amount of pharmaceutical product per day

The recipe allows calculating DoT of a drug utilization record based on the total amount of pharmaceutical product contained in the relevant medicinal product(s) (e.g., 100 mg of cream) divided by the amount of pharmaceutical product to be taken daily according to the chosen DD (e.g. 5 mg of cream/day).  
The recipe also calculates the CALCULATED_DD_active_subst, i.e. the amount of active substance corresponding to the amount of pharmaceutical product chosen as DD.
It can be applied only if the unit of measure of the chosen DD (e.g., 2 mg of cream) is equal to the unit of measure that describes the total amount of pharmaceutical formulation contained in the medicinal product of interest (e.g., 100mg). If the unit of measure of the chosen DD is a multiple or submultiple of the unit of measure of the total amount of pharmaceutical product (e.g., mg and g) conversion should be done before starting the calculation. In case the units  o measure are not homogeneous, one of the two other DD-based recipes might be used.
The difference with the previous recipe is that here the DD is not a portion of the total amount of active substance contained in the medicinal product (e.g., the active substance included in the cream), but rather it corresponds to a portion of the total amount of pharmaceutical product (the cream itself).

The DoT is calculated as:

`$$`\textrm{DoT} = \frac{(\textrm{number of units of medicinal products)}\times \textrm{(total amount of pharmaceutical product contained in the medicinal product)}}{\textrm{DD}}`$$`

The CALCULATED_DD_active_subst is obtained as follow:

`$$`\textrm{CALCULATED DD active subst} = \frac{\textrm{(number of units of medicinal product)}\times \textrm{(total substance amount per medicinal product)}}{\textrm{DoT}}`$$`

The calculation of “total substance amount per medicinal product” is described in the [Appendix](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Description-of-recipes#appendix-computing-the-total-substance-amount-per-medicinal-product).

_Examples of recipe Amount of pharmaceutical product per day_

* The medicinal product labelled 'CLOBESOL*CREMA 30G 0,05%' in Italy is a multi-dose tube, containing 30 g of cream to be applied on the skin. The active substance, a corticosteroid, correspond to 0,05% of the total pharmaceutical product amount (i.e., 30g x 0.05% = 15mg). If the investigator assumes that every day the patient uses 2 grams of cream (i.e., DD= 2g/day), DoT for one unit of Clobesol will be equal to: (1 unit of medicinal product) x 30g / (2g/day) = 15 days. The CALCULATED_DD_active_subst will be 1 mg/day, i.e. (1 unit of medicinal product) x 15mg / 15 days

* The medicinal product labelled 'DROPTIMOL*COLL FL 5ML 2,5MG/ML' in Italy contains one multi-dose container of 5ml of eye drops where an antiglaucoma drug, timolol, has a concentration of 2.5mg/ml. The total active substance amount in one unit of medicinal product is 5ml x 2.5mg/ml = 12.5mg. According to the recommendation of the WHO for establishing a DDD, two eye drops (one in each eye) correspond to 0.1 ml. If the investigator assumes that the medicinal product is administered twice daily then the assumed DD will be 0.2 ml/day.  Therefore, DoT for 2 units of Droptimol will be equal to: (2 units of medicinal product) x 5ml / (0.2 ml/day) = 50 days. The CALCULATED_DD_active_subst will be 0.5mg/day, i.e., (2 units of medicinal product) x 12.5mg / 50 days.

[Back to the Contents of the description](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Description-of-recipes)

## Fixed duration-based recipes

The calculation of DoT relies on a fixed duration that the investigator may choose to assign either to each drug utilization record or to each unit of medicinal product contained in the drug utilization record of interest, irrespective from the number of dosage units, amount of active substance or amount of pharmaceutical formulation contained in the medicinal product unit(s) of interest.

The fixed duration-based recipes recipes also generate the CALCULATED_DD_active_subst, i.e. the amount of active substance that was taken daily by the patients according to the a priori assumed duration of the relevant drug utilization record of interest.
[Back to the Contents of the description](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Description-of-recipes)


###  Fixed record duration

This recipe can be applied when the investigator chooses to assign a fixed duration to each drug utilization record.
The DoT of each drug utilization record of interest will be equal to the duration assumed <i>a priori</i> (e.g. 30 days), irrespective from everything else (the number of units of presentations, the strength, the amount of pharmaceutical product contained in each medicinal product, and even the number of units of medicinal product in the drug utilization record). This recipe may be chosen whenever the daily dose varies significantly across patients and indications of use, while a fixed duration of each drug utilization record can be assumed based on the expected prescribing behaviours and/or recommendations.

`$$`\textrm{DoT} = \textrm{(fixed duration of the drug utilization record)}`$$`

The CALCULATED_DD_active_subst is obtained as follows:

`$$`\textrm{CALCULATED DD active subst} = \frac{\textrm{(number of units of medicinal product)}\times \textrm{(total substance amount per medicinal product)}}{\textrm{DoT}}`$$`

The calculation of “total substance amount per medicinal product” is described in the [Appendix](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Description-of-recipes#appendix-computing-the-total-substance-amount-per-medicinal-product).

_Examples of recipe Fixed record duration_

Consider two medicinal products, labelled respectively 'NEOTIGASON 30CPS 10MG' and 'NEOTIGASON 20CPS 25MG'. The former contains 30 tablets of 10mg, the latter 20 tablets of 25mg of the same antipsoriatic drug, acitretin. The total substance amount contained in one unit of medicinal product is 30 x 10mg = 300mg in the first example, and 20 x 25mg = 500mg in the second example. In a study were DoT has to be estimated in women of childbearing age it would be reasonable to assume a fixed duration, since this product has a teratogenic potential and its use in this population must be strictly controlled: the recommendation is that prescription of acitretin-based therapy should not exceed 30 days of treatment. Therefore, DoT = 30 days, in both examples. The CALCULATED_DD_active_subst for one drug utilization record containing 1 unit of the first medicinal product will be 10 mg, i.e. (1 unit of medicinal product) x 300mg / (30 days). The CALCULATED_DD_active_subst for one drug utilization record containing 3 units of the second medicinal product will be 25mg/day, i.e. (3 units of medicinal product) x 500mg/ 30 days.

[Back to the Contents of the description](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Description-of-recipes)

### Fixed medicinal product unit duration 
This recipe can be applied when the investigator chooses to assign a fixed duration (e.g., 30 days) to each unit of medicinal product contained in the relevant drug utilization record of interest, irrespective from the number of unit of presentations, the strength or the amount of pharmaceutical product contained in each unit of medicinal product. 

This recipe may be chosen when the number of dosage units, the amount of active substance and the amount of pharmaceutical product per day vary significantly across patients and indications of drug use while a fixed duration of each unit of the medicinal product of interest can be assumed based on recommended dosing schedule.

DoT will be equal to the chosen value for the fixed duration of the medicinal product, multiplied by the number of units of the medicinal product of interest contained in the drug utilization record.

`$$`\textrm{DoT} = \textrm{number of units of medicinal products)}\times \textrm{(fixed duration of the medicinal product)}`$$`

The CALCULATED_DD_active_subst is obtained as follow:

`$$`\textrm{CALCULATED DD active subst} = \frac{\textrm{(number of units of medicinal product)}\times \textrm{(total substance amount per medicinal product)}}{\textrm{DoT}}`$$`

The calculation of “total substance amount per medicinal product” is described in the [Appendix](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Description-of-recipes#appendix-computing-the-total-substance-amount-per-medicinal-product).

_Examples of recipe medicinal product unit duration_

* The medicinal product labelled 'LOSARTAN ID ALM*28CPR 100+25MG' in Italy contains 28 oral tablets of an antihypertensive medication. Each tablet contains 100g of losartan (substance 1) and 25 mg of idrochlorotiazide (substance 2), to be administered once daily. The total amount of substance 1 (i.e., losartan) is 28 x 100mg = 2800 mg, and the total amount of substance 2 (i.e., hydrochlorothiazide) is 28 x 25mg = 700mg. 
The investigator may choose to approximate the duration of one unit of medicinal product 30 day to account, for instance, for imperfect treatment adherence. Therefore, DoT for a drug utilization record containing 3 units of this medicinal product will be equal to 90 days, i.e. (3 units of medicinal product) X 30 days. The CALCULATED DD for substance 1 (i.e., losartan) will be 93.33mg/day, i.e. (3 units of medicinal product) x 2800mg/90 days. The CALCULATED_DD_active_subst for substance 2 (i.e., hydrochlorothiazide) will be 23.33mg/day, i.e. (3 units of medicinal product) x 700mg/90 days.

[Back to the Contents of the description](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Description-of-recipes)

## Appendix: computing the total substance amount per medicinal product

To calculate the “total substance amount per medicinal product”, two different sets of parameters can be used depending on the descriptors of the medicinal product of interest that are available in the PRODUCTS table:

* if the “active substance amount per unit of presentation” is available, the total amount of active substance contained in the medicinal product of interest is obtained multiplying the active substance amount contained in one unit of presentation by the total number of unit of presentations contained in one unit of the medicinal product of interest;

* if the “concentration of the active substance” contained in the medicinal product is available, the total amount of active substance in the medicinal product of interest is obtained multiplying the concentration of the active substance contained in the medicinal product by the total amount of pharmaceutical product contained in the medicinal product.

[Back to the Contents of the description](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Description-of-recipes)
