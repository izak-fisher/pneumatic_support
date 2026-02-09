In Pneumatic, new workflows are created from workflow templates, and workflow templates are created by the user.  
A workflow template describes a type of workflow.  
The simplest possible type of workflow is a one-step process.  
Let's start by creating such a one-step process.

## Creating the Minimal Viable Template

  
The first thing you see in Pneumatic once you log in is the dashboard:  
​

![mceclip0.png](images/5249980-so7ukr0e5.png)

There is quite a bit of information here, what we're interested in now is the New Template button at the top of the page on the left.  
​

![mceclip1.png](images/5249980-er4wglrg8.png)

When you click on it, a new template panel slides in from the right like so:

![mceclip2.png](images/5249980-9cptu9ft2.png)

This allows you to create a new template by editing a template from the existing template library, but at this stage, we're keeping it real simple, so we're just going to click on New Template at the top.

Let's create a very simple one-step process to remind ourselves to do something:

![mceclip4.png](images/5249980-y3n7uokqw.png)

In the new template dialog, we're going to enter only the very basic information to create a minimal viable template. As you can see in the figure above, I'm the template owner and I'm the assigned performer of the only task the template is comprised of.  
In Pneumatic, templates get saved automatically as you edit them. In order to be able to create workflows from this template, we need to "enable it", by pulling the Enable Template slider on the left from left to right.

![mceclip5.png](images/5249980-wtzjm4al0.png)

So now if we click on the Templates icon on our navbar on the left, we'll see our Reminder template in our templates library:

![mceclip6.png](images/5249980-ctwg0vk3j.png)

## Running a workflow from your template

Now we've got a template we can run a workflow based on it by clicking on the Run workflow button:  
​

![mceclip7.png](images/5249980-1asocm195.png)

The new workflow dialog will open:  
​

![mceclip8.png](images/5249980-tf8m0t8ao.png)

Here you can enter the unique name for your workflow and then run it by clicking on Run Now.

Now if we navigate to My Tasks we will see this task in there:  
​

![mceclip9.png](images/5249980-x4q1h7e53.png)

Now I see this task in my task because I assigned it to myself, if I had assigned it to someone else, they would see it in their tasks.

I can now enter the task and add comments to it:

![mceclip10.png](images/5249980-rovfyg36j.png)

At this stage, my dashboard will also show me that I have one Reminder task running.

Once I click on completed, the status of the task changes to "completed", and in this case, since this process only has one task, the entire process completes as well.

The dashboard will now show it as completed:  
​

![mceclip11.png](images/5249980-5971cz215.png)

And in the "My Tasks" section it can now be found among the completed tasks:

![mceclip12.png](images/5249980-d89gbdw21.png)

where you can open it and see the log of your completed workflow:  
​

![mceclip13.png](images/5249980-zdvzzaf6d.png)

Another thing you can do to a completed workflow is to roll it back to any of the previous steps, in our case right now, we've only got one step:  
​

![mceclip14.png](images/5249980-8es03p8ph.png)

This will re-activate the process. Our single task will go back into the list of our active tasks and we're going to need to complete it again:

![mceclip15.png](images/5249980-07nwr5ql2.png)

## Expanding our template

Pneumatic allows you to edit and expand existing templates. It may sound like no big deal, but get this: when you edit and re-enable a template all the running workflows based on that template get updated to the new template automatically.

Let's launch another reminder for ourselves:  
​

![mceclip16.png](images/5249980-51f90fmtg.png)

Now let's go back into our Template and add more steps to it so we'll have a proper workflow as opposed to just a single task.

Let's generalize our process.  
Clearly, we need to buy supplies on a more or less regular basis. So what would the process of getting supplies normally entail?

First, we probably need to find out what we need to buy.

Then, we need to buy it

Then, it's probably a good idea to file the receipt(s)

And last but not least, we might want to record the transaction - let's assume we have a google sheet where we keep track of our expenses.

