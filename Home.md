# CreateDoT

## Contents

* [Context](https://github.com/IMI-ConcePTION/CreateDoT/wiki#context)
* [Purpose](https://github.com/IMI-ConcePTION/CreateDoT/wiki#purpose)
* [Glossary of concepts used to describe calculation approaches](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Glossary)
* [General consideration and caveat](https://github.com/IMI-ConcePTION/CreateDoT/wiki#general-consideration-and-caveat)
* [Description of calculation approaches](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Description-of-calculation-approaches)
    * [DD-based calculation approaches](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Description-of-calculation-approaches#dd-based-calculation-approaches)
         1. [Units of presentations per day](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Description-of-calculation-approaches#units-of-presentations-per-day)
         2. [Active substance amount per day](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Description-of-calculation-approaches#active-substance-amount-per-day)
         3. [Amount of pharmaceutical product per day](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Description-of-calculation-approaches#amount-of-pharmaceutical-product-per-day)
    * [Fixed duration-based calculation approaches](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Description-of-calculation-approaches#fixed-duration-based-calculation-approaches)
         1. [Fixed record duration](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Description-of-calculation-approaches#fixed-record-duration)
         2. [Fixed medicinal product package duration](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Description-of-calculation-approaches#fixed-medicinal-product-unit-duration) 
    * [Appendix: computing the total active substance amount per medicinal product](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Appendix:-computing-the-total-active-substance-amount-per-medicinal-product)
* [Structure of input data](https://github.com/IMI-ConcePTION/CreateDoT/wiki#structure-of-input-data)
* [Example structure of input data according to the ConcePTION CDM](https://github.com/IMI-ConcePTION/CreateDoT/wiki#example-structure-of-input-data-according-to-the-conception-cdm)
* [Structure of output data](https://github.com/IMI-ConcePTION/CreateDoT/wiki#structure-of-output-data)
* [Practical preparatory steps to implement CreateDoT](https://github.com/IMI-ConcePTION/CreateDoT/wiki#preparatory-steps-for-practical-implementation-of-createdot)
* [Test examples](https://github.com/IMI-ConcePTION/CreateDoT/wiki#test-examples)




## Context

[Back to the Wiki Contents](https://github.com/IMI-ConcePTION/CreateDoT/wiki#contents)

When a pharmacoepidemiology study is conducted using electronic healthcare datasources, person-level exposure to medications is assessed based on the electronic drug utilization records collecting information on either prescription, dispensing or administration of one or more medicinal products of interest ([Overbeek 2017](https://pubmed.ncbi.nlm.nih.gov/28342563/), [Rasmussen 2023](https://pubmed.ncbi.nlm.nih.gov/35819240/), [Roberto 2020](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7067445/)). Notably, the information items collected in a drug utilization record is usually datasource-specific. In fact, while the date of dispensing, prescription or administration is usually available, other information items concerning the drug utilization event might be incomplete or even not captured in a specific electronic healthcare datasources ([ConcePTION data catalogue]( https://vac4eu.molgeniscloud.org/conception/catalogue/#/)). In particular, the prescribed/administered daily dose and/or the treatment duration are often imputed or calculated based on assumptions that are made upfront by the investigator([Overbeek 2017](https://pubmed.ncbi.nlm.nih.gov/28342563/), [Rasmussen 2023](https://pubmed.ncbi.nlm.nih.gov/35819240/)). 

Although it is a well-established assumption that the date of the first drug utilization record of interest is the start of drug use, missing daily dose and/or treatment duration need to be calculated or imputed based on specific assumptions that take into account the information items available in the datasource-specific drug utilization record (e.g. days supplied, prescribed daily dose, medicinal product strenght, number of dosage units), as well as the characteristics of the specific pharmacoepidemiologic study (e.g. indication for drug use in the study population)([Rasmussen 2023](https://pubmed.ncbi.nlm.nih.gov/35819240/)). 

Whenever the actual days supplied are missing or not recorded in a data source specific drug utilization record, several calculation approaches can be adopted for calculating treatment duration even when the prescribed/administered daily dose is known and data from a unique healthcare datasource is considered([Gardarsdottir 2010](https://pubmed.ncbi.nlm.nih.gov/19880282/)). Consequentley, in multi-database studies the standardization of such calculation approaches for the assessment of exposure duration associated to each single drug utilization record of interest becomes fundamental to facilitate both the documentation of study methods and the comparison of results from the different datasources contributing to the study.

## Purpose
The Create Days of Treatment function (CreateDoT) is meant to be used for standardizing the calculation of days of exposure associated to any type of electronic drug utilization record (i.e. prescription, dispensing or administration of a medicianl product) across different observational healthcare datasources. CreateDoT aims at defining a set of categorized standard calculation approaches, that take as input a dataset of longitudinal drug utilization records along with other information such as the medicinal product package characteristics and the daily dose prescribed by the physician or assumed by the investigator. This function is based on parameters corresponding to the universal concepts described using ISO and EDQM standard terminologies. Thus, it is intended to be data model agnostic and input parameters can be mapped to any real-world data format.

## Glossary of concepts used to describe calculation approaches

A total of seven concepts corresponding to the parameters necessary to calculate DoT with the proposed Researcher-Defined Duration (RDD) calculation approaches were identified and defined as reported in the Glossary available at [this link](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Glossary).

## General consideration and caveat
We use the term "calculation approach" to identify the algorithm used to calculate the number of days of treatment (DoT) corresponding to a single drug utilization record. The output of CreateDoT is a new variable containing the number of days of treatment per each single drug utilization record. CreateDoT may also be specified to provide, as output, a calculation of the daily dose, measured as amount of active substance, based on input parameters specified by the user to calculate the treatment duration.

After CreateDoT has created the number of days of treatment for each drug utilization record of interest, it is the responsibility of the user to make further assumptions on whether such days of treatment happen immediately and regularly, or not. The function in itself does not compute a variable indicating the end of continuous treatment episodes that consist in more than one consecutive drug utilization record. For the latter, further assumption are needed to define how to manage overlaps and gaps between the estimated duration of two or more consecutive records of utilization of the medicinal product(s) of interest([[Gardarsdottir 2010](https://pubmed.ncbi.nlm.nih.gov/19880282/)). Therefore, the output of this function needs to be further processed to assess either the duration of continuous treatment episodes, the average daily dose consumed during a continuous treatment episode, adherence or persistence to treatment, trajectories of use, etc. The choices underlying such additional steps are not explored in this document. However, the output of CreateDoT can be used both as an analysis variable itself, or, for instance, as an input to build episodes of continuous treatment using AdhereR.

General examples of the application of CreateDoT using three distinc calculation approaches are reported below (For more detailed examples, see the the section [Description of calculation approaches](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Description-of-calculation-approaches)).

1) Application of the calculation approach "Active substance amount per day"

 If a drug dispensing record contains information that 3 packages of medicinal product were dispensed, containing a total of 100mg of active ingredient per box, and the investigator assumed that a daily dose of 5mg/day was taken, because this is the Defined Daily Dose of the World Health Organization for this ingredient, the function will calculate the DoT of the record as 3x100/5 = 60 days.


2) Application of the calculation approach "Unit of presentations per day" 

If a drug prescription record contains information that a patient was dispensed one medicinal product package of 90 tablets, containing 3mg of active substance each, and the prescribed daily dose was 2 tablets per day, the function will calculate the DoT of the record as 1x90/2 = 45 days, with a corresponding calculated average Daily Dose (DD) of 6 mg of active substance per day.


3) Application of the calculation approach "Fixed record duration"

If a drug dispensing record contains information that a woman of childbearing age received a medicinal product with teratogenic risk for which a dispensing corresponding to a treatment no longer than 30 days is recommended, the algorithm "Fixed record duration" might be chosen, and the function will associate to the drug utilization record a DoT of 30 days independently from the dispensed number of packages, dosage units or strenght of the medicinal product. For instance, if a drug dispensing record contains information that 1 package of NEOTIGASON*30 cps 10 mg and 1 package of NEOTIGASON*20 cps 25 mg (acitretin) was dispensed and the investigator assumed a fixed duration of the drug utilization record of 30 days, the function will assign a DoT of 30 days to the drug utilization record and will calculate the corresponding average DD of active substance as ((30x100)+(20x25))/30 = 26,7 mg/day.


The user must specify at least one additional parameter (from the statistical analysis plan), corresponding to the specific calculation approach to be applied and the relevant daily dose or fixed number of days of duration that will be used to estimate the days of treatment. 

The calculation approaches may be also applied either sequentially (e.g. first apply one, and where input values are missing in the drug utilization record, then apply a second/third/n-th calculation approach) or iteratively to calculate days of treatments for the same set of drug utilization records based on different calculation approaches and/or assumptions.

## Description of calculation approaches

The description of the calculation approaches are available at [this link](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Description-of-calculation-approaches).
<img width="670" height="215" alt="image" src="https://github.com/user-attachments/assets/f33b1ce8-1689-4c76-910e-9946fe8a7629" />

_DD: daily dose; DoT: days of treatment; DUR: drug utilization record_

## Structure of input data

The R package CreateDoT was developed to run the CreateDoT function. Input data of the function were defined based on the parameters corresponding to the concepts used to describe RDDs’ formulas. The primary output of the CreateDoT function was the number of DoT associated with DURs of interest calculated with the chosen RDD approach, while the secondary output was the average daily amount of active substance corresponding to the calculated DoT. 

The input data consists of a _data.table_ (R format) data set whose unit of observation is the DUR. The function assumes that every DUR represents one prescription, dispensing or administration event corresponding to a defined amount of a specific pharmaceutical product or one or more unique medicinal product packages. If not already the case, prior to applying the function, the input data must be pre-processed so that there is one row per DUR.  

Information available in a DUR may vary from one datasource to another. Consequently, information potentially useful as input data for the function, like PDD, medicinal product characteristics (e.g., unit of presentation, active substance, number of dosage units, strength, among others), or even prescribed treatment duration or days supplied, might be not always available or partially missing. It is the investigator's responsibility to define which calculation approach has to be applied and consequently which available in the DURs of interest to be used accordingly.

Input data can be distinguished in:
1. parameters to be imputed based on specific assumptions of the investigator and 
2. parameters to be retrieved from recorded data.  

First, one of the five calculation approaches should be chosen and entered by the investigator. Therefore, in case a **DD-based approach** is chosen, the investigator should also input: 

* a Daily Dose (DD), defined as either an amount of active substance, an amount of pharmaceutical product or a defined number of units of presentation. 

* the corresponding DD unit of measurement, which depends on the chosen DD. For example, the inputted daily amount of active substance might be measured in “mg” or “g”, the daily amount of pharmaceutical products might be measured in “g” or “ml”, while the daily number of units of presentation might be measured in “tablets” or “syringes”. 

In case a **fixed-duration** approach is chosen, the investigator should input: 

* fixed days of duration, i.e the number of days to be associated either with each DUR of interest or with each medicinal product package of interest contained in the DURs of interest.


## Example structure of input data according to the ConcePTION CDM

For example, the data.table table may be derived from the combination of information from multiple tables (for example, formatted according to the ConcepTION Common Data Model, or according to a different common data model). 

The data model of the input is slightly different according to the chosen calculation approach.
For all the calculation approaches the required variables in the input dataset are:

•	_disp_num_medicinal_product_ =variable of the input dataset containing information on the number of packages of medicinal product

•	_unit_of_presentation_num_  = variable of the input dataset containing information on the number of units of presentation contained per medicinal product package

•	_subst#_amount_per_form_ =  variable of the input dataset containing information on the active substance amount contained in one unit of presentation

•	_subst#_amount_per_form_unit_ = variable of the input dataset containing information on the unit of measure of the active substance amount contained in one unit of presentation

•	_subst#_concentration_ = variable of the input dataset containing information on the concentration of the active substance contained in the pharmaceutical dose form of the medicinal product

•	_subst#_concentration_unit_ = variable of the input dataset containing information on the unit of measure of the concentration of the active substance contained in the pharmaceutical dose form of the medicinal product

•	_concentration_total_content_ =  variable of the input dataset containing information on the total amount of pharmaceutical product contained in the medicinal product

_In the data model the symbol # can take values 1,2 or 3 because we can have up to three substances_



For DD-based calculation approaches we also need the following variables:

•	_dd_ = variable of the input dataset containing information on the chosen daily dose. A dd can be expressed as:
1) defined number of units of presentation (e.g., 1 tablet/day of atorvastatin), or
2) defined amount of active substance (e.g., 150 mg/day of metoprolol), or
3) defined amount of pharmaceutical product from a multi-dose container (e.g., 10 ml/day of cough syrup)

•	_dd_unit_ = variable of the input dataset containing information on the unit of measure of the chosen daily dose 



For fixed duration-based calculation approaches insteas we also need the following variable:

•	_fixed_duration_days_ = variable of the input dataset containing information on the duration of each drug utilization record. The duration can be assumed based on the expected prescribing behaviours and/or recommendations.

## Structure of output data

The output of the function includes three new variables: _calculated_dot_, i.e., the calculated number of days of treatment associated with each DUR of interest; _calculated_dd_, i.e., the average daily amount of active substance calculated based on the corresponding DoT; and the _unit_calculated_dd_, i.e., unit of measurement of the _calculated_dd_.  

For each calculation approach, except the “amount of active substance per day” where the originally imputed DD is already expressed as the amount of active substance, the function calculates the amount of active substance per day dividing the total amount of active substance contained in the DUR of interest by the calculated DoT.  If the DUR of interest includes a medicinal product containing a combination of drugs (i.e., with more than one active substance, such as sacubitril/valsartan), the DD will be calculated for both active substances, whenever the necessary information is available. 

In addition, two intermediate variables corresponding to the total active substance amount contained in DUR (_total_active_substance_amount_​​​​per_DUR_) and the corresponding unit of measurement (_total_active_substance_amount_per_medicinal_product_unit_) are also generated. They are necessary for both to be used by the function for the application of the DD-based approaches “active substance amount per day” and also to compute the calculated DD. ​​The _total_active_substance_amount_per_DUR_ is calculated by multiplying the active substance amount contained in one unit of presentation by the total number of unit of presentation contained in the DUR of interest (e.g., 50 * 50 mg = 2500 mg).  

To calculate the total active substance amount per DUR, two different computational formulas can be used depending on the data available in the source data: 

* if the active substance amount per unit of presentation is available:   

> _total_active_substance_amount_per_DUR = [amount of active substance in one unit of presentation] x [​​​​number of units of presentation in the DUR]_ 

* if the amount of the active substance contained in a medicinal product package is stored as a fraction or ratio of the pharmaceutical product: 

> _total_active_substance_amount_per_DUR = [fraction or ratio of the active substance of interest contained in the pharmaceutical product] x [amount of pharmaceutical product in one unit of presentation] x [number of units of presentation in the DUR]_ 

## Practical preparatory steps to implement _CreateDoT_

Before implementing the CreateDoT function, a few preparatory steps are necessary. Find further information at [this link](https://github.com/IMI-ConcePTION/CreateDoT/wiki#preparatory-steps-for-practical-implementation-of-createdot).

## Test examples

### Example 1

[This example](https://github.com/IMI-ConcePTION/CreateDoT/tree/main/examples/example_01) shows the application of the calculation approach "Units of presentations per day" for two medical products labelled as "ELIQUIS*20CPR RIV 2,5MG"  and "LUMIGAN*COLL30FL0,4ML 0,3MG/ML".

The first contains 20 tablets (unit of presentation), each containing 2.5 mg of apixaban, a direct anticoagulant. Other medicinal products containing apixaban may have different strengths (2.5mg or 5mg). The recommended posology is 2 tablets per day for apixaban, independently from the specific strength. Therefore, a DD of 2 tablets/day may be chosen by the investigator. *Please note that this information must be provided by the user, inside the input dataset!*
In this case the DoT for one package of this medicinal product is equal to 10 days, i.e., (1 package of medicinal product) x (20 tablets) / 2 tablets/day. The CALCULATED_DD_active_subst will be 5 mg/day, i.e., (1 package of medicinal product) x 50mg / 10 days

The second one contains anti-glaucoma eye drops, in multiple single-dose containers. It includes 30 containers (units of presentation) of 1.4 ml, each including a concentration of active substance of 0.3mg/ml of bimatoprost. One single-dose container per day is recommended, therefore, a DD of 1 single-dose container may be chosen by the investigator: DD = 1 container/day. If so, the DoT for 2 packages of medicinal product will be equal to 60 days, i.e., (2 packages of medicinal product) x (30 containers) / 1 container/day. The CALCULATED DD will be 1.2 mg/day, i.e., 1 package of medicinal product x 36 mg / 30 days


**Input dataset**

medicinal_product_name* | disp_num_medicinal_product* | dd$ | unit_dd$ | unit_of_presentation_type# | unit_of_presentation_num# | administration_dose_form# | subst1_amount_per_form# | subst1_amount_unit# | subst1_concentration# | subst1_concentration_unit# | Concentration_total_content# | Concentration_total_content_unit#
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
ELIQUIS*20CPR   RIV 2,5MG | 1 | 2 | tablet | tablet | 20 | tablet | 2,5 | mg |   |   |   |  
LUMIGAN*COLL30FL0,4ML   0,3MG/ML | 2 | 2 | container | container | 30 | drops | 1,2 | mg | 0,30 | mg/ml | 0,4 | ml


_*Variable from MEDICINE table_ of the ConcePTION Common Data Model

_#Variables from PRODUCT table_ of the ConcePTION Common Data Model

_$ These variables are not part of neither MEDICINE nor PRODUCTS table. They are inputed upon investigator choice_

_Columns "dd" and "dd_unit" may be filled with:_
_1) the variables of the MEDICINE table "presc_quantity_per_day" and_
_"presc_quantity_unit", respectively_
 _or _
_2) the corresponding DDD from ATC/DDD system_
 _or_
_3) the investigator can make an assumption for instance using information from the SmPC._

_In case the investigator choses to adopt a fixed-duration calculation approach the number of days to be assigned to each drug utilization record or to each medicinal product package unit should be filled in column "unit_dd"_





```
output <- CreateDOT(dataframe = input, 
                    calculation_approach = "Units of presentations per day", 
                    output_var = "CALCULATED_DoT",
                    disp_num_medicinal_product = "disp_num_medicinal_product",  
                    unit_of_presentation_num = "unit_of_presentation_num", 
                    subst1_amount_per_form = "subst1_amount_per_form",
                    subst1_amount_per_form_unit = "subst1_amount_unit",
                    subst1_concentration = "subst1_concentration",
                    subst1_concentration_unit = "subst1_concentration_unit",
                    concentration_total_content= "concentration_total_content",
                    dd="dd",
                    dd_unit = "unit_dd", 
                    unit_of_presentation="unit_of_presentation_type",
                    output_dd1="CALCULATE_DD_subst1",
                    output_dd1_unit="CALCULATE_DD_subst1_unit"
                    )  
 
```





**Output dataset**

In the final dataset some new columns are added:
1) column "CALCULATED_DoT" (you can decide the column name specifying it in parameter "output_var")
2) columns containg specific daily dose per each active substance (we can have up to 3 different active sustances). For example, for active substanc 1 we find columns:"CALCULATE_DD_subst1" and "Unit_CALCULATED_DD_subst1"

medicinal_product_name* | disp_num_medicinal_product* | dd$  | unit_dd$ | unit_of_presentation_type# | unit_of_presentation_num# | administration_dose_form# | subst1_amount_per_form# | subst1_amount_unit# | subst1_concentration# | subst1_concentration_unit# | Concentration_total_content# | Concentration_total_content_unit# | total_active_substance1_amount_per_medicinal_product | total_active_substance2_amount_per_medicinal_product | total_active_substance2_amount_per_medicinal_product | total_active_substance1_amount_per_medicinal_product_unit | total_active_substance2_amount_per_medicinal_product_unit | total_active_substance3_amount_per_medicinal_product_unit | CALCULATED_DOT | CALCULATE_DD_subst1 | Unit_CALCULATED_DD_subst1
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
ELIQUIS*20CPR   RIV 2,5MG | 1 | 2 | tablet | tablet | 20 | tablet | 2,5 | mg |   |   |   |   | 50 |   |   | mg |   |   | 10 | 5 | mg
LUMIGAN*COLL30FL0,4ML   0,3MG/ML | 2 | 2 | container | container | 30 | drops | 1,2 | mg | 0,30 | mg/ml | 0,4 | ml | 36 |   |   | mg |   |   | 30 | 1.2 | mg






### Example 2
Examples of calculation approach "Active substance amount per day"

In both examples, the relevant DDDs assigned by the WHO, which correspond to a specific amount of active substance, are used as the assumed DD.

•	The medicinal product labelled 'ATENOLOLO AHCL*50CPR 50MG' in Italy contains 50 tablets, each containing 50 mg of atenolol, a cardiovascular drug used for treating hypertension and other cardiovascular conditions. According to the WHO, the [DDD of atenol](https://www.whocc.no/atc_ddd_index/?code=C07AB03) is 75mg/day. The total active substance amount contained in one medicinal product package is calculated by multiplying the active substance amount contained in one tablet by the total number of tablets contained in one package of medicinal product, i.e. 50 x 50mg = 2500mg. Then, if the investigator chooses as DD the DDD assigned by the WHO, the DoT for one unit of this medicinal product will be equal to: (1 package of medicinal product) x (2500 mg) / 75 mg/day = 33.33 days.

•	The medicinal product labelled 'DEPAKIN*OS FL 40ML 200MG/ML' in Italy contains one multi-dose container of 40ml of oral solution (i.e., a liquid), where an antiepileptic drug, valproate, has a concentration of 200mg/ml. According to the WHO, the [DDD of valproate](https://www.whocc.no/atc_ddd_index/?code=N03AG01) is 1.5g/day = 1500mg/day. The total active substance amount contained in the medicinal product package is calculated multiplying the concentration of the active substance amount in the oral solution by the total amount of oral solution contained in one package of medicinal product, i.e. 200 mg/ml x 40 ml = 8000 mg. Then, if the investigator chooses as DD the DDD assigned by the WHO, the DoT for 2 units of this medicinal product will be equal to: (2 packages of medicinal product) x (8000 mg) / (1500 mg/day) = 10.66 days.

**Input dataset**

medicinal_product_name* | disp_number_medicinal_product* | dd$ | unit_dd$ | unit_of_presentation_type# | unit_of_presentation_num# | administration_dose_form# | administration_route | medicinal_product_atc_code | subst1_atc_code | subst2_atc_code | subst3_atc_code | subst1_amount_per_form# | subst2_amount_per_form# | subst3_amount_per_form# | subst1_amount_unit# | subst2_amount_unit# | subst3_amount_unit# | subst1_concentration# | subst2_concentration# | subst3_concentration# | subst1_concentration_unit# | subst2_concentration_unit# | subst3_concentration_unit# | concentration_total_content# | concentration_total_content_unit# | medicinal_product_manufacturer
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
ATENOLOLO AHCL*50CPR 50MG | 1 | 75 | mg | tablet | 50 | tablet | oral | C07AB03 | C07AB03 |   |   | 50 |   |   | mg |   |   |   |   |   |   |   |   |   |   |  
DEPAKIN*OS FL 40ML   200MG/ML | 2 | 1500 | mg | bottle | 1 | oral solution | oral | N03AG01 | N03AG01 |   |   |   |   |   |   |   |   | 200 |   |   | mg/ml |   |   | 40 | ml |  


_*Variable from MEDICINE table_ of the ConcePTION Common Data Model

_#Variables from PRODUCT table_ of the ConcePTION Common Data Model

_$ These variables are not part of neither MEDICINE nor PRODUCTS table. They are inputed upon investigator choice_

_Columns "dd" and "dd_unit" may be filled with:_
_1) the variables of the MEDICINE table "presc_quantity_per_day" and_
_"presc_quantity_unit", respectively_
 _or _
_2) the corresponding DDD from ATC/DDD system_
 _or_
_3) the investigator can make an assumption for instance using information from the SmPC._

_In case the investigator choses to adopt a fixed-duration calculation approach the number of days to be assigned to each drug utilization record or to each medicinal product package unit should be filled in column "unit_dd"_





```
output <- CreateDOT(dataframe = input, 
                    calculation_approach = "Active substance amount per day", 
                    output_var = "CALCULATED_DoT", 
                    disp_num_medicinal_product = "disp_number_medicinal_product",
                    unit_of_presentation_num = "unit_of_presentation_num", 
                    subst1_amount_per_form = "subst1_amount_per_form",
                    subst1_amount_per_form_unit = "subst1_amount_unit",
                    subst1_concentration= "subst1_concentration",
                    concentration_total_content= "concentration_total_content",
                    subst1_concentration_unit= "subst1_concentration_unit",
                    concentration_total_content_unit= "concentration_total_content_unit",
                    dd = "dd",
                    dd_unit = "unit_dd"
                    )  
```

**Output dataset**

In the final dataset some new columns are added:
1) column "CALCULATED_DoT" (you can decide the column name specifying it in parameter "output_var")
2) columns containg total active substance amount per medicinal product and its unit :"total_active_substance1_amount_per_medicinal_product " and "total_active_substance1_amount_per_medicinal_product_unit "

medicinal_product_name* | date_dispensing* | date_prescription* | disp_number_medicinal_product* | dd$ | unit_dd$ | fixed_duration_days$ | unit_of_presentation_type# | unit_of_presentation_num# | administration_dose_form# | administration_route# | medicinal_product_atc_code# | subst1_atc_code# | subst2_atc_code# | subst3_atc_code# | subst1_amount_per_form# | subst2_amount_per_form# | subst3_amount_per_form# | subst1_amount_unit# | subst2_amount_unit# | subst3_amount_unit# | subst1_concentration# | subst2_concentration# | subst3_concentration# | subst1_concentration_unit# | subst2_concentration_unit# | subst3_concentration_unit# | concentration_total_content# | concentration_total_content_unit# | medicinal_product_manufacturer# | total_active_substance1_amount_per_medicinal_product | total_active_substance1_amount_per_medicinal_product_unit | CALCULATED_DOT
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
ATENOLOLO AHCL*50CPR 50MG |   |   | 1 | 75 | mg |   | tablet | 50 | tablet | oral | C07AB03 | C07AB03 |   |   | 50 |   |   | mg |   |   |   |   |   |   |   |   |   |   |   | 2500 | mg | 33.33
DEPAKIN*OS FL 40ML   200MG/ML |   |   | 2 | 1500 | mg |   | bottle | 1 | oral solution | oral | N03AG01 | N03AG01 |   |   |   |   |   |   |   |   | 200 |   |   | mg/ml |   |   | 40 | ml |   | 8000 | mg | 10.66





### Example 3
 

Examples of calculation approach "Amount of pharmaceutical product per day"

•	The medicinal product labelled 'CLOBESOL*CREMA 30G 0,05%' in Italy is a multi-dose tube, containing 30 g of cream to be applied on the skin. The active substance, a corticosteroid, correspond to 0,05% of the total pharmaceutical dose form amount (i.e., 30g x 0.05% = 15mg). If the investigator assumes that every day the patient uses 2 grams of cream (i.e., DD= 2g/day), DoT for one unit of Clobesol will be equal to: (1 package of medicinal product) x 30g / (2g/day) = 15 days. The CALCULATED_DD_active_subst will be 1 mg/day, i.e. (1 package of medicinal product) x 15mg / 15 days

•	The medicinal product labelled 'DROPTIMOL*COLL FL 5ML 2,5MG/ML' in Italy contains one multi-dose container of 5ml of eye drops where an antiglaucoma drug, timolol, has a concentration of 2.5mg/ml. The total active substance amount in one package of medicinal product is 5ml x 2.5mg/ml = 12.5mg. According to the recommendation of the WHO for establishing a DDD, two eye drops (one in each eye) correspond to 0.1 ml. If the investigator assumes that the medicinal product is administered twice daily then the assumed DD will be 0.2 ml/day. Therefore, DoT for 2 units of Droptimol will be equal to: (2 packages of medicinal product) x 5ml / (0.2 ml/day) = 50 days. The CALCULATED_DD_active_subst will be 0.5mg/day, i.e., (2 packages of medicinal product) x 12.5mg / 50 days.

**Input dataset**

medicinal_product_name* | date_dispensing* | date_prescription* | disp_number_medicinal_product* | dd$ | unit_dd$ | fixed duration_days$ | unit_of_presentation_type# | unit_of_presentation_num# | administration_dose_form# | administration_route# | medicinal_product_atc_code# | subst1_atc_code# | subst2_atc_code# | subst3_atc_code# | subst1_amount_per_form# | subst2_amount_per_form# | subst3_amount_per_form# | subst1_amount_unit# | subst2_amount_unit# | subst3_amount_unit# | subst1_concentration# | subst2_concentration# | subst3_concentration# | subst1_concentration_unit# | subst2_concentration_unit# | subst3_concentration_unit# | concentration_total_content# | concentration_total_content_unit# | medicinal_product_manufacturer#
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
CLOBESOL*CREMA 30G 0,05 |   |   | 1 | 2 | g |   | tube | 1 | tube | dermal/topical | D07AD01 | D07AD01 |   |   |   |   |   |   |   |   | 0,50 |   |   |   |   |   | 30 | g |  
DROPTIMOL*COLL FL 5ML 2,5MG/ML |   |   | 2 | 0,2 | ml |   | bottle | 1 | bottle | instill | S01ED01 | S01ED01 |   |   |   |   |   |   |   |   | 2,50 |   |   |   |   |   | 5 | ml |  


_*Variable from MEDICINE table_ of the ConcePTION Common Data Model

_#Variables from PRODUCT table_ of the ConcePTION Common Data Model

_$ These variables are not part of neither MEDICINE nor PRODUCTS table. They are inputed upon investigator choice_

_Columns "dd" and "dd_unit" may be filled with:_
_1) the variables of the MEDICINE table "presc_quantity_per_day" and_
_"presc_quantity_unit", respectively_
 _or _
_2) the corresponding DDD from ATC/DDD system_
 _or_
_3) the investigator can make an assumption for instance using information from the SmPC._

_In case the investigator choses to adopt a fixed-duration calculation approach the number of days to be assigned to each drug utilization record or to each medicinal product package unit should be filled in column "unit_dd"_


```
output <- CreateDOT(dataframe = input, 
                    calculation_approach = "Amount of pharmaceutical product per day", 
                    output_var = "DOT_recipe_3", 
                    output_dd1="CALCULATE_DD_subst1",
                    output_dd1_unit="CALCULATE_DD_subst1_unit",
                    disp_num_medicinal_product = "disp_number_medicinal_product",  
                    concentration_total_content= "concentration_total_content",
                    concentration_total_content_unit= "concentration_total_content_unit",
                    subst1_concentration= "subst1_concentration",
                    subst1_concentration_unit= "subst1_concentration_unit",
                    dd = "dd",
                    dd_unit = "unit_dd"
                    ) 
```


**Output dataset**

In the final dataset some new columns are added:
1) column "CALCULATED_DoT" (you can decide the column name specifying it in parameter "output_var")
2) columns containg specific daily dose per each active substance (we can have up to 3 different active sustances). For example, for active substanc 1 we find columns:"CALCULATE_DD_subst1" and "Unit_CALCULATED_DD_subst1"


medicinal_product_name | date_dispensing | date_prescription | disp_number_medicinal_product | dd | unit_dd | fixed_duration_days | unit_of_presentation_type | unit_of_presentation_num | administration_dose_form | administration_route | medicinal_product_atc_code | subst1_atc_code | subst2_atc_code | subst3_atc_code | subst1_amount_per_form | subst2_amount_per_form | subst3_amount_per_form | subst1_amount_unit | subst2_amount_unit | subst3_amount_unit | subst1_concentration | subst2_concentration | subst3_concentration | subst1_concentration_unit | subst2_concentration_unit | subst3_concentration_unit | concentration_total_content | concentration_total_content_unit | medicinal_product_manufacturer | total_active_substance1_amount_per_medicinal_product | total_active_substance2_amount_per_medicinal_product | total_active_substance3_amount_per_medicinal_product | total_active_substance1_amount_per_medicinal_product_unit | total_active_substance2_amount_per_medicinal_product_unit | total_active_substance3_amount_per_medicinal_product_unit | CALCULATED_DOT | CALCULATE_DD_subst1 | Unit_CALCULATED_DD_subst1 | CALCULATE_DD_subst2 | Unit_CALCULATED_DD_subst2
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
LOSARTAN ID ALM*28CPR   100+25MG |   |   | 3 |   |   | 30 | tablet | 28 | tablet | oral | C09DA01 | C09CA01 | C03AA03 |   | 100 | 25 |   | mg | mg |   |   |   |   |   |   |   |   |   |   | 2800 | 700 |   | mg | mg |   | 90 | 93.33 | mg | 23.33 | mg







### Example 4

 Examples of the calculation approach based on ‘’Fixed record duration’’

Consider two medicinal product packages, labelled respectively 'NEOTIGASON 30CPS 10MG' and 'NEOTIGASON 20CPS 25MG'. The former contains 30 tablets of 10mg, the latter 20 tablets of 25mg of the same antipsoriatic drug, acitretin. The total active substance amount contained in one package of medicinal product is 30 x 10mg = 300mg in the first example, and 20 x 25mg = 500mg in the second example. In a study were DoT has to be estimated in women of childbearing age it would be reasonable to assume a fixed duration, since this product has a teratogenic potential and its use in this population must be strictly controlled: the recommendation is that prescription of acitretin-based therapy should not exceed 30 days of treatment. Therefore, DoT = 30 days, in both examples. The CALCULATED_DD_active_subst for one drug utilization record containing 1 unit of the first medicinal product will be 10 mg, i.e. (1 package of medicinal product) x 300mg / (30 days). The CALCULATED_DD_active_subst for one drug utilization record containing 3 units of the second medicinal product will be 25mg/day, i.e. (3 packages of medicinal product) x 500mg/ 30 days.



**Input dataset**


medicinal_product_name* | disp_number_medicinal_product* | dd$ | unit_dd$ | fixed_duration_days$ | unit_of_presentation_type# | unit_of_presentation_num# | administration_dose_form# | administration_route# | medicinal_product_atc_code# | subst1_atc_code# | subst2_atc_code# | subst3_atc_code# | subst1_amount_per_form# | subst2_amount_per_form# | subst3_amount_per_form# | subst1_amount_unit#
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
NEOTIGASON 30CPS 10MG | 1 |   |   | 30 | tablet | 30 | tablet | oral | D05BB02 | D05BB02 |   |   | 10 |   |   | mg
NEOTIGASON 20CPS 25MG | 3 |   |   | 30 | tablet | 20 | tablet | oral | D05BB02 | D05BB02 |   |   | 25 |   |   | mg


_*Variable from MEDICINE table_  of the ConcePTION Common Data Model

_#Variables from PRODUCT table_  of the ConcePTION Common Data Model

_$ These variables are not part of neither MEDICINE nor PRODUCTS table. They are inputed upon investigator choice_

_Columns "dd" and "dd_unit" may be filled with:_
_1) the variables of the MEDICINE table "presc_quantity_per_day" and_
_"presc_quantity_unit", respectively_
 _or _
_2) the corresponding DDD from ATC/DDD system_
 _or_
_3) the investigator can make an assumption for instance using information from the SmPC._

_In case the investigator choses to adopt a fixed-duration calculation approach the number of days to be assigned to each drug utilization record or to each medicinal product package unit should be filled in column "unit_dd"_







```
output <- CreateDOT(dataframe = input, 
                    calculation_approach = "Fixed record duration", 
                    output_var = "CALCULATED_DOT", 
                    output_dd1 = "CALCULATE_DD_subst1", 
                    output_dd1_unit="CALCULATE_DD_subst1_unit",
                    fixed_duration_days="fixed_duration_days",
                    disp_num_medicinal_product = "disp_number_medicinal_product",
                    unit_of_presentation_num = "unit_of_presentation_num", 
                    subst1_amount_per_form = "subst1_amount_per_form",
                    subst1_amount_per_form_unit = "subst1_amount_unit"
                    
                    )  

```


**Output dataset**

In the final dataset some new columns are added:
1) column "CALCULATED_DoT" (you can decide the column name specifying it in parameter "output_var")
2) columns containg specific daily dose per each active substance (we can have up to 3 different active sustances). For example, for active substanc 1 we find columns:"CALCULATE_DD_subst1" and "Unit_CALCULATED_DD_subst1"


medicinal_product_name* | disp_number_medicinal_product* | dd$ | unit_dd$ | fixed_duration_days$ | unit_of_presentation_type# | unit_of_presentation_num# | administration_dose_form# | administration_route# | medicinal_product_atc_code# | subst1_atc_code# | subst2_atc_code# | subst3_atc_code# | subst1_amount_per_form# | subst2_amount_per_form# | subst3_amount_per_form# | subst1_amount_unit# | subst2_amount_unit# | subst3_amount_unit# | subst1_concentration# | subst2_concentration# | subst3_concentration# | subst1_concentration_unit# | subst2_concentration_unit# | subst3_concentration_unit# | concentration_total_content# | concentration_total_content_unit# | medicinal_product_manufacturer# | total_active_substance1_amount_per_medicinal_product | total_active_substance2_amount_per_medicinal_product | total_active_substance2_amount_per_medicinal_product | total_active_substance1_amount_per_medicinal_product_unit | total_active_substance2_amount_per_medicinal_product_unit | total_active_substance3_amount_per_medicinal_product_unit | CALCULATED_DOT | CALCULATE_DD_subst1 | Unit_CALCULATED_DD_subst1
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
NEOTIGASON 30CPS 10MG | 1 |   |   | 30 | tablet | 30 | tablet | oral | D05BB02 | D05BB02 |   |   | 10 |   |   | mg |   |   |   |   |   |   |   |   |   |   |   | 300 |   |   | mg |   |   | 30 | 10 | mg
NEOTIGASON 20CPS 25MG | 3 |   |   | 30 | tablet | 20 | tablet | oral | D05BB02 | D05BB02 |   |   | 25 |   |   | mg |   |   |   |   |   |   |   |   |   |   |   | 500 |   |   | mg |   |   | 30 | 75 | mg


### Example 5

 Examples of the calculation approach based on ‘’Fixed medicinal product package duration’’

In this example an antihypertensive medication containing losartan + idrochlorotiazide (LOSARTAN ID ALM*28CPR 100+25MG) to be administered once daily as oral tablets is reported. Each dispensed unit of medicinal product contains 28 tablets. The investigator may choose to approximate the duration of one unit of medicinal product 30 day to account, for instance, for imperfect treatment adherence. Therefore, DoT for a drug utilization record containing 3 units of LOSARTAN ID ALM*28CPR 100+25MG will be equal to 90 days, i.e. 3 units of medicinal product X 30 days. The CALCULATED DD for substance 1 (i.e. losartan) will be 93.33 mg, i.e. 2800 mg X 3 units of medicinal product / 90 days. The CALCULATED DD for substance 2 (i.e. hydrochlorothiazide) will be 23.33mg, i.e. 700 mg X 3 units of medicinal product / 90 days.



**Input dataset**

medicinal_product_name | date_dispensing | date_prescription | disp_number_medicinal_product | dd | unit_dd | fixed_duration_days | unit_of_presentation_type | unit_of_presentation_num | administration_dose_form | administration_route | medicinal_product_atc_code | subst1_atc_code | subst2_atc_code | subst3_atc_code | subst1_amount_per_form | subst2_amount_per_form | subst3_amount_per_form | subst1_amount_unit | subst2_amount_unit | subst3_amount_unit | subst1_concentration | subst2_concentration | subst3_concentration | subst1_concentration_unit | subst2_concentration_unit | subst3_concentration_unit | concentration_total_content | concentration_total_content_unit | medicinal_product_manufacturer |   |   |   |   |   |   |   |   |   |   |  
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
LOSARTAN ID ALM*28CPR 100+25MG |   |   | 3 |   |   | 30 | tablet | 28 | tablet | oral | C09DA01 | C09CA01 | C03AA03 |   | 100 | 25 |   | mg | mg |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |  


_*Variable from MEDICINE table_  of the ConcePTION Common Data Model

_#Variables from PRODUCT table_  of the ConcePTION Common Data Model

_$ These variables are not part of neither MEDICINE nor PRODUCTS table. They are inputed upon investigator choice_

_Columns "dd" and "dd_unit" may be filled with:_
_1) the variables of the MEDICINE table "presc_quantity_per_day" and_
_"presc_quantity_unit", respectively_
 _or _
_2) the corresponding DDD from ATC/DDD system_
 _or_
_3) the investigator can make an assumption for instance using information from the SmPC._

