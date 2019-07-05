 


login -prepare data 

lookup data - loaded for first time


Templates - main table 
Template id- Which type of document should be generated
prod type,Policy type,State, Event name 

24 states 
AAA_SS - prod type
AAA_CSA- - prod type

Select , Choice - policy type


Declaration form -are state specific
Common forms -are applicable for all states

for ca, seperate entry - if they change the pub in future

Form:
Policy form 
Billing form 

REnewal form 
lapse notice

Xstream team gives configurations


Transaction code:
based on transaction code, we give printing

Based on 
Event name = Policy issue,
template id,
we get transaction code

If Event name = all, If dme form =statndalone,
then transaction code= DME

If Event name =policy issue , if any one declaration form
then transaction code= new business


If Eventnmae = policy issue, no declaration forms given/any other form s given
then default transaction code=miscellaneous

For central print, we create pac file 

Based on transaction code , we give print file


Request category,
Adhoc
Batch

xpath - dynamic read value 


3cm - team 

File name generation:
IMB generation

AVS validation