What would a process like that look like in Pneumatic?

Let's go back to our Reminder template, change its name to Procurement and add some steps to it.  
​

![mceclip17.png](images/5249980-a1if3zsjq.png)

Notice how I just added all the new steps after our original task, whose name I changed to "Buy the item(s)", I can now just click on the three-dots button to the right of the name of my task and move what is supposed to be the first step in our workflow up to be the first task in our chain of tasks.  
​

![mceclip18.png](images/5249980-35s4lurpi.png)

Now it seems like everything is right with the world.  
Let's try and enable our new and improved Template and see what happens to our running task:

![mceclip19.png](images/5249980-osjc812h6.png)

We have the same task but it now has the Return button on its form.  
That button is there because this task is now the second step in our workflow. And we never really completed the first step.  
Going back one step does not change the name of the workflow but it does allow us to complete the initial step now:  
​

![mceclip20.png](images/5249980-o3wr9bl6e.png)

Once that's completed we get the next task, which is to buy the item(s):  
​

![mceclip21.png](images/5249980-83mkpfuc0.png)

when that is completed we're told to file the receipt(s):  
​

![mceclip22.png](images/5249980-1rvp3l7pf.png)

And with the receipts filed we're now instructed to make a record of the transaction:

![mceclip23.png](images/5249980-3ibtoz5ul.png)

As you can see this is a very simple process, but it now consists of multiple steps, with each task being activated and assigned after the previous task gets completed.  
Since I am the "assigned performer" in all of the tasks, I'm the one who's going to see them in My Tasks every step of the way.

So far I've found out what needs to be bought, I purchased the item and filed the receipt but I haven't recorded the transaction yet so when I go into Workflows in Progress, the workflow is shown like so:

![mceclip24.png](images/5249980-9v93y49t8.png)

The progress bar means the workflow is three-fourths completed.  
Once I go back to my tasks and complete the Record the Transaction task, the workflow is completed:  
​

![mceclip25.png](images/5249980-iys9exww4.png)

## Structuring your Process and Adding Inputs with Kick-Off Forms

A template's kick-off form allows you to ask the user for various inputs every time a new workflow is launched from the template.

![mceclip26.png](images/5249980-1gb9tqe1p.png)

you can add small text fields, large (multi-line) text fields, radio buttons, checkboxes, dates, attachments, links, and, last but not least, users (more on them later).

When you move the mouse over to the right of a field on the kick-off form, a button with three horizontal lines appears, which allows you to move the field up and down, delete it or make it required/optional.

Now that we've added a kick-off form to our process, we're going to use it to ask the user for what they want to be bought, this means that we no longer need the step in which we find out what to buy, so we might as well delete it:  
​

![mceclip27.png](images/5249980-agj8y33p4.png)

note, though that the step we've just deleted will still be preserved in the log of completed workflows:  
​

![mceclip28.png](images/5249980-tysgey265.png)

Anyway, now after we enable our new template and launch a workflow from it, we'll be asked to supply inputs for the new workflow (the name of the item to be bought, etc, with required fields being marked with red asterisks):  
​

![mceclip30.png](images/5249980-0uss51wg7.png)

but that's not all, of course.  
The best part is that the inputs collected through the Kick-Off form can then be used as variables in the subsequent tasks in the process.  
Thus, in the first step of our updated process, instead of just saying Buy the item(s), we can click on Insert:  
​

![mceclip31.png](images/5249980-264krtlhi.png)

![mceclip32.png](images/5249980-2ex4h0hmp.png)

And say:  
  
​

![mceclip33.png](images/5249980-dma35lfl1.png)

where the field in the curly braces will refer to whatever is entered in the Specify-What-Needs-to-Be-Bought field in the kick-off form.

The same variable can be inserted in the description:  
​

![mceclip34.png](images/5249980-s1d2k2a3l.png)

![mceclip35.png](images/5249980-acp5rqq1k.png)

Note how the system lets you pick a variable to insert

