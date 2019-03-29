# Bug Workflow

![](https://github.com/RI-SE/Maestro/blob/fae645c8bb8cee6f33514fa5d6d8ab2f8eaa9d72/doc/DrawIOBugDiagram.png)

When a new bug is discovered this should be entered into the bug tracking system on github. 

Here the person who finds the bug should try to add as much information about the bug as possible and to tag it with relevant tags and perhaps even with an associated milestone (ex release 2.3 or something similiar)

At minimum, try to answer the following questions:
* Which module or modules are affected by this bug?
* How can this bug be replicated?
* Which console/log printouts follow from the bug?
* What is the definition of the bug beeing fixed?

If possible add screenshots, screen recordings or anything else of value that might help you or someone else to replicate and pinpoint what is going on. 

The bug should then be evaluated by the team which will decided what should be done about it. 

For example a developer might find a bug which is actually due to a feature not being implemented yet. This bug will of course not get past the evaluation stage. 
The bug could also be of a nature that is not deemed necessary to fix.

If the team decides that this is an important bug the issue in question will be assigned a severity and then added to either the backlog or the next/current sprint.
