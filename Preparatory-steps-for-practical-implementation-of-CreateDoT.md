## Preparatory steps

Before implementing the CreateDoT function, a few preparatory steps are necessary. A workflow describing the preparatory steps required before running the CreateDoT function are described in the diagram below: 

1. the active substance(s) related to the exposures of interest should be defined (e.g., a list of ATC or RX norm codes or active substance names); 

2. the selected active substance(s) should be mapped to the identifiers of the corresponding medicinal product packages or pharmaceutical products as stored in the reference dictionary. Such dictionaries are generally national (e.g., British National Formulary in the United Kingdom, the Dutch Z-index, among others) [31,32], although international initiatives are ongoing [33]. This step is optional as some data sources or project strategies do not require this (e.g. in case a fixed-duration is assigned to each DUR containing the active substance of interest); 

3. the resulting list of medicinal products identifiers should be linked to those recorded in the data instance of the study to retrieve the DURs of interest corresponding to the exposure drug identifiers’ codelist; 

4. the variables of the DURs should be mapped to the universal concepts described in the RDD calculation approaches; 

5. Finally, input parameters should be defined by the investigator, i.e. the calculation approach to be used with corresponding assumptions (e.g. DD value and unit, DUR duration or package duration) based on the study-specific scenario and corresponding context information (indication of use, recommended DD, recommended dosing schedule, dose strengths and package size available, expected treatment pattern, medicinal product package descriptors available in the dataset). Notably, the decisions of the investigator on the value of the input parameters can be taken considering different level of granularity of DoT calculation (see Table 3): 

> > I) active substance level, in this case the same assumptions and/or calculation approach are applied to any DUR containing the active substance of interest, (e.g., the WHO DDD of amlodipine corresponding to a DD of 5 mg [14] could be used to apply the calculation approach “active substance per day” to any DUR with oral amlodipine-containing medicine products; another example would be assuming a fixed duration of 15 days to any triptan containing DUR);  

> > II) at medicinal product package level, if assumptions and/or calculation approaches are defined according to the characteristics of each medicinal product package containing the active substance of interest, e.g., assume “DD=50 mg” to apply the calculation approach “active substance per day” to any medicinal product package of “TENORMIN® Atenolol 30 tablets of 50 mg” [26]; assume a “DD=5ml” to apply the calculation approach “amount of pharmaceutical product” to any medicinal product package of “TENORMIN® Atenolol 0.5 mg/ml injectable solution” [26]; assume “DD=1 tablet” to apply the calculation approach “unit of presentation per day” to any medicinal product package of “BLOKIUM-DIU® Atenolol/Chlortalidone 28 tablets of 100 mg/25 mg” [26];  

> > III) at DUR level, if assumptions and/or calculation approaches are defined according to the information contained in each DUR of interest, e.g., since PDD is often available in prescription data, for each DUR with amlodipine-containing medicine the relevant PDD can be used to apply the calculation approach corresponding to the unit of measure of the relevant PDD, where DD=PDD.


**Diagram.** Workflow for the practical implementation of the CreateDoT function
<img width="909" height="748" alt="image" src="https://github.com/user-attachments/assets/407f775b-c32b-43f6-a958-7ab1e50a3f96" />
_ATC: Anatomical Therapeutic Chemical; DoT: Days of Treatment; DUR: Drug Utilisation Record; RDD: researcher-defined duration_

## Level of granularity of assumption for DoT calculation

<img width="671" height="707" alt="image" src="https://github.com/user-attachments/assets/545879f7-8f04-4e48-aa61-8b731d1acb5f" />

_DD: daily dose; DDD: defined daily dose; DUR: drug utilisation record; PDD: prescribed daily dose; WHO: World Health Organisation_