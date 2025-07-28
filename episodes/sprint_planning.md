---
title: "Sprint Planning"
teaching: 20
exercises: 0
---

<!---

:::::::::::::::::::::::::::::::::::::: questions 

- How do we conduct Sprint Planning meetings?
- How is the Sprint Backlog created?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Learn how a new Sprint is created, using [GitHub Projects](..learners/reference.md#github-project)
- Decompose Stories and [Epics](../learners/reference.md#epic) into Tasks and Sub-Tasks
- Use Planning Poker to estimate the size of tasks
- Learn to estimate how much work can be done in a sprint, as a team

::::::::::::::::::::::::::::::::::::::::::::::::

--->

## Introduction
At the beginning of each sprint cycle, the [Development Team](../learners/reference.md#development-team), Project Manager ([Scrum Master](../learners/reference.md#scrum-master)) and [Product Owner](../learners/reference.md#product-owner) will attend a [Sprint Planning](../learners/reference.md#sprint-planning) meeting, to agree the scope of the upcoming [Sprint](../learners/reference.md#sprint). More detail on this event can be found in the [Sprint Planning section of the handbook](../learners/handbook.md#sprint-planning).

Where an RSE is working on a project at 40%, work must be planned in 4-week "Sprints" (equivelant to 8 days of 
effort for one RSE). This ensures that the customer ([Product Owner](../learners/reference.md#product-owner)) is regularly engaged and progress is kept under review by the Project Manager ([Scrum Master](../learners/reference.md#scrum-master)). 

- The [Product Owner](../learners/reference.md#product-owner) will share the highest priority [Issues](../learners/reference.md#issue-github) (Stories and Tasks) and possibly [Epics](../learners/reference.md#epic) too. 
- The [Scrum Master](../learners/reference.md#scrum-master) (Project Manager G7 RSE) chairs the meeting, ensures the procedure is followed and gets everyone to agree the sprint's start and end dates. 
- The [Development Team](../learners/reference.md#development-team) decompose the [Epics](../learners/reference.md#epic), [Stories](../learners/reference.md#user-story) and [Tasks](../learners/reference.md#task) into further Tasks and sub-tasks where required. They collectively assign story points (amount of effort required to complete) to each task. They then use the priority scores and story points to estimate what tasks will be added the upcoming sprint.
- Collectively, the [Scrum Team](../learners/reference.md#scrum-team) decide on a [Sprint Goal](../learners/reference.md#sprint-goal) that embodies what is to be achieved during the sprint. 

Here is a reminder of the slide that visualises the [Sprint Planning](../learners/reference.md#sprint-planning) meeting. 
![The Sprint Planning meeting](./fig/sprint_planning_from_slide.png){alt='Sprint Planning visualisation from slides'}
The following challenges will walk us through this process.

## Creating new Sprint Iterations in GitHub
Each new sprint [Iteration](../learners/reference.md#iteration) needs to be added to the [GitHub Project](../learners/reference.md#github-project) manually, with the sprint's start and end dates added. To do this, in your [GitHub Project](../learners/reference.md#github-project)'s web-page, click on the ellipse ("...") on the top right-hand side. Select 'Settings' and then select 'Sprints' on the left-hand column of the 'Settings' page. On the 'Sprint Field Settings' page, select 'Add Iteration' and set the start and end dates of the new sprint. 

It's easy to edit the dates of a sprint by clicking directly on the start and end dates, in the 'Sprint Field Settings' page.


::::::::::::::::::::::::::::::::::::: challenge 
## Challenge 1: Create a Sprint in your GitHub Project.

- Scrum Master: in your [GitHub Project](../learners/reference.md#github-project), create a new Sprint/[Iteration](../learners/reference.md#iteration). For this workshop, we will use today's date as the start and end dates in the Day-1 sprint, and for Day-2 we will use that days date for the morning sprint and the day after's date for the afternoon sprint. 

Normally the sprint start and end dates would be 4 weeks apart starting on the day of the [Sprint Planning](../learners/reference.md#sprint-planning). 

::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: challenge 
## Challenge 2: Decompose Issues into Tasks / Sub-tasks
- Each team of [Developers](../learners/reference.md#developer) break down all of the [Epics](../learners/reference.md#epic), Stories and Tasks on your [GitHub Project](../learners/reference.md#github-project) backlog list into Tasks and Sub-tasks, where possible.
- For the first sprint, include a task to update/develop the architectural design using C4 so you know what you are building before you build it!
- Add any new Tasks and Sub-tasks to your [GitHub Project](../learners/reference.md#github-project).
- Scrum Masters: Be sure to check that everyone on the [Development Team](../learners/reference.md#development-team) is involved in this process.
::::::::::::::::::::::::::::::::::::

## Using Planning Poker to assign Story Points
Planning poker is a game used to obtain a consensus on how long each [Issue](../learners/reference.md#issue-github) will take to be completed. Each team member has a set of poker cards with a time estimation written on the back (e.g. 'don't know', 'infinity', 0, ½, 1, 3, 5, 10, 13, 20, 50, 100', or this game can be improvised with other measurements, e.g. T-Shirt sizes: 'xs', 's', 'm', 'l', 'xl' or a subset of the numbers can be used to simplify and/or speed up the process). 

![A Typical set of Planning Poker cards](fig/poker.jpg){alt='Planning Poker cards.'}

To play Planning Poker, the following steps are repeated for each priority Issue:

1.	Each player estimates the relative time that the task will take and plays the respective card face-down, so nobody can see. 
1.	When every player has played a card, they are all turned over simultaneously and the answers compared. Team members are invited to explain why they chose their estimates, particularly those with very different answers to the rest of the team.
1.	Steps 1 and 2 are repeated until a consensus is reached amongst the whole team.
1.	The agreed time estimate (in days or story points) is added to the Issue under the "Story Point Estimate" field.
If it is likely that a consensus is not going to be reached after a few rounds, then the Issue can be shelved as the uncertainty around it is just too high for it to be planned at that time. It is likely that a secondary task will need to be generated on the backlog to explore options that may bring greater clarity to the estimate.


::::::::::::::::::::::::::::::::::::: challenge 
## Challenge 3: Use Planning Poker to estimate story points
- Look for a field in your project backlog called "Effort Estimate". (It should already exist in the Project, but might not be visible on the default view.) 
You can have this field as a number, or modify it to use a "Single select" option to pre-define which values users can enter.
- Obtain a packet of Planning Poker cards for your team, and divide them out between each [Development Team](../learners/reference.md#development-team) member.
(Each [Developer](../learners/reference.md#developer) should have a full set of agreed numbers.)
- Then, for each [Issue](../learners/reference.md#issue-github) (starting with the high priority ones), decide on the required effort in story points, by performing the steps described above. 
- Populate the "Effort Estimate" field with this value.
- You can stop once you have estimated enough issues to fill a sprint.
::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: challenge 
## Challenge 4: Select Issues for the next Sprint

- Everyone: decide on a [Sprint Goal](../learners/reference.md#sprint-goal), that the [Scrum Team](../learners/reference.md#scrum-team) will work towards. Remember, the first sprint should include the creation of a design and a C4 diagram as part of the design of the product.
- [Development Team](../learners/reference.md#development-team): decide together which [Issues](../learners/reference.md#issue-github) will be put into the next Sprint. It's better to overload the Sprint slightly, in case some Issues get blocked or they are completed quicker than expected. Any unfinished items can be moved into the following sprint at the next [Sprint Planning](../learners/reference.md#sprint-planning) session if they remain relevant.
- Update the "Sprint" field for each Issue, in your [GitHub Project](../learners/reference.md#github-project) and set it to the new upcoming Sprint number (that your team added previously).


::::::::::::::::::::::::::::::::::::

We now have a current Sprint in the [GitHub Project](../learners/reference.md#github-project) with a populated [Sprint Backlog](../learners/reference.md#sprint-backlog) of stories and tasks. We have a [Sprint Goal](../learners/reference.md#sprint-goal) to aim for and the Sprint is now ready to begin.

![The Sprint Backlog](./fig/sprint_backlog.png){alt='Sprint Backlog visualisation from slides'}

::::::::::::::::::::::::::::::::::::: keypoints 

- At the start of each sprint, there is a [Sprint Planning](../learners/reference.md#sprint-planning) Meeting
- The Sprint Planning Meeting is attended by the [Scrum Team](../learners/reference.md#scrum-team): The [Product Owner](../learners/reference.md#product-owner), [Scrum Master](../learners/reference.md#scrum-master) and [Development Team](../learners/reference.md#development-team)
- The [Product Owner](../learners/reference.md#product-owner) ensures that the highest priority [Issues](../learners/reference.md#issue-github) are highlighted.
- The Development Team decide on the highest priority Issues, break them down into smaller tasks where necessary.
- The Development Team add a story point estimate for each task. One way to do this is by playing Planning Poker.
- The Development Team collectively decide on which tasks will go into the upcoming Sprint and agree to a [Sprint Goal](../learners/reference.md#sprint-goal).

::::::::::::::::::::::::::::::::::::::::::::::::
