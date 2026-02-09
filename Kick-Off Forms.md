A workflow template is to workflows what a cookie-cutter is to cookies.

And the main cookie-cutter component in Pneumatic workflow templates is the Kick-Off form.

Essentially what the kick-off form allows you to do is to ask the user for inputs for the new workflow every time they start one from the template, as opposed to simply specifying as much information as possible in the template itself as we've done so far.

In the description, we can briefly describe what our workflow template is all about.

However, the true power of kick-off forms lies in the fields that you can add to them.

Let's add three fields to our kick-off form:

A user-field called Task Assignee, a small text field called What to Buy and a large text field called Reason for the purchase:

Fields can be moved up and down and made required or optional:  
​

  
As you remember, before all the tasks were assigned to me (us) by default, but now that we've got the user field in the kick-off form we can specify in the tasks below that they're going to be assigned dynamically to whoever is picked in the Kick-Off Form's Task Assignee field:

By the same token, any other field we've got in the kick-off form can be used in the tasks:

Instead of saying "buy something" in the first task, we can say "buy what-to-buy":  
​

In the description we can go and include the reason for the purchase from the kick-off form:

Now if we enable the new template with the new kick-off form and then go and launch a new workflow from this template, Pneumatic will ask us to fill out all the fields that we've added to the Kick-Off form:  
​

And lo and behold now if we go into our tasks and see what we've got there:

It's all the information from the kick-off form and yes the task's again been assigned to me but this time around it's been assigned dynamically, not because I entered myself as the "task performer" in the template but because I entered myself as the task assignee in the kick-off form, I could have entered someone else there, but this particular task is just too sensitive to trust it to someone else...  
  
  
​

So now we've got a template that gives us structure but leaves it up to us to provide information that is specific to whatever process we can start from it.

The next step is to learn how to pass information from one task to the next via [output fields](https://support.pneumatic.app/knowledge/articles/1500006195961/en-us?brand_id=360004667714)