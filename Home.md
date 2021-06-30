# CreateDOT

## Context

When a study is conducted based on electronic healthcare records of dispensings or prescriptions of medicinal products, date of dispensing or prescription is normally known, and it is a well-established assumption that the date of the first record is the start of drug use. However, other information is incomplete, and assumptions on dosing and duration of drug use need to me made upfront by the investigators. The assumption chosen by the investigators needs to take into account the characteristics of the specific pharmacoepidemiologic study, as well as the specific information available in the data sources in the study. This function allows categorising and implementing such choices. The output of this function then can be further processed to assess adherence or persistence to treatment, trajectories of use, etc.  

## Purpose
The CreateDOT function is meant to be used to harmonize information on days of exposure to a box (package) or set of boxes of a certain treatment prescription or dispensation across different databases, which have heterogenous information available, by a series of categorized calculation choices.
CreateDOT takes as input a dataset containing longitudinal records of prescriptions or dispensings, alongside with other information (e.g. product information, Defined Daily Dose (DDD)), and a ‘recipe’ of choice of the investigator. We use the term recipe to refer to the algorithm used to identify or calculate the number of days of treatment contained in a prescribed/dispensed box (or boxes). 
The output of CreateDOT is a new variable containing the number of days of treatment prescribed/dispensed, per individual prescription/dispensing record. By default, this function assumes adherence and regularity of medicine intake. CreateDOT may also be specified to provide, as output, a calculation of the daily dose, based on input parameters specified by the user.

<i>Example 1: If a record contains information that 3 boxes of medication were dispensed, containing a total of 100mg of active ingredient per box, and a defined daily dose of 5mg per day is assumed, the function will calculate the DOT as 100*3/5 = 60 days.

Example 2: If a record contains information that a patient was prescribed 90 tablets and a daily dose of 2 tablets per day, the function will calculate the DOT as 90/2 = 45 days. </i>

For more examples, see the EXAMPLES section at the end of the document.
The output of this function can be used as an analysis available or input for constructing treatment episodes using AdhereR.


## Input