![mceclip36.png](images/5249980-2x5mmp58b.png)

Several variables can be added in this manner:  
​

![mceclip37.png](images/5249980-ce6p7gitc.png)

Let's run a new process now:  
​

![mceclip38.png](images/5249980-xto01mjao.png)

Now if I click Run Now and go to My Tasks I will find this task there:

![mceclip39.png](images/5249980-0l1rwiii9.png)

## Passing the Buck via Output Field

Output fields essentially offer the same functionality as the kick-off form at the end of each task in the workflow.

For example, in our procurement process, after we purchased something, we need to pass the receipt on to the next step where it needs to be filed.

![mceclip40.png](images/5249980-qvvl8dz2x.png)

So we add a file-attachment output field to the buy-item task and make it required.  
This means, this task now can only be completed if a file has been attached to it.

And in the text task, we specify which receipt we want to be filed by adding this field to the description:

![mceclip42.png](images/5249980-2bilm20a6.png)

now if we enable the upgraded Template and go back to our Buy Analgesics task from above, it will now have a required field where wé're supposed to upload a scanned copy of the receipt:  
​

![mceclip43.png](images/5249980-y45h3j2a9.png)

Let's go ahead, upload a file and complete the task.

And lo and behold, we've now got the File the Recept task with a link to the file we just uploaded:  
​

![mceclip44.png](images/5249980-7a889qg3r.png)

## Users and User Fields

Now Pneumatic is a multi-user system.  
It supports team collaboration.  
One thing you can do with users is to add them to the list of the owners of your template like so:  
​

![mceclip45.png](images/5249980-lx229am5k.png)

Template owners can run workflows from this template.  
Another thing you can do with users is you can assign them to different tasks in your workflow template:  
​

![mceclip46.png](images/5249980-ijoe746sv.png)

One task can be assigned to one or more users. If a task has more than one assignee, you can choose to require that the task be completed by all before the process proceeds to the next stage.  
The way users are assigned to a task in the figure above is what might be termed "static assignment".  
This means that every time this workflow is launched from this template, this task will have these two specific users assigned to it.

However, Pneumatic also gives you the option to assign users to tasks dynamically by utilizing user fields in kick-off forms and in output fields.

When you create a new template, every new task you add to it gets assigned to you by default.  
However, we can go ahead and just delete all the assignees in all of our tasks like so:  
​

![mceclip47.png](images/5249980-4gwutemd9.png)

Instead, we can just add a new user field to our kick-off form, let's called it "stakeholder":  
​

![mceclip48.png](images/5249980-hkfotp7fv.png)

I've moved it up to the top of the list of kick-off form fields.  
Let's also make sure it's a required field:  
​

![mceclip49.png](images/5249980-n8zrm1gkp.png)

Now if we go down and try to "assign performer" to any of our tasks we will see the dropdown list now contains the stakeholder:  
​

![mceclip50.png](images/5249980-mr9g16yym.png)

