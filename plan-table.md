Plan (suunnitelma)   

 

Attributes 

  
## Plan / Suunnitelma
* This is the table for all plan type documents.    

## Attributes / Kentät

|English|Finnish|Explanation|
|---|---|---|
|plan_id|suunnitelma_id| The identification number of each plan in the database|
|project_id|projekti_id| The foreign key that joins each plan to a certain project|
|main_no|päänumero| The main number of each plan|
|sub_no|alanumero| The subnumber of a plan. Coding that tells the type of the plan. (Road/green/traffic sign etc.)|
|version|versio| The version of the plan (A,B,C,D etc.)|
|created_at|luotu| The time when the row was created to the database|
|created_by|luoja| Who created the row|
|updated_at|päivitetty| The time when the row was updated|
|updated_by|päivittäjä| Who updated the row|