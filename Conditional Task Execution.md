Last but not least, workflow templates in Pneumatic can include conditional logic where some tasks can get skipped based on whether or not certain conditions are met. (Note this is a Premium feature).

In our example, our workflow can have three steps or two or one, depending on whether we want to record the transaction and save the receipt (maybe there is no receipt).  
One way we can do that is by letting whoever is charged with the very first task in the workflow decide what should be done next if anything.  
We could add a checkbox field with two checkboxes to the output of the first task like so:  
​

Then we can make the execution of the subsequent tasks conditional on the value of these checkboxes:

Then in the next task we can add the rule that if the Save the Receipt checkbox is not selected, the task must be skipped:  
​

And the same kind of rule can then be added to the last task: if the record the transaction checkbox is not selected, we skip the task (end the workflow):

Now my first task has the new checkboxes, allowing me to choose what to do next, if anything:  
​

Suppose I want to record the transaction but I don't want to save the receipt, so I just click the record the transaction checkbox and click complete.

Now the next task I get is "record the transaction":  
​

The Save the Receipt task got skipped.

The workflow is now completed:  
​