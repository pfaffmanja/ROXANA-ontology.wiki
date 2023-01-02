Welcome to the ROXANA-ontology wiki!

# How to use?

The following are some references to help with modelling and usage.

The colours (purple and ocher) correspond to the colour scheme in the Protege ontology editor:
  - ocher rectangles = classes
  - purple rectangles = instances.

## Process sequence, including instructions for action
- process sequence `:CL3.18_52106     cco:process_precedes     :CL3.19_52106`
   - 52106 as the project number
   - CL3.18 and CL3.19 as the naming for processes
- act instruction`:ActPrescriptiveLabel_CL3.18_v0     rox:work_instruction_in     :CL3.18_52106`
<img width="1280" alt="Processes" src="https://user-images.githubusercontent.com/83443958/206462490-bff84689-f2bc-49b1-b58d-498e84dea52d.PNG">

## Stasis as components of process steps 
- machine `T3i_52106` and `T3i_58012`
  - 52106 and 58012 referring to different projects of the same mache T3i
- machine component:
  - as a part of the machine `:T3i_52106    cco:has_part   :InletValveE94-YA10.4` 
  - can have 2 stasis (in this example) `:InletValveE94-YA10.4Open` and `:InletValveE94-YA10.4Closed`
- stasis of machine components as a necessary condition for the execution of a process step `:CL3.18_52106   :has_stasis_part   :InletValveE94-YA10.4Open`

<img width="956" alt="StasisProcess_inclComponentMachine" src="https://user-images.githubusercontent.com/83443958/210223270-ac52195e-00d3-431e-bb5f-b9a0c91f9e53.PNG">


# Structure of ROXANA
- grey rectangles represent the existing structures in the BFO. Rectangles in ocher show the ROXANA-specific extensions
<img width="1373" alt="StructureROXANA" src="https://user-images.githubusercontent.com/83443958/206461425-7b73a487-de33-438d-8c9d-fae4ea1379b1.PNG">
