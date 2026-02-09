Now, one important feature that workflows will often have is that some information will be passed from one step to the next. in Pneumatic this is achieved via output fields. Every task in our template can have multiple output fields, which are added pretty much in the same manner as fields are added to the kick-off form.  
​

You can add the same types of fields as output fields for a task as you can add to the kick-off form.

After we buy something in our process, we need to save the receipt, which means that we probably need to provide a scan of the receipt for the next step, let's add that field, that will be an attachment field:  
​

In addition, what if we may need to have somebody else to save the receipt, let's add a user output field as the next task's assignee:

Now if we go to the next task, we can use these fields there:  
We can assign the task to Next Task Assignee from the previous step:  
​

And in the description we can inform whoever the task gets assigned to where they can find the scan of the receipt to save:  
  
​

Let's add to the Save the Receipt task a user field called Book Keeper and then use it as the person the last task in the workflow gets assigned to:  
​

Another piece of information our Book Keeper is probably going to need is where to find the receipt to look up the purchase amount, so let's add that as an output field to the previous task:  
​

And then we can use that in the last task:

Now if I go to my outstanding task to buy medicinal marijuana it asks me to upload a receipt and to specify who the next task is to be assigned to:  
​

I choose myself as the next task assignee seeing how sensitive this job is and click complete task.

In the next task, I'm asked to enter who the Book Keeper is and a link to the Google Drive file where I saved the receipt  
​

I'm going to be the bookkeeper on this one, because of how sensitive it is, so the last task I get assigned in this workflow is this:  
  
​

What's notable about our new version of this workflow is that all the tasks get assigned dynamically, not in the template, but via the kick-off form and the output fields, plus information gets passed from one task to the next via the output fields.

However, not all the tasks have to be completed every time you run a workflow based on your template, we can skip tasks using [conditional rules](https://support.pneumatic.app/knowledge/articles/1500007887242/en-us?brand_id=360004667714)