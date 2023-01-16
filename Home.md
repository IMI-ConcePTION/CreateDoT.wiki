# CreateDoT

## Contents

* [Context](https://github.com/IMI-ConcePTION/CreateDoT/wiki#context)
* [Purpose](https://github.com/IMI-ConcePTION/CreateDoT/wiki#purpose)
* [General consideration and caveat](https://github.com/IMI-ConcePTION/CreateDoT/wiki#general-consideration-and-caveat)
* [Glossary](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Glossary)
* [Description of recipes](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Description-of-recipes)
    * [DD-based recipes](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Description-of-recipes#dd-based-recipes)
         1. [Units of presentations per day](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Description-of-recipes#units-of-presentations-per-day)
         2. [Active substance amount per day](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Description-of-recipes#active-substance-amount-per-day)
         3. [Amount of pharmaceutical product per day](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Description-of-recipes#amount-of-pharmaceutical-product-per-day)
    * [Fixed duration-based recipes](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Description-of-recipes#fixed-duration-based-recipes)
         1. [Fixed record duration](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Description-of-recipes#fixed-record-duration)
         2. [Fixed medicinal product unit duration](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Description-of-recipes#fixed-medicinal-product-unit-duration) 
* [Structure of input data](https://github.com/IMI-ConcePTION/CreateDoT/wiki#structure-of-input-data)
* [Arguments of the function](https://github.com/IMI-ConcePTION/CreateDoT/wiki#parameters-of-the-function)



## Context

[Back to the Wiki Contents](https://github.com/IMI-ConcePTION/CreateDoT/wiki#contents)

When a study is conducted based on electronic healthcare records of dispensings, prescriptions or administration of medicinal products, date of dispensing, prescription or administration is normally known, and it is a well-established assumption that the date of the first record is the start of drug use. However, other information is often incomplete, and assumptions on daily dose and/or duration of the observed drug utilization record need to be made upfront by the investigators. The assumption chosen by the investigators needs to take into account the characteristics of the specific pharmacoepidemiologic study, as well as the specific information available in the data sources included in the study. Since different calculation approaches can be adopted even when data from a unique healthcare data source is considered, in multi-database studies standardization of calculation approaches becomes fundamental to facilitate both the documentation of study methods and the comparison of results from the different contributing data sources. 

## Purpose
The CreateDoT function is meant to be used for harmonizing the calculation of days of exposure associated to a single record of utilization of a medicinal product (i.e. prescription, dispensing or administration), or set of medicinal products, across different observational healthcare data sources. CreateDoT aims to define a set of categorized standard calculation choices that take as input a dataset of longitudinal records of drug utilization along with other information (e.g. medicinal product information, daily dose), and the specific ‘recipe’ chosen by the investigator. We use the term ‘recipe’ to refer to the algorithm used to calculate the number of days of treatment corresponding to a record of utilization of a specific medicinal product. The output of CreateDOT is a new variable containing the number of days of treatment per individual prescription/dispensing record. CreateDOT may also be specified to provide, as output, a calculation of the daily dose of active substance, based on input parameters specified by the user.

## General consideration and caveat
After CreateDOT has created the number of days of treatment for each record of interest, it is the responsibility of the user to make further assumptions on whether such days of treatment happen immediately and regularly, or not. The function in itself does not compute a variable indicating the end of continuous treatment episodes that consist in more than one consecutive record of drug prescription/dispensing. For the latter, further assumption are needed to define how to manage overlaps and gaps between the estimated duration of two or more consecutive records of utilization of the medicinal product(s) of interest. Therefore, the output of this function needs to be further processed to assess either the duration of continuous treatment episodes, the average daily dose consumed during a continuous treatment episode, adherence or persistence to treatment, trajectories of use, etc. which functions are not considered in this document. Therefore, the output of this function can be used, for instance, as an analysis variable or as an input for constructing episodes of continuous treatment using AdhereR.

<i>Example A: If a drug dispensing record contains information that 3 boxes of medicinal product were dispensed, containing a total of 100mg of active ingredient per box, and the investigator assumed that a daily dose of 5mg was taken, using the recipe "Active substance amount per day" the function will calculate the DOT as 100*3/5 = 60 days.</i>

<i>Example B: If a drug prescription record contains information that a patient was prescribed a medicinal product containing 90 tablets, where ‘tablet’ is the unit of presentations of the medicinal product, and the prescribed daily dose was 2 tablets per day, using the recipe "Unit of presentations per day" the function will calculate the DOT as 90/2 = 45 days.</i>

<i>Example C: If a drug dispensing record contains information that a patient received a specific medicinal product for which the expected treatment duration is one month irrespective of dose strength and number of dosage units, using the recipe "Fixed record duration" the function will associate to each record of interest a DOT of 30 days.</i>

For more examples, see the the section [Description of recipes](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Description-of-recipes).

The user must specify at least one additional parameter (from the statistical analysis plan), corresponding to the specific recipe with the relevant daily dose or fixed number of days of duration that will be used to estimate the days of treatment. The function may be applied iteratively to first apply one recipe, and where input values for the first recipe are missing, then apply a second/third/n-th recipe, to calculate days of treatments differently from different types of medicines.

## Glossary

The Glossary is available at [this link](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Glossary).

## Description of recipes

The description of the recipes are available at [this link](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Description-of-recipes).

## Structure of input data

Input data consists of a data.table (R format) data set containing entries of prescriptions or dispensings at the individual record level for a selection of the variables (parameters) listed in the table below. For example, the data.table table may be derived from of the combination of information from multiple tables (for example, formatted according to the ConcepTION Common Data Model, or according to a different common data model). 
The function assumes that every record represents one prescription or dispensing. If not already the case, prior to applying the function, the input data must be pre-processed so that there is one row per prescription/dispensing. 

## Parameters of the function

- **General**

   - **dataframe**: the input data.table, must be an object in the environment 
   - **recipe**: a string specifying the recipe, currently available
        - "Prescribed quantity"
        - "Substance amount"
        - "Total substance amount"
        - "Prescribed quantity-DD calculation"  
   - **output_var**: a string specifying the name of the variable that will be created containing days of treatment. Default = “days_of_treatment”
   - **output_dd1**: a string specifying the name of an additional variable that will be created containing the calculated dd of an active substance 1
   - **output_dd2**: a string specifying the name of an additional variable that will be created containing the calculated dd of an active substance 2
   - **output_dd3**: a string specifying the name of an additional variable that will be created containing the calculated dd of an active substance 3

- **Recipe parameters** 
   - for recipe "Prescribed quantity"
        - **disp_num_medicinal_product**:  a string specifying the name of variable containing the number of units of medicinal product dispensed (typically: the number of packages)
        - **unit_of_presentation_num**: a string specifying the name of variable containing the number of prescribed or dispensed number of units of presentation of the product (typically: the number of tables; or: the number of bottles)
        - **presc_quantity_per_day**: a string specifying the name of variable containing prescribed quantity of units of presentation  to be taken daily
    - for recipe "Substance amount"
        - **disp_num_medicinal_product**:  a string specifying the name of variable containing the number of units of medicinal product dispensed (typically: the number of packages)
        - **subst_amount_per_form**: a string specifying the name of variable containing the amount of active principle in a dose form
        - **subst_amount_per_form_unit**: a string specifying the name of variable containing units of the total amount of active ingredient in a dose form   
        - **unit_of_presentation_num**: a string specifying the name of variable containing the number of prescribed or dispensed number of units of presentation of the product (typically: the number of tables; or: the number of bottles)
        - **dd**: a string specifying the name of variable containing the daily dose 
        - **dd_unit**: a string specifying the name of variable containing unit of measurement of dose attributed to the DD

    - for recipe "Total substance amount"
        - **disp_num_medicinal_product**:  a string specifying the name of variable containing the number of units of medicinal product dispensed (typically: the number of packages)
        - **total_amount_per_medicinal_product**: a string specifying the name of variable containing the quantity of the active principle per unit of medicinal product  
        - **total_amount_per_medicinal_product_unit** : a string specifying the name of variable containing units of the total quantity of the active principle per unit of medicinal product
        - **dd**: a string specifying the name of variable containing the daily dose 
        - **dd_unit**: a string specifying the name of variable containing unit of measurement of dose attributed to the DD

    - for recipe "Prescribed quantity-DD calculation"  
        - **disp_num_medicinal_product**:  a string specifying the name of variable containing the number of units of medicinal product dispensed (typically: the number of packages)
        - **unit_of_presentation_num**: a string specifying the name of variable containing the number of prescribed or dispensed number of units of presentation of the product (typically: the number of tables; or: the number of bottles)
        - **presc_quantity_per_day**: a string specifying the name of variable containing prescribed quantity of unit of presentations to be taken daily
        - **subst_amount_per_form_subst1**: a string specifying the name of variable containing the quantity of the active ingredient 1 per dose form or unit of presentation
        - **subst_amount_per_form_subst2** (optional): a string specifying the name of variable containing the quantity of the active ingredient 2 per dose form or unit of presentation
        - **subst_amount_per_form_subst3** (optional): a string specifying the name of variable containing the quantity of the active ingredient 3 per dose form or unit of presentation
        - **subst_amount_per_form_subst1_unit**: a string specifying the name of variable containing the unit of measure of active ingredient 1
        - **subst_amount_per_form_subst2_unit** (optional): a string specifying the name of variable containing the unit of measure of active ingredient 2
        - **subst_amount_per_form_subst3_unit** (optional): a string specifying the name of variable containing the unit of measure of active ingredient 3

## Test examples

<img src="https://render.githubusercontent.com/render/math?math=\large\frac{1*30}{2} = 15\:days "> 


