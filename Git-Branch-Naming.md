If the branch is only an implementation of a design or idea task with no new code it should be formatted as such:
#i/`<hacknPlan task nr>`-`<hacknPlan_task_name>`

Alternatively, it could look like this if there is no task number:
#i/`<branch_description>`

If the branch is only meant for maintenance of code structure (e.g. renaming variables, moving code blocks around, or placing comments) it should be formatted as such: #m/`<hacknPlan task nr>`-`<hacknPlan_task_name>`

All other branches should be formatted as such:
#p/`<hacknPlan task nr>`-`<hacknPlan_task_name>`

An example of how one of these could look is:

    git checkout -b "#p/1-create_example_branch"



