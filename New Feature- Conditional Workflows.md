Pneumatic's premium plans support the conditional inclusion of tasks in workflows.

For example, if we have a workflow template for buying an item whose kick-off form includes information about whether it is a high or low priority purchase, we can make some tasks in the workflow optional like so:

The condition added to the Save Recept in Google Drive task in the manner shown above will exclude this task from the workflow for low priority purchases. (the task will be skipped).

Alternatively, tasks can get added to the workflow if some conditions are met.  
In our example, we can require that receipts for high-priority purchases be printed out.

The task defined as shown above (with the condition that kick-off form: Priority equals urgent) will only be included in the Purchase Item workflow for high-priority (urgent) purchases.

So the basic idea of conditional workflows is that you can define branching workflow templates in which some tasks will get included in or excluded from the actual workflow dynamically, depending on whether or not specific conditions defined for those tasks are met.