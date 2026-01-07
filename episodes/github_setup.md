---
title: "Setting Up Your GitHub Repo and Project"
teaching: 10
exercises: 0
---

## Outline
For this activity to be more about the development process and not the product, we have pre-selected some front-end tech stacks already. Hence, participants (hopefully) do not have to worry about learning a new or unfamiliar language or framework throughout the course as this would detract from achieving the learning outcomes. There are template repositories for each tech stack which are ready to use immediately by the [Development Team](../learners/reference.md#development-team). They have all been generated from the [departmental GitHub Repo Template](https://github.com/UoMResearchIT/RSE-Repository-Template). There is also a [departmental GitHub Projects template](https://github.com/orgs/UoMResearchIT/projects/33) that already exists for the UoM RSE department, the link to which is also provided below. 

## Template Code Repo
There is a departmental [RSE Repository Template](https://github.com/UoMResearchIT/RSE-Repository-Template) that you will use for all new code from now on both during this course but also as part of your day-to-day job. For the purposes of this course, we have set up several template code repositories based on the tech stack assigned to your team:

- [__Python CLI__](https://github.com/UoMResearchIT/Python-CLI-Template)
- [__Streamlit__](https://github.com/UoMResearchIT/Streamlit-App-Template)
- [__Mobile (Xamarin)__](https://github.com/UoMResearchIT/Xamarin-App-Template)
- [__Django__](https://github.com/UoMResearchIT/Django-App-Template)
- [__Java Web__](https://github.com/UoMResearchIT/Java-Web-Template)
- [__Blazor Web__](https://github.com/UoMResearchIT/Blazor-NET8-Template)

New repositories should be created from the above templates and named with capitalised words and dashes between words e.g. My-New-Repo as per the conventions established in the [Agile Methods for RSEs Handbook](../learners/handbook.md#departmental-repo-and-project-templates). Something like "Agile-Training-YEAR-Group-A" would be a suitable name.


::::::::::::::::::::::::::::::::::::: callout

Note that when setting the repository on GitHub, you need to select the template from the dropdown. Leave `Include all branches` unchecked. You will note that a `main` branch is not created. This is fine as this can be created when you first create a release as you will discover in a later lesson.

There are also associated rulesets to be imported to ensure GitFlow is enforced for all repository users. Be sure to follow the instructions in the README to turn this feature on.

::::::::::::::::::::::::::::::::::::::::::::::::

![GitHub repo creation screen](./fig/create_repo.png){alt='Screenshot of repo creation screen'}


## Template GitHub Project
New projects should be created from the [departmental project template](https://github.com/orgs/UoMResearchIT/projects/33) and named starting with the RTP reference followed by a capitalised name e.g. RTP-123 My Cool Project as per the conventions established in the [Agile Methods for RSEs Handbook](../learners/handbook.md#departmental-repo-and-project-templates). For the training course, we do not have an RTP reference so you can use a name such as "**[INTERNAL] Agile Training `<year>` Group A**" (make sure that **`<year>`** is replaced with the current year).

## Have a Go
In the challenge below, you will use the repository and project templates to get your micro-project set up.

::::::::::::::::::::::::::::::::::::: challenge

## Challenge 1: 

__Scrum Masters__:

- Create your code repo in GitHub   
    - Open the Template code repo, selected from the above list 
    - Click on the green 'Use this template' button then 'Create a new repository'
    - Name your repo, using our repo naming guidelines (see above)
    - Leave the repo as Private
    - Ensure GitFlow is enforced for all repository users (see 'callout' above) by following the instructions in the README

- Create your GitHub Project   
    - Open the [departmental project template](https://github.com/orgs/UoMResearchIT/projects/33)
    - Click on the green 'Use this template' button
    - Name your project, using our project naming guidelines (see above)
    - Click the green 'Use template' button
    
::::::::::::::::::::::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::::: callout

Be sure to follow the handbook closely when setting up a new project from the template. You will want to ensure that you have configured and enabled the "Auto-Add to Project" workflow to ensure that Issues added to the repositories feeding the project are added automatically to the Backlog.

::::::::::::::::::::::::::::::::::::::::::::::::


### Example GitHub Project
Your team's new project won't contain any [Issues](../learners/reference.md#issue-github) yet, but here is an example of 
one that is well populated. The top screenshot is the [Backlog](../learners/reference.md#backlog) view and the bottom
one is a [Kanban](../learners/reference.md#kanban) view.

![Example GitHub Project: Backlog and Kanban views](./fig/example_github_project.png){alt='Example GitHub Project, from slides'}


In the challenge below, you can link your new GitHub Project and code repo, and get your
local repositories set up.


::::::::::::::::::::::::::::::::::::: challenge

## Challenge 2:

__Scrum Masters__:

- Link the repo to the Project    
    - Open the Code Repo    
    - Go to the 'Projects' tab    
    - Click on 'Link Project'    
    - Find the new project by typing its name into the edit box and and then select it.    

__Developers__:

- Verify the Code    
    - Clone your team's new code repository to your local machine        
    - Open your new local repo in the IDE (or follow README instructions if command line based)    
    - Check it compiles and gives you a "Hello World" app    

__Everyone__:

- Open the new GitHub Project    
    - Open up your team's new GitHub Project.    
    - This is currently empty, but your team will soon be populating it with [Stories](../learners/reference.md#user-story), [Epics](../learners/reference.md#epic) and [Tasks](../learners/reference.md#task), during the upcoming exercises.    
    - It is recommended to have the project open throughout the day as a developer and keep [Issues](../learners/reference.md#issue-github) up-to-date with regular comments.    

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: callout

If you have any problems, remember that you can ask your team mates or the organisers at any time. Don't struggle alone!

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: keypoints 

- There is a [departmental repository template](https://github.com/UoMResearchIT/RSE-Repository-Template) which should be used as the basis of all GitHub Repositories.
- There is a [departmental project template](https://github.com/orgs/UoMResearchIT/projects/33) which should be used as the basis of all GitHub Projects.
- There are existing repo templates for your team's tech stack which should be the basis of the repo for this training course.
- Some additional setup is required to new repos and projects, specifically the importing of rulesets and the addition of workflows respectively.
- Your newly created project can be linked to your repos via their "Projects" tab.

::::::::::::::::::::::::::::::::::::::::::::::::
