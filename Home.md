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
    * [Appendix: computing the total active substance amount per medicinal product](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Appendix:-computing-the-total-substance-amount-per-medicinal-product)
* [Structure of input data](https://github.com/IMI-ConcePTION/CreateDoT/wiki#structure-of-input-data)
* [Arguments of the function](https://github.com/IMI-ConcePTION/CreateDoT/wiki#parameters-of-the-function)



## Context

[Back to the Wiki Contents](https://github.com/IMI-ConcePTION/CreateDoT/wiki#contents)

When a pharmacoepidemiology study is conducted using electronic healthcare datasources, person-level exposure to medications is assessed based on the electronic drug utilization records collecting information on either prescription, dispensing or administration of one or more medicinal products of interest ([Overbeek 2017](https://pubmed.ncbi.nlm.nih.gov/28342563/), [Rasmussen 2023](https://pubmed.ncbi.nlm.nih.gov/35819240/), [Roberto 2020](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7067445/)). Notably, the information items collected in a drug utilization record is usually datasource-specific. In fact, while the date of dispensing, prescription or administration is usually available, other information items concerning the drug utilization event might be incomplete or even not captured in a specific electronic healthcare datasources (REF). In particular, the prescribed/administered daily dose and/or the treatment duration are often imputed or calculated based on assumptions that are made upfront by the investigator (REF). 
Although it is a well-established assumption that the date of the first drug utilization record of interest is the start of drug use, missing daily dose and/or treatment duration need to be calculated or imputed based on specific assumptions that take into account the information items available in the datasource-specific drug utilization record (e.g. days supplied, prescribed daily dose, medicinal product strenght, number of dosage units), as well as the characteristics of the specific pharmacoepidemiologic study (e.g. indication for drug use in the study population)(REF). 
Whenever the actual days supplied are missing or not recorded in a data source specific drug utilization record, several calculation approaches can be adopted for calculating treatment duration even when the prescribed/administered daily dose is known and data from a unique healthcare datasource is considered (REF). Consequentley, in multi-database studies the standardization of such calculation approaches for the assessment of exposure duration associated to each single drug utilization record of interest becomes fundamental to facilitate both the documentation of study methods and the comparison of results from the different datasources contributing to the study.

## Purpose
The CreateDoT function is meant to be used for harmonizing the calculation of days of exposure associated to a single record of utilization of a medicianl product (i.e. prescription, dispensing or administration), or set of medicinal products, across different observational healthcare data sources. CreateDoT aims at defining a set of categorized standard calculation choices, i.e. 'recipes', that take as input a dataset of longitudinal drug utilization records along with other information such as the medicinal product characteristics and the daily dose prescribed by the physician or assumed by the investigator. We use the term ‘recipe’ to refer to the algorithm used to calculate the number of days of treatment corresponding to a record of utilization of a specific medicinal product. The output of CreateDOT is a new variable containing the number of days of treatment per individual prescription/dispensing record. CreateDOT may also be specified to provide, as output, a calculation of the daily dose of active substance, based on input parameters specified by the user.

## General consideration and caveat
After CreateDOT has created the number of days of treatment for each drug utilization record of interest, it is the responsibility of the user to make further assumptions on whether such days of treatment happen immediately and regularly, or not. The function in itself does not compute a variable indicating the end of continuous treatment episodes that consist in more than one consecutive drug utilization record. For the latter, further assumption are needed to define how to manage overlaps and gaps between the estimated duration of two or more consecutive records of utilization of the medicinal product(s) of interest. Therefore, the output of this function needs to be further processed to assess either the duration of continuous treatment episodes, the average daily dose consumed during a continuous treatment episode, adherence or persistence to treatment, trajectories of use, etc. The choices underlying such additional steps are not explored in this document. However, the output of the CreateDOT function can be used both as an analysis variable itself, or, for instance, as an input to build episodes of treatment using AdhereR.

<i>Example A: If a drug dispensing record contains information that 3 boxes of medicinal product were dispensed, containing a total of 100mg of active ingredient per box, and the investigator assumed that a daily dose of 5mg/day was taken, because this is the Defined Daily Dose of the World Health Organization for this ingredient, the recipe "Active substance amount per day" should be used, and the function will calculate the DoT of the record as 3x100/5 = 60 days.</i>

<i>Example B: If a drug prescription record contains information that a patient was dispensed a medicinal product containing 90 tablets and the prescribed daily dose was 2 tablets per day, the recipe "Unit of presentations per day" should be used, and the function will calculate the DoT of the record as 1x90/2 = 45 days.</i>

<i>Example C: If a drug dispensing record contains information that a woman of childbearing age received a medicinal product with teratogenic risk for which a treatment no longer than 30 days is recommended, the recipe "Fixed record duration" should be used, and the function will associate to the drug utilization record a DoT of 30 days.</i>

For more examples, see the the section [Description of recipes](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Description-of-recipes).

The user must specify at least one additional parameter (from the statistical analysis plan), corresponding to the specific recipe with the relevant daily dose or fixed number of days of duration that will be used to estimate the days of treatment. The function may be applied iteratively to first apply one recipe, and where input values for the first recipe are missing, then apply a second/third/n-th recipe, to calculate days of treatments differently from different types of medicines.

## Glossary

The Glossary is available at [this link](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Glossary).

## Description of recipes

The description of the recipes are available at [this link](https://github.com/IMI-ConcePTION/CreateDoT/wiki/Description-of-recipes).

## Structure of input data

Input data consists of a data.table (R format) data set containing entries of prescriptions, dispensings or administration at the individual record level for a selection of the variables (parameters) listed in the table below. For example, the data.table table may be derived from the combination of information from multiple tables (for example, formatted according to the ConcepTION Common Data Model, or according to a different common data model). 
The function assumes that every drug utilization record represents one prescription, dispensing or administration event. If not already the case, prior to applying the function, the input data must be pre-processed so that there is one row per drug utilization record. 

## Parameters of the function

```
output <- CreateDOT(dataframe = input, 
                    recipe = ["Units of presentations per day"/"Active substance amount per day"/"Amount of pharmaceutical product per day"/"Fixed record duration"/"Fixed medicinal product unit duration"], 
                    output_var = "DOT_recipe_1", 
                    disp_num_medicinal_product = "disp_num_medicinal_product",  
                    unit_of_presentation_num = "unit_of_presentation_num", 
                    presc_quantity_per_day = "presc_quantity_per_day",
                    subst_amount_per_form = "subst_amount_per_form",
                    subst_amount_per_form_unit = "unit_subst_amount_per_form",
                    dd = "dd",
                    dd_unit = "unit_dd"
                    ) 
```

...

## Test examples

### Example 1

```
output <- CreateDOT(dataframe = input, 
                    recipe = "Units of presentations per day", 
                    output_var = "CALCULATED_DoT",
                    disp_num_medicinal_product = "disp_num_medicinal_product",  
                    unit_of_presentation_num = "unit_of_presentation_num", 
                    subst1_amount_per_form = "subst1_amount_per_form",
                    subst1_amount_per_form_unit = "subst1_amount_unit",
                    subst1_concentration = "subst1_concentration",
                    subst1_concentration_unit = "subst1_concentration_unit",
                    concentration_total_content= "concentration_total_content",
                    dd="dd",
                    dd_unit = "unit_dd", #name of the column containing the chosen dd
                    unit_of_presentation="unit_of_presentation_type",
                    output_dd1="CALCULATE_DD_subst1",
                    output_dd1_unit="CALCULATE_DD_subst1_unit"
                    )  
```

[This example](https://github.com/IMI-ConcePTION/CreateDoT/tree/main/examples/example_01) shows ...

<img src="https://render.githubusercontent.com/render/math?math=\large\frac{1*30}{2} = 15\:days "> 


