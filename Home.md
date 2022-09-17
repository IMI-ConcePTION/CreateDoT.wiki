# CreateDoT

## Context

When a study is conducted based on electronic healthcare records of dispensings or prescriptions of medicinal products, date of dispensing or prescription is normally known, and it is a well-established assumption that the date of the first record is the start of drug use. However, other information is incomplete, and assumptions on dosing and duration of drug use need to me made upfront by the investigators. The assumption chosen by the investigators needs to take into account the characteristics of the specific pharmacoepidemiologic study, as well as the specific information available in the data sources in the study. This function allows categorising and implementing such choices. The output of this function then can be further processed to assess adherence or persistence to treatment, trajectories of use, etc.  

## Purpose
The CreateDOT function is meant to be used to harmonize information on days of exposure to a box (package) or set of boxes of a certain treatment prescription or dispensation across different databases, which have heterogenous information available, by a series of categorized calculation choices.
CreateDOT takes as input a dataset containing longitudinal records of prescriptions or dispensings, alongside with other information (e.g. product information, Defined Daily Dose (DDD)), and a ‘recipe’ of choice of the investigator. We use the term recipe to refer to the algorithm used to identify or calculate the number of days of treatment contained in a prescribed/dispensed box (or boxes). 
The output of CreateDOT is a new variable containing the number of days of treatment prescribed/dispensed, per individual prescription/dispensing record. CreateDOT may also be specified to provide, as output, a calculation of the daily dose, based on input parameters specified by the user.

Note that after CreateDOT has created the number of days of treatment, it is the responsibility of the user to make further assumptions on whether such days of treatment happen immediately and regularly, or not: the function in itself does not compute a variable indicating the end of treatment.

<i>Example 1: If a record contains information that 3 boxes of medication were dispensed, containing a total of 100mg of active ingredient per box, and a defined daily dose of 5mg per day is assumed, using the recipe "Total substance amount" the function will calculate the DOT as 100*3/5 = 60 days.

Example 2: If a record contains information that a patient received a box of 90 tablets and a prescription of 2 tablets per day, using the recipe "Prescribed quantity" the function will calculate the DOT as 90/2 = 45 days. </i>

For more examples, see the EXAMPLES section at the end of the document.
The output of this function can be used as an analysis available or input for constructing treatment episodes using AdhereR.

The user must specify at least one additional parameter (from the statistical analysis plan), indicating which <i>recipe</i> will be used to estimate the days of treatment. 
The function may be applied iteratively to first apply one recipe, and where input values for the first recipe are missing, then apply a second/third/n-th recipe, to calculate days of treatments differently fro different types of medicines.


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