_In case the investigator choses to adopt a fixed-duration calculation approach the number of days to be assigned to each drug utilization record or to each medicinal product package unit should be filled in column "unit_dd"_


```
output <- CreateDOT(dataframe = input, 
                    calculation_approach = "Fixed medicinal product package duration", 
                    output_var = "CALCULATED_DOT", 
                    output_dd1 = "CALCULATE_DD_subst1", 
                    output_dd1_unit="CALCULATE_DD_subst1_unit",
                    output_dd2 = "CALCULATE_DD_subst2", 
                    output_dd2_unit="CALCULATE_DD_subst2_unit",
                    fixed_duration_days="fixed_duration_days",
                    disp_num_medicinal_product = "disp_number_medicinal_product",
                    unit_of_presentation_num = "unit_of_presentation_num", 
                    subst1_amount_per_form = "subst1_amount_per_form",
                    subst1_amount_per_form_unit = "subst1_amount_unit",
                    subst2_amount_per_form = "subst2_amount_per_form",
                    subst2_amount_per_form_unit = "subst2_amount_unit"

) 

```


**Output dataset**

medicinal_product_name | date_dispensing | date_prescription | disp_number_medicinal_product | dd | unit_dd | fixed_duration_days | unit_of_presentation_type | unit_of_presentation_num | administration_dose_form | administration_route | medicinal_product_atc_code | subst1_atc_code | subst2_atc_code | subst3_atc_code | subst1_amount_per_form | subst2_amount_per_form | subst3_amount_per_form | subst1_amount_unit | subst2_amount_unit | subst3_amount_unit | subst1_concentration | subst2_concentration | subst3_concentration | subst1_concentration_unit | subst2_concentration_unit | subst3_concentration_unit | concentration_total_content | concentration_total_content_unit | medicinal_product_manufacturer | total_active_substance1_amount_per_medicinal_product | total_active_substance2_amount_per_medicinal_product | total_active_substance1_amount_per_medicinal_product_unit | total_active_substance2_amount_per_medicinal_product_unit | CALCULATED_DOT | CALCULATE_DD_subst1 | Unit_CALCULATED_DD_subst1 | CALCULATE_DD_subst2 | Unit_CALCULATED_DD_subst2
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
LOSARTAN ID ALM*28CPR 100+25MG |   |   | 3 |   |   | 30 | tablet | 28 | tablet | oral | C09DA01 | C09CA01 | C03AA03 |   | 100 | 25 |   | mg | mg |   |   |   |   |   |   |   |   |   |   | 2800 | 700 | mg | mg | 90 | 93.33 | mg | 23.33 | mg

