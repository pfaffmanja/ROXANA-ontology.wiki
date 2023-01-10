Welcome to the ROXANA-ontology wiki!

The colours (purple and ocher) correspond to the colour scheme in the Protégé ontology editor:
  - ocher rectangles = classes
  - purple rectangles = instances.

# Structure of ROXANA
## classes
- grey rectangles represent the existing structures in the BFO
- rectangles in ocher show the ROXANA-specific extensions
<img width="1373" alt="StructureROXANA" src="https://user-images.githubusercontent.com/83443958/206461425-7b73a487-de33-438d-8c9d-fae4ea1379b1.PNG">

### categorization of human actions
A unique feature of the Roxana ontology is the possibility of differentiating expert-bound activities in production. For this purpose, different manual work steps were examined and categorized as follows (in alphabetical order): 

> access, attach, check, close, compare, connect, control, disconnect, enter, fill, lock, measure, move, open, push, remove, set, start, turn off, turn on, unlock, upload, wait

These were modelled as classes. The concrete use case is the commissioning of machines after assembly and before completion to the customer. The classes were modelled accordingly as subclasses of `rox:ActOfCommissioning`. 

### summary of work steps
The agents in production carry out the work steps in a more or less structured manner. Depending on the complexity, several sub-goals (`rox:SubPlan`) can pay off on an overall goal (`rox:GeneralPlan`). In manufacturing, this subdivision is usually due to the machine components or parts, such as "commissioning of the control system" and "commissioning of the safety doors".

