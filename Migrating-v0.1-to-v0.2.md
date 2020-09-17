There are some back-end changes required in order to transition from v0.1 to v0.2 of the front-end database. First, create a copy of the current back-end as a backup. Then, open the back-end database (you may need to enter a password) then follow the steps below:

1. Rename the table 'Benefits' to 'Benefits Types'
2. Copy and paste the 'Outcomes' table, and call it 'Benefits'
3. Open the new 'Benefits' table in Design View. Click on the field 'Outcome' and rename it to 'Benefit'.
4. At the bottom of the screen, there are two tabs called 'General' and 'Lookup'. Click 'Lookup'.
5. In the 'Row Source' row, paste the following: `SELECT [Benefits Types].[Benefit Type] FROM [Benefits Types] ORDER BY [Benefit Type];`. Make sure you overwrite the existing content completely. 
6. In the 'Service Users' table, create two new fields using the 'Click to Add' button on the far right of the table. They should be 'Short Text' fields, with names 'Care Coordinator' and 'Care Coordinator Contact Number'. 
7. Delete the fields in the 'Service Users' table relating to Benefits: 'Benefits', 'Benefits type' and 'Benefits review date'.
8. Save the back-end.

You will need to follow the instructions [here](https://github.com/bamiesking/st-margaret/wiki/Removing-linked-tables) to remove and [here](https://github.com/bamiesking/st-margaret/wiki/Getting-started) to relink the linked tables. 

Once you have verified that all features are working correctly, you can delete the backup. 