(note that the default option is to assign the task to the workflow starter, so even if we don't specify any assignees for our tasks in the template they will still get assigned to whoever started the workflow)

Let's go ahead and assign our second task to the stakeholder as well and then add two output fields to it. One for the price (a small text field) and one for the Records Keeper:  
  
​

These fields will now be available in our next task:  
​

![mceclip51.png](images/5249980-v5rqhrbkg.png)

So we can specify the total price that must be recorded for the transaction and that gets passed on from the previous step

And we can then assign this last task to the Records Keeper that we require should be specified in the previous step:  
​

![mceclip52.png](images/5249980-7ecozprtv.png)

So if we now enable our workflow - and remember, we currently have one running workflow based on this template and we're on step two in it - and go back to our tasks, here's what we'll find there:  
​

![mceclip53.png](images/5249980-idk53ralp.png)

I need to file the receipt, but now I also have to specify the total price and choose a records keeper to pass this information on to so they can make a record of the transaction in the next step.  
So I'll just select myself as the records keeper and enter $50 for the total price of the medications I bought:  
​

![mceclip55.png](images/5249980-9e6z4zy26.png)

so I now get the task of recording the transaction with the total price of $50:  
​

![mceclip56.png](images/5249980-ii444q4r3.png)

# Adding more flexibility with conditional workflows

Suppose now that in our company some purchases require approval by management and if no management approval is forthcoming then, well, nothing gets purchased.

How would we go about adding this functionality to our Procurement workflow?

The first step would be to add another step: management approval to our process:

![mceclip0.png](images/5249980-zgzh1xoey.png)

However, we don't need this step for all purchases, only for those that require management approval.  
  
​

So the first instinct about what to do is to go into the kick-off form and add a checkbox field that tells us whether the purchase requires management approval. We can add a check-box field that will ask whoever starts a procurement workflow whether or not management approval is needed:

![mceclip1.png](images/5249980-klhtner9n.png)

Now make sure it is not a required field because you want to be able to not check it if you fail to get approval.

Now is where conditions come into play.  
We only want our second step, get management approval, to execute if management approval is needed, so we need to add a condition to it:

![mceclip2.png](images/5249980-6c1lsi6ax.png)

In this condition, we get the value from the management approval field in the kick-off form and check whether or not it is equal to "approval needed" (whether or not the checkbox is selected), and if it doesn't we just skip the whole task.

The way our workflow is shaping up now we're going to need conditions for the remaining two tasks as well:

![mceclip3.png](images/5249980-h94p2ttlg.png)

For our second task, which is to buy the item(s), we have two conditions: if management approval is needed for the purchase (we get this information from the kickoff form) and if no approval was given (this we get from the output field of the previous field), then we just end the workflow.  
  
Suppose now my monitor broke and I need to buy a new one, it's a relatively purchase for a small company like ours so management approval is needed, so here is the kick-off form  
​

![mceclip4.png](images/5249980-fxplfuakn.png)

When I run the workflow now, the first tasks I get is the Get Management Approval task:  
If I check Approved  
​

![mceclip5.png](images/5249980-a8j2xyizj.png)

I'm given the next task, which is to buy the monitor:  
Then I can just click through the rest of the steps as before, nothing changes.  
Suppose I now go and start a new process, this time I want to buy a new transmission box for the company van:  
​

![mceclip6.png](images/5249980-7555a5i0d.png)

Again this is a major purchase and management approval is needed.  
However, suppose this time, management don't give approval.  
  
​

![mceclip7.png](images/5249980-j0auns69o.png)

So I complete the task without checking the approved box

The process now just ends, I get assigned no new tasks.

Conditions also let us skip specific tasks.  
For example, in our procurement process, we can make the scan of the receipt output field of the Buy the Item spet optional, and then we can check whether a scan of the receipt has been provided and skip the File the Receipt step if it hasn't:  
​

![mceclip8.png](images/5249980-arz0azebo.png)

Suppose I decide to task myself with buying cookies for the office kitchenette now:  
​

![mceclip9.png](images/5249980-mxo8e3h4p.png)

I choose not to ask management for approval on this one, I'm still dealing with the trauma of having my previous purchase idea shot down.  
So I just go ahead and complete the task and don't upload a scan of the receipt:  
​

![mceclip10.png](images/5249980-9tqblb8y3.png)

So the next task I get from this workflow is the Record the Transaction task:  
​

![mceclip11.png](images/5249980-58zzthr5f.png)

The File the Receipt task gets skipped because no receipt was provided.  
Note also how this task gets assigned to me as the Work Flow starter as no Records Keeper was provided in the previous step (it was skipped).

Conditions are a premium feature available only in our premium plans, they're really worth it, though as they can add tremendous flexibility to your workflows. They essentially allow you to build branching workflows so that instead of having several different templates for workflows that only vary in whether or not they include or exclude some tasks, you can have one template that includes or excludes tasks dynamically depending on what happens in your workflow.