### representation of machine components
Machine components represent material entities. The [CCO](https://github.com/pfaffmanja/ROXANA-ontology/wiki/Home/_edit#abbreviations-and-prefixes) represents them as a subclass of [bfo](https://github.com/pfaffmanja/ROXANA-ontology/wiki/Home/_edit#abbreviations-and-prefixes):Object. One of the 12 [CCO](https://github.com/pfaffmanja/ROXANA-ontology/wiki/Home/_edit#abbreviations-and-prefixes) mid-level ontologies is Artifact Ontology. The documentation states: 
> "The Artifact Ontology represents artifacts, their designed qualities and functions, and the specifications that provide models for artifact production or modification. It contains terms representing general types of artifacts including: COMMUNICATION INSTRUMENT, FACILITY, VEHICLE, and WEAPON, and subclasses of each." 

This inevitably leads to the fact that classes are added by the direct import, which is not relevant to the consideration context. In this example, WEAPON is not suitable for modelling for the commissioning of production machines. Instead, there is a lack of machine-specific artifacts, such as CLAMP or CONTACTOR. In the spirit of modularity (as proposed in the CCO documentation), the ROXANA Ontology includes the domain-specific extension of the structures in the Artifact Ontology, but in a compressed and specified form. 
This means that concepts which are not related to production have been removed. At the same time, subclasses specified individual classes, such as `Clamp   rdfs:subClassOf   cco:ElectronicComponent`. 

In the current version 1, the modified _Artifact Ontology_ is a direct part of the _ROXANA ontology_. In the spirit of modularity, there will be a separation in a later version, so it is possible to consider the _ArtifactRox Ontology_ separately. 


### definition of machine variables

A variable is an information content entity representing a changeable value, vector, matrix or function within a mathematical expression.
In the production context, variables play an existential role. Typical examples are production parameters, component parameters (and associated component properties) and process data. Therefore, in ROXANA, the concept "variable" was introduced and is defined as follows: 
> "A variable is an information content entity representing a changeable value, vector, matrix or function within a mathematical expression."

In ROXANA, the following variables have been defined based on the reference examples: 
>`Speed`, `Pressure`, `Current`, `Temperature`, `Revolution`, `Repetition`, `Angle` and `Time`. 
This does not represent a complete enumeration. Therefore, specific variables of the observation need to be added individually. At the same time, participation is requested (see here). In perspective, it is conceivable to categorize (similar to the _Measurement CCO_) with a corresponding number of variables. 

### differentiation of agents in the manufacturing 
In the BFO, the class `bfo:role` is defined. The CCO specifies this concept by `cco:OccupationRole`. The ROXANA ontology also creates a further concretization for the functions relevant to production. The following roles are defined: 
>`Accounting`, `Chief Execution Officer`, `Commissioning Engineer`, `Computer Scientist`, `Electrical Assembler`, `End Costumer`, `Logistic`, `Mechanical Assembler`, `Mechanical Engineer`, `Project Manager`, `Purchaser`, `Researcher`, and `Technical Documentor`.

## object properties
The following will show the ROXANA relations and how they fit into the taxonomy of BFO, RO, and CCO:
>  - bfo:BFO_0000051 (rdfs:label   "has part"@en)
>       - cco:has_process_part
>           - rox:has_stasis_part
>  - ro:RO_00000_57 (rdfs:label   "has participant"@en)
>       - rox:is_stasis_of
>  - cco:is_about
>       - cco:designates
>           - rox:value_of
>       - cco:prescribes
>           - rox:work_instruction_in
>           - rox:is_part_of_plan
>  - cco:is_cause_of
>       - rox:change_stasis
>  - cco:is_subject_of
>       - cco:designated_by
>           - rox:has_value
>       - cco:prescribed_by
>           - rox:uses_work_instruction
>  - bfo:BFO_0000050 (rdfs:label   "part of"@en)
>       - cco:is_part_of_process
>           - rox:machine_error_is_part_of
>           - rox:stasis_is_part_of
>  - ro:RO_00000_56 (rdfs:label   "participates in"@en)
>       - rox:has_stasis

## datatype properties
The manufacture of products is usually project-specific. There is also an increasing trend towards lot size one production. The introduction of the relation `has_project_number` therefore seemed logical. There are no further datatype properties in version one. May more relations will be added in other releases. 

# How to use it?

The following are some references to help with modelling and usage.

## process sequence, including instructions for action
- process sequence `:CL3.18_52106     cco:process_precedes     :CL3.19_52106`
   - 52106 as the project number
   - CL3.18 and CL3.19 as the naming for processes
- act instruction`:ActPrescriptiveLabel_CL3.18_v0     rox:work_instruction_in     :CL3.18_52106`
<img width="1280" alt="Processes" src="https://user-images.githubusercontent.com/83443958/206462490-bff84689-f2bc-49b1-b58d-498e84dea52d.PNG">

## stasis as components of process steps 
- machine `T3i_52106` and `T3i_58012`
  - 52106 and 58012 referring to different projects of the same mache T3i
- machine component:
  - as a part of the machine `:T3i_52106    cco:has_part   :InletValveE94-YA10.4` 
  - can have 2 stasis (in this example) `:InletValveE94-YA10.4Open` and `:InletValveE94-YA10.4Closed`
- stasis of machine components as a necessary condition for the execution of a process step `:CL3.18_52106   :has_stasis_part   :InletValveE94-YA10.4Open`
<img width="982" alt="StasisProcess_inclComponentMachine" src="https://user-images.githubusercontent.com/83443958/210245230-43babd4b-68d0-4f91-a252-56930067964a.PNG">

## stasis and units
-  specification of states by variables `:ClampD02-X1:6Connected   rox:has_value    :VariableVoltage24`
   - stasis `:ClampD02-X1:6Connected` of machine component `:ClampD02-X1:6`
   - variable `:VariableVoltage24` as a recurring variable of similar machine components (here "Clamp")
<img width="508" alt="Einheiten" src="https://user-images.githubusercontent.com/83443958/210245765-1f4f790b-9aa0-4504-9459-e4e2b5bbf0ac.PNG">

## planned vs actual process
- due to the individuality or complexity of expert-bound processes, actual process sequences can deviate from the original plan
- the [Common Core Ontologies](https://github.com/CommonCoreOntology/CommonCoreOntologies) provides the "Model Relation Ontology" to represent yet not existing or may never existing concepts
- as so, there exists a ROXANA extension of the "Modal Relation Ontology" (marked in the figure by the prefix `modal_rox`)
- in illustrated example, `:ContactorM01-K2Pulled` is part of the planned as well as of the actual process in project 52106, but the stasis of `:ContactorM01-K1` differs: `:ContactorM01-K1Pulled` vs `:ContactorM01-K1NotPulled`
- also, the variable is different than initially planned: `VariableDegree45` vs `VariableDegree15`
<img width="1204" alt="PlannedVsRealProcessStasis" src="https://user-images.githubusercontent.com/83443958/210252062-28c2e986-21cb-422e-b47f-c72869c33122.PNG">


# Transfer and individual adaptation to other expert-based processes
Will be added shortly.

# Abbreviations and Prefixes

| Abbreviation  | Meaning                          |
| ------------- | -------------------------------- |
| BFO           | Basic Formal Ontology            |
| CCO           | Common Core Ontologies           |
| IOF           | Industrial Ontology Foundy       |
| RO            | Relation Ontology                |

| Prefix | IRI                                                                    |
| ------ | ---------------------------------------------------------------------- |
| rdf    | <http://www.w3.org/1999/02/22-rdf-syntax-ns#>                          |
| owl    | <http://www.w3.org/2002/07/owl#>                                       |
| rdfs   | <http://www.w3.org/2000/01/rdf-schema#>                                |
| xsd    | <http://www.w3.org/2001/XMLSchema#>                                    |
| bfo    | <http://purl.obolibrary.org/obo/>                                      |
| cco    | <http://www.ontologyrepository.com/CommonCoreOntologies/>              |
| rox    | <http://linkedfactory.org/vocab/roxana/>                               |
| :      | <http://linkedfactory.org/vocab/roxana/example>                        |
