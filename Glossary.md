The definitions listed here are inspired by the document Standard Terms of the European Directorate for the Quality of Medicines (EDQM) available [at this link](https://www.edqm.eu/documents/52006/389906/standard_terms_introduction_and_guidance_for_use.pdf/c31aaa23-59cc-8d3d-e394-ffe425bf9b7e?t=1649082718997). We also indicate the variables capturing the definitions in the [ConcePTION Common Data Model (CDM)](https://docs.google.com/spreadsheets/d/1hc-TBOfEzRBthGP78ZWIa13C0RdhU7bK/edit#gid=413205035) and the corresponding items from the ISO standands for the Identification of Medicinal Products (IDMP)([ISO 11615:2017](https://www.iso.org/obp/ui/en/#iso:std:iso:11615:ed-2:v1:en),[ISO 11239:2023](https://www.iso.org/obp/ui/en/#iso:std:iso:11239:ed-2:v1:en:term:3.1.4),[EMA-Data on Medicines](https://www.ema.europa.eu/en/human-regulatory-overview/research-development/data-medicines-iso-idmp-standards-overview#ema-inpage-item-18327)).

This page is part of the wiki of the CreateDoT function: find [here](https://github.com/IMI-ConcePTION/CreateDoT/wiki#contents) the Table of Contents of the wiki.

## Medicinal product package
A medicinal product authorised for marketing containing substances to treat, prevent, or diagnose diseases. Identified at the package level by a national/international medicine identifier code.

Some examples of medicinal product packages marketed in Italy are :

* 'ATENOLOLO AHCL 50CPR 50MG', which includes 50 tablets, each containing 50 mg of atenol, a cardiovascular drug used for treating hypertension and other cardiovascular conditions
* 'DROPTIMOL COLL FL 5ML 2,5MG/ML', which includes one multi-dose container of 5ml of eye drops, where an anti-glaucoma drug, timolol, has a concentration of 2.5 mg/ml
* 'LUMIGAN COLL30FL0,4ML 0,3MG/ML', which includes 30 single-dose containers (units of presentation) of 0.4 ml of anti-glaucoma eye drops each. The concentration of the active substance, bimatoprost, is 0.3 mg/ml
* 'CLOBESOL*CREMA 30G 0,05%', which includes a multi-dose tube, containing 30 g of cream to be applied on the skin. The 0.05% of the total amount of cream contained in the multi-dose tube is a corticosteroid, clobetasol.
* 'LOSARTAN ID ALM*28CPR 100+25MG', which includes 28 oral tablets of an antihypertensive medication. Each tablet contains 100 g of losartan (substance 1) and 25 mg of idrochlorotiazide (substance 2).

A medicinal product package may contain, for instance, a defined number of tablets or capsules, or it may correspond to a solution of a defined concentration of one or more active substances, for instance a bottle of syrup with a defined volume. A medicinal product package may contain one or more vials of a defined volume of an injectable solution, one multi-dose container of eye drops or even a defined number of single-dose eye drop containers...

_The ISO standard corresponding to the ‘’medicinal_product_id’’ of the ConcePTION CDM is the [«Medicinal Product Package Identifier»]( https://www.iso.org/obp/ui/en/#iso:std:iso:11615:ed-2:v1:en)._

## Drug utilization record

A record that stores information on a prescription, dispensing, or administration event of a specific drug. The record might contain of one or more packages of the same medicinal products. 

See examples below:
A patient receives on day X a prescription of two packages of paracetamol 1g of 32 tablets along with a bottle of acetylcysteine syrup 2% in 100ml. This event would trigger the creation of two distinct DURs: 

* DUR(1):  two packages of paracetamol 1g, 32 tablets 

* DUR(2): one bottle of 100ml acetylcysteine syrup, 2% 

Depending on the intrinsic characteristics of each DUR, different types of information might be available/recorded about the prescribed/dispensed/administered medicinal product. 

## Unit of presentation

Units of presentations are qualitative terms identifying the countable entity in which the strength(s) of the medicinal product is presented and described.
_The definitions of «unit of presentation» used in the ConcePTION CDM is in line with the corresponding ISO standard «Unit of presentation»([ISO 11239:2023](https://www.iso.org/obp/ui/en/#iso:std:iso:11239:ed-2:v1:en:term:3.1.4))._

See examples below:
1. 'TENORMIN® (atenolol) 50 tablets  50 MG', unit of presentation: tablet. 

2. 'LUMIGAN® (bimatoprost) eye drops 30 single-dose containers 0,4ML 0,3MG/ML', unit of presentation: single-dose container 

3. DICLOREUM® (diclofenac) 30g cream tube, unit of presentation: tube 

## Pharmaceutical product

Qualitative and quantitative composition of a [medicinal product ](https://www.iso.org/obp/ui/en/#iso:std:iso:11239:ed-2:v1:en:term:3.1.18)in the [pharmaceutical dose form](https://www.iso.org/obp/ui/en/#iso:std:iso:11239:ed-2:v1:en:term:3.1.21) approved for administration in line with the regulated product information. See examples below:

1. 'TENORMIN® (atenolol) 50 tablets  50 MG', pharmaceutical product: (atenolol) tablets  50 MG' 

2. 'LUMIGAN® (bimatoprost) eye drops 30 single-dose containers 0,4ML 0,3MG/ML', pharmaceutical product: (bimatoprost) eye drops 0,3MG/ML' 

3. DICLOREUM® (diclofenac) 30g cream tube, 1%, pharmaceutical product: (diclofenac) cream, 1%  


## Active substance

Any substance or mixture of substances contained in a medicinal product that exerts the intended pharmacological, immunological or metabolic action with a view to restoring, correcting or modifying physiological functions or to make a medical diagnosis. 

The quantity of active substance contained in one unit of presentation of a medicnal prooduct may be stored in the data in two different manners

* as a direct measurement (e.g. tablet containing 10mg ramipril, suppository containing 500mg of acetaminophen);

* as a fraction/ratio of the the pharmaceutical product, that is:

   * either the mass/volume of active substance as a fraction of the mass/volume of the pharmaceutical product in one unit of presentation (e.g., 30g of cream containg 0,05% of active principle, that is, 1.5mg of active principle), or

   * as a concentration, i.e. the ratio between the mass of active substance and the volume of the pharmaceutical dose form in one unit of presentation (e.g., a contained of 5ml of eye drops, with concentration of 2.5mg/ml).

## Daily Dose (DD) 

It is the prescribed or assumed dose of a medicinal product  taken daily. It can be measured either as the number of units of presentation, amount of active substance or amount of pharmaceutical product. 

See examples below:
1. number of units of presentation: e.g., DD=1 tablet of atorvastatin. 

2. amount of active substance: e.g., DD=150 mg of metoprolol. 

3. amount of pharmaceutical product: e.g., DD=10 ml of syrup. 

## Fixed duration

It  can be assumed by the investigator based on the expected prescribing behaviours and/or dispensing or even reimbursement recommendations/restrictions, e.g.:  

* Dispensing of isotretinoin cannot exceed 30 days of duration in women of childbearing age. 

* Prescription/dispensing of an antibiotic treatment for a defined number of days, irrespective of the strength. 

* It may also be available in the data as prescribed treatment duration or days supplied.  