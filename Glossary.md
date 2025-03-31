The definitions listed here are inspired by the document Standard Terms of the European Directorate for the Quality of Medicines (EDQM) available [at this link](https://www.edqm.eu/documents/52006/389906/standard_terms_introduction_and_guidance_for_use.pdf/c31aaa23-59cc-8d3d-e394-ffe425bf9b7e?t=1649082718997). We also indicate the variables capturing the definitions in the [ConcePTION Common Data Model (CDM)](https://docs.google.com/spreadsheets/d/1hc-TBOfEzRBthGP78ZWIa13C0RdhU7bK/edit#gid=413205035) and the corresponding items from the ISO standands for the Identification of Medicinal Products (IDMP)([ISO 11615:2017](https://www.iso.org/obp/ui/en/#iso:std:iso:11615:ed-2:v1:en),[ISO 11239:2023](https://www.iso.org/obp/ui/en/#iso:std:iso:11239:ed-2:v1:en:term:3.1.4),[EMA-Data on Medicines](https://www.ema.europa.eu/en/human-regulatory-overview/research-development/data-medicines-iso-idmp-standards-overview#ema-inpage-item-18327)).

This page is part of the wiki of the CreateDoT function: find [here](https://github.com/IMI-ConcePTION/CreateDoT/wiki#contents) the Table of Contents of the wiki.

## Medicinal product 
It is a product of medicinal nature authorised for marketing (see a more sophisticated definition [here](https://www.ema.europa.eu/en/glossary/medicinal-product)). It is uniquely identified at package level by a national/international medicine identifier code. 

Some examples of medicinal product packages marketed in Italy are :

* 'ATENOLOLO AHCL 50CPR 50MG', which includes 50 tablets, each containing 50 mg of atenol, a cardiovascular drug used for treating hypertension and other cardiovascular conditions
* 'DROPTIMOL COLL FL 5ML 2,5MG/ML', which includes one multi-dose container of 5ml of eye drops, where an anti-glaucoma drug, timolol, has a concentration of 2.5 mg/ml
* 'LUMIGAN COLL30FL0,4ML 0,3MG/ML', which includes 30 single-dose containers (units of presentation) of 0.4 ml of anti-glaucoma eye drops each. The concentration of the active substance, bimatoprost, is 0.3 mg/ml
* 'CLOBESOL*CREMA 30G 0,05%', which includes a multi-dose tube, containing 30 g of cream to be applied on the skin. The 0.05% of the total amount of cream contained in the multi-dose tube is a corticosteroid, clobetasol.
* 'LOSARTAN ID ALM*28CPR 100+25MG', which includes 28 oral tablets of an antihypertensive medication. Each tablet contains 100 g of losartan (substance 1) and 25 mg of idrochlorotiazide (substance 2).

A medicinal product package may contain, for instance, a defined number of tablets or capsules, or it may correspond to a solution containing a defined concentration of one or more active substances, for instance a bottle of syrup. A medicinal product package may contain one or more vials of an injectable solution, one multi-dose container of eye drops or even a defined number of single-dose eye drop containers...

_In the ConcePTION CDM, the code of the medicinal product is stored in the variable medicinal_product_id which is the linkage key between the MEDICINES and the PRODUCTS tables. In PRODUCTS, the description of the medicinal product in the local language can also be stored, in the variable medicinal_product_name. _

_The ISO standard corresponding to the ‘’medicinal_product_id’’ of the ConcePTION CDM is the [«Medicinal Product Package Identifier»]( https://www.iso.org/obp/ui/en/#iso:std:iso:11615:ed-2:v1:en)._

## Drug utilization record

We use this term to indicate a record of a prescription, dispensing or administration event of one or more packages of one or more medicinal products in an electronic healthcare databases.

_In the ConcePTION CDM, a drug utilization record correspond to a record of the MEDICINES tables._

## Unit of presentation

Units of presentations are qualitative terms identifying the countable entity in which the strength(s) of the medicinal product is presented and described: for exampe tablets, syringes. “Unit of presentation” is a controlled vocabulary of the EDQM. For example, the strength of a modified-release tablet, such as “10 mg per tablet”, is expressed in terms of strength (‘10 mg’) per each unit of presentation (‘per tablet’). Similarly, w[here](https://docs.google.com/spreadsheets/d/1idAEKC440rkIYIxCSRmEVgEPj_UouUI-I3kxNCpJt3U/edit#gid=311052390) the quantity of product in a pre-filled syringe needs to be expressed, for example “10 ml per syringe”, a unit of presentation (‘syringe’) is also used. While a unit of presentation will often share the same name as another concept, such as pharmaceutical dose form (e.g., tablets: see pharmaceutical dose form below) or container (e.g., bottles), it is important that a separate list of terms is maintained for units of presentation, pharmaceutical dose forms, and containers. There are other ways of expressing strength/quantity (e.g., as a concentration, using standard units of measurement, such as “0.5 mg/ml” or “5 mg per 100 ml”), see below.

_In the PRODUCTS table of the ConcePTION CDM, this is described by the variable unit_of_presentation_type: its vocabulary listed here corresponds to the “unit of presentation” controlled vocabulary of the EDQM. The number of units of presentations included in the medicinal product is stored in the variable unit_of_presentation_num. _

_The definitions of «unit of presentation» used in the ConcePTION CDM is in line with the corresponding ISO standard «Unit of presentation»([ISO 11239:2023](https://www.iso.org/obp/ui/en/#iso:std:iso:11239:ed-2:v1:en:term:3.1.4))._

## Pharmaceutical dose form and Pharmaceutical product

The pharmaceutical dose form is the physical manifestation of a product that contains the active ingredient(s) and/or inactive ingredient(s) that are intended to be delivered to the patient (e.g. cream, capsule, tablet, powder, oral solution). A slightly more sohpisticated concept is the pharmaceutical product([ISO 11615:2017](https://www.iso.org/obp/ui/en/#iso:std:iso:11615:ed-2:v1:en),[ISO 11239:2023](https://www.iso.org/obp/ui/en/#iso:std:iso:11239:ed-2:v1:en:term:3.1.4)) which represents the qualitative and quantitative composition of a medicinal product in the pharmaceutical dose form authorised for administration by a medicines regulatory agency and as represented with any corresponding regulated product information, we will not use this concept in a direct manner.

Depending on the specific type of pharmaceutical dose form, the medicine can be administered as it is (e.g., 1 tablet) or as a defined part (e.g., 1 spoon of syrup, 5 ml of cream). In some cases, the pharmaceutical dose form has the same name as the unit of presentation (e.g., tablet, capsule). It must be noted that the amount of active substance usually represents only a portion of the total amount of the pharmaceutical product (see below): 'dicloreum cream 1%' (medicinal product) is a tube containing 100 mg of cream (amount of pharmaceutical dose form) including 1 mg of diclofenac (amount of active substance).

_In the PRODUCTS table of the ConcePTION CDM, the categorical variable representing the pharmaceutical dose form is the variable administration_dose_form, which correspond to the EDQM standard term and ISO standard “basic dose form”([ISO 11615:2017](https://www.iso.org/obp/ui/en/#iso:std:iso:11615:ed-2:v1:en),[ISO 11239:2023](https://www.iso.org/obp/ui/en/#iso:std:iso:11239:ed-2:v1:en:term:3.1.4),[EMA-Data on Medicines](https://www.ema.europa.eu/en/human-regulatory-overview/research-development/data-medicines-iso-idmp-standards-overview#ema-inpage-item-18327)). The corresponding controlled vocabulary from the EDQM is listed [here](https://docs.google.com/spreadsheets/d/1idAEKC440rkIYIxCSRmEVgEPj_UouUI-I3kxNCpJt3U/edit#gid=1593059599). The amount of pharmaceutical dose form correspond to the size of the container of the medicinal product of interest and it is stored in the variable concentration_total_content of the ConcePTION CDM, whose unit of measurement is stored in the variable concentration_total_content_unit. For example: a tube containing 60 mg of cream (concentration_total_content = 60, concentration_total_content_unit = mg), or a bottle containing 100ml of oral solution (concentration_total_content = 100, concentration_total_content_unit = ml). If the medicinal product contains multiple units of presentation, this variable refers to each unit of presentation: e.g., if the medicinal product contains 30 single-dose containers of 1.4 ml, concentration_total_content = 1.4 and concentration_total_content_unit = ml._

## Amount of active substance and concentration of active substance

The quantity of active substance contained in one unit of presentation may be stored in the data in two different manners

•	as a direct measurement (e.g. tablet containing 10mg ramipril, suppository containing 500mg of acetaminophen);

•	as a fraction/ratio of the the pharmaceutical product, that is:

o	either the mass/volume of active substance as a fraction of the mass/volume of the pharmaceutical product in one unit of presentation (e.g., 30g of cream containg 0,05% of active principle, that is, 1.5mg of active principle), or

o	as a concentration, i.e. the ratio between the mass of active substance and the volume of the pharmaceutical dose form in one unit of presentation (e.g., a contained of 5ml of eye drops, with concentration of 2.5mg/ml).


_In the PRODUCTS table of the ConcePTION CDM, the amount of active substance can be described by two sets of variables, according to whether it is available as a direct measurement or as a concentration_

_•	a direct measurement is stored in the variable subst1_amount_per_form, whose unit of measurement is stored in subst1_amount_unit. If the medicinal product contains multiple active principles, their amount is stored also in subst2_amount_per_form/subst2_amount_unit and if necessary subst3_amount_per_form/subst3_amount_unit._

_•	a concentration is stored in subst1_concentration, whose unit is stored in subst1_concentration_unit (e.g, mg/ml). If the medicinal product contains multiple active principles, their concentration is stored also in subst2_concentration/subst2_concentration_unit and if necessary subst3_concentration/subst3_concentration_unit._

