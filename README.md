# fabric-finance-budget-vs-actual
## The question:
Are we on budget, where is the overspend and can the numbers be trusted?
## Architecture:
Notebook > Dataflow Gen2 > Lakehouse > SQL checks and view > semantic model > Power BI report.
## Data quality checks:
Query purpose	Result and fix
Check for possible duplicates on uniques identifier (document number)	500 duplicates found, and the fix was to remove the duplicates from the table during the Dataflow query steps
Check for entries possibly missing cost centres	256 entries were missing the cost centre, and the fix was to create an additional variable that identifies unassigned cost centre so budgent and spend can be attributed to unassigned
Check for standardisation of formatting	150 row had formatting errors, including lower-case cost centres and letter typos of O instead of 0, the fix was to trim and format the errors properly during Dataflow
Check if all supplier entries are known	150 rows across with unknown suppliers, the fix was the ones that were unkown due to formatting were fixed and the genuinely unknown ones were assigned to unassigned supplier 
Check if all cost centres have a budget	for 3 months, cost centre CC500 had no budget, these observations were kept as zero
<img width="1949" height="133" alt="image" src="https://github.com/user-attachments/assets/6c43759b-0156-45d7-953f-cd5abc617a72" />
## Key finding:
The Paintshop consumables overspend with variance as per below screeentshot:<img width="742" height="378" alt="image" src="https://github.com/user-attachments/assets/eb9d7267-d0e9-4c93-ac3f-26c9e7013f61" />
## Screenshots:
<img width="1920" height="1057" alt="Executive Summary PBI" src="https://github.com/user-attachments/assets/15b46355-b548-4a9e-84a4-ebb565298ea3" />
<img width="1904" height="1069" alt="Supplier Page" src="https://github.com/user-attachments/assets/dfe14e77-ae93-4964-ad81-7bba9bfde9f6" />
<img width="1910" height="1076" alt="Variance Analysis" src="https://github.com/user-attachments/assets/50e39ed1-6ead-4f5a-95c7-d7d584a174c8" />
<img width="1893" height="1063" alt="Data Quality Analysis" src="https://github.com/user-attachments/assets/31eb9fc7-f09e-414a-aa19-98bbbe6897e7" />
<img width="1251" height="702" alt="Model" src="https://github.com/user-attachments/assets/9e3884b9-24e4-40bc-ae5f-33443247b215" />




