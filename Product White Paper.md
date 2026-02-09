Rough outline:

**Pneumatic White Paper**

**What is Pneumatic?**

Pneumatic is a software-as-a-service cloud-based workflow management system.

**How it Works**

In Pneumatic, you create formal business process descriptions called workflow templates.

A workflow template defines the stages of a business process as tasks, assigning each task to specific team members or user variables.

Once you have created the workflow templates that describe the business processes in your organization, you can run workflows from the templates.

When you run a workflow, Pneumatic begins automatically assigning tasks to your team members based on how the workflow is defined in the underlying template.

**Workflow Templates**

A workflow template is to a workflow what a cookie-cutter is to a cookie.

Once you define a workflow template, you can run as many workflows from it as you want.

When you make changes to an existing workflow template, all the live workflows based on it get updated to the new template automatically.

Each workflow template has a name and a description.

The name is what you call the business process, and the description is the summary of what your business process is about.

In the template, you can choose to allow workflows based on it to end at any stage.

You can also add template owners.

By default, whoever creates a template becomes its owner.

Template owners can edit the template and run workflows from it.

You need to enable a template to be able to run workflows from it.

The basic elements of a workflow template are the kick-off form and the tasks. These elements define what information must be provided to run a workflow, who is responsible for the completion of every task, and what information must be passed from one task to the next.

**The Kick-Off Form**

The kick-off form lets you set up the first dialogue you see when running a workflow from the template.

When setting up the kick-off form for a template, you can describe how to fill it out.

**Kick-off Form fields**

You can also add fields to the kick-off form.

Pneumatic currently supports the following types of kick-off form fields:

*   small text(one line)
    
*   large text(multiple lines)
    
*   a dropdown list
    
*   checkbox
    
*   radio button
    
*   date
    
*   attachment
    
*   link
    
*   user fields
    

All the fields you add to a kick-off form can then be used as variables throughout the workflow template.

Among other places, you can insert them in task descriptions and task names.

User field variables can be used to dynamically assign tasks to users and user groups when a workflow is running.

All kick-off form fields can be used as variables in workflow conditions.

**Tasks**

In Pneumatic, you describe a workflow as a sequence of tasks.

Each task has a name, a description, users or user groups charged with completing it.

A task can also have a deadline (dynamic due date), one or more output fields, and one or more conditions.

You can assign a task to a specific user or user group. Alternatively, you can assign a task to a user field variable defined in a previous task or the kick-off form.

The users the task is assigned to will then be alerted when the task becomes active and will be able to complete it.

**Task output fields**

Task output fields work in the same way as kick-off form fields, except that you add them to tasks rather than the kick-off form.

The output fields you add to a task can then be used as variables in all subsequent tasks.

The use of user fields in task outputs allows you to have people responsible for completing a task choose who the next task in the workflow should go to.

**Running workflows from templates**

Once you have defined a template in Pneumatic, you can run multiple workflows from it.  
All the workflows you run from the same template will have the same steps and overall structure.

When you run a workflow, the first task immediately gets assigned to the users specified in the template as the assignees.

For the first task in a workflow, you can assign the task via the kick-off form if the template assigns the first task using the user variables in the kick-off form.

The task assignees will then see the task in their My Tasks section in Pneumatic and will be able to complete it.

You have the option to require in the template that all the assignees complete a particular task before the workflow can proceed to the next step.

The default setting is that any assignee can complete a task and move the process forward.

**Completing tasks**

When you get assigned a task it gets displayed in My Tasks.

Pneumatic may also send you a task assignment notification by email if it's configured to do so.

To complete a task you click on Complete Task.

The Complete Task button can only be clicked on if all the required output fields for the task have been filled out.

Thus, completing a task in Pneumatic is a two-step process:

You fill out all the required output fields.

You click on Complete Task.

Once a task is completed, the next task in the workflow gets assigned to the performer/performers specified for it in the template or selected in the kick-off form fields/output fields of a previous task.

**Integration**

**The Interface**

**Dashboard**

**my Tasks**

**Workflows**

**Highlights**

**Team**

**Integrations**