The definitions listed here are inspired by the document Standard Terms of the European Directorate for the Quality of Medicines (EDQM) available [at this link](https://www.edqm.eu/documents/52006/389906/standard_terms_introduction_and_guidance_for_use.pdf/c31aaa23-59cc-8d3d-e394-ffe425bf9b7e?t=1649082718997). We also indicate the variables capturing the definitions in the [ConcePTION Common Data Model (CDM)](https://docs.google.com/spreadsheets/d/1hc-TBOfEzRBthGP78ZWIa13C0RdhU7bK/edit#gid=413205035).

This page is part of the wiki of the CreateDoT function: find [here](https://github.com/IMI-ConcePTION/CreateDoT/wiki#contents) the Table of Contents of the wiki.

## Medicinal product 
It is uniquely identified by a national or international marketing authorization code. Some examples of medicinal products marketed in Italy are 
* 'ATENOLOLO AHCL 50CPR 50MG', which includes 50 tablets, each containing 50 mg of atenol, a cardiovascular drug used for treating hypertension and other cardiovascular conditions
* 'DROPTIMOL COLL FL 5ML 2,5MG/ML', which includes one multi-dose container of 5ml of eye drops, where an anti-glaucoma drug, timolol, has a concentration of 2.5mg/ml
* 'LUMIGAN COLL30FL0,4ML 0,3MG/ML', which includes 30 single-dose containers (units of presentation) of 1.4 ml, each including a concentration of active substance of 0.3mg/ml of bimatoprost, an anti-glaucoma drug
*  'CLOBESOL*CREMA 30G 0,05%', which includes a multi-dose tube, containing 30 g of cream of to be applied on the skin, and 0,05% of this total amount is a corticosteroid
* 'LOSARTAN ID ALM*28CPR 100+25MG', which includes 28 oral tablets of an antihypertensive medication. Each tablet contains 100g of losartan (substance 1) and 25 mg of idrochlorotiazide (substance 2)

A medicinal product may contain, for instance, one or more blisters and a defined number of tablets or capsules, or it may correspond to a solution containing a defined concentration of one or more active substances, for instance a bottle of syrup. A medicinal product may contain one or more vials of an injectable solution, one multi-dose container of eye drops or even a defined number of single-dose eye drop containers... 

<i>In the ConcePTION CDM, the code of the medicinal product is stored in the variable medicinal_product_id which is the linkage key between the MEDICINES and the PRODUCTS tables. In PRODUCTS, the description of the medicinal product in the local language can also be stored, in the variable medicinal_product_name.</i>

## Drug utilization record

We use this term to indicate a record of a prescription, of a dispensing or an administration of a one or more medicinal products in an electronic healthcare databases. 

<i>In the ConcePTION CDM, this is any record of the MEDICINES tables.</i>

## Unit of presentation

Units of presentation are used to describe strength or quantity in terms of a countable entity, rather than a unit of measurement: for exampe tablets, syringes. “Unit of presentation” is a controlled vocabulary of the EDQM. For example, the strength of a modified-release tablet, such as “10 mg per tablet”, is expressed in terms of strength (‘10 mg’) per each unit of presentation (‘per tablet’). Similarly, where the quantity of product in a pre-filled syringe needs to be expressed, for example “10 ml per syringe”, a unit of presentation (‘syringe’) is also used. While a unit of presentation will often share the same name as another concept such as a basic dose form (e.g., tablets: see <i>dose form</i> below) or container (e.g., bottles), it is important that a separate list of terms is maintained for units of presentation, dose form, and container. There are other ways of expressing strength/quantity (e.g., as a concentration, using standard units of measurement, such as “0.5 mg/ml” or “5 mg per 100 ml”), see below.

<i>In the PRODUCTS table of the ConcePTION CDM, this is described by the variable unit_of_presentation_type: its vocabulary listed [here](https://docs.google.com/spreadsheets/d/1idAEKC440rkIYIxCSRmEVgEPj_UouUI-I3kxNCpJt3U/edit#gid=311052390) corresponds to the “unit of presentation” controlled vocabulary of the EDQM.</i>

## (Pharmaceutical) dose form or pharmaceutical product

The pharmaceutical product is the substance that contains the active product, as authorised for administration by a medicines regulatory agency and as represented with any corresponding regulated product information, e.g. 'cream'. It is intended here as a generalised version of the pharmaceutical dose form administrable to patients (e.g., capsule, tablet, powder, solution) that is contained in the medicinal product.  Depending on the specific type of dose form, a dose form can be taken by the patient as it is (e.g., 1 tablet) or as a defined part of the total content of medicinal product (e.g., 1 spoon of syrup, 5 ml of cream). In some cases, the dose form has the same name of the unit of presentation (e.g., tablet, capsule). The amount of pharmaceutical product is different from the substance amount per product (see below): dicloreum (medicinal product) is a tube containing 100 mg of cream (amount of pharmaceutical product) including 1 mg of diclofenac (substance amount per product). 

<i>In the PRODUCTS table of the ConcePTION CDM, the categorical variable representing the pharmaceutical dose form is the variable administration_dose_form, whose vocabulary listed [here](https://docs.google.com/spreadsheets/d/1idAEKC440rkIYIxCSRmEVgEPj_UouUI-I3kxNCpJt3U/edit#gid=1593059599) corresponds to the “basic dose form” controlled vocabulary of the EDQM. The amount of pharmaceutical product is stored in the variable concentration_total_content, whose unit of measurement is stored in the variable concentration_total_content_unit. For example: a tube containing 60 mg of cream (concentration_total_content = 60, concentration_total_content_unit = mg), or a bottle containing 100ml of oral solution (concentration_total_content = 100, concentration_total_content_unit = ml). If the mdicinal product contains multiple units of presentation, this variable refers to each unit of presentation.</i>

## Substance amount per form

It is the amount of active substance contained in one administrable dose form contained in a medicinal product (e.g. tablet containing 10mg ramipril, suppository containing 500mg of acetaminophen). 

<i>In the PRODUCTS table of the ConcePTION CDM, the amount of active substance is described in the variable subst1_amount_per_form, whose unit of measurement is stored in subst1_amount_unit. If the medicinal product contains multiple active principles, their amount is stored also in subst2_amount_per_form/subst2_amount_unit and if necessary subst3_amount_per_form/subst3_amount_unit. The amount of active substance is represented by a mass (e.g., mg) or by a concentration (e.g, mg/ml), according to the nature of the pharmaceutical form of the medicinal product (i.e., if it is a solid or a liquid).</i>

## Substance concentration

It expresses the fraction of total active substance amount on the total mass or volume of the pharmaceutical product contained in the medicinal products (e.g., a cough syrup containing carbocisteine at a concentration of 750 mg/15 ml) 
