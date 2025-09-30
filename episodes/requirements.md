---
title: "Requirements Gathering"
teaching: 10
exercises: 0
---

<!---
:::::::::::::::::::::::::::::::::::::: questions 

- How do we capture requirements?
- How do we prioritise requirements?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Get hands-on experience of breaking down an RSE Request document into requirements.
- Learn how to state requirements as Stories and Tasks and add these to a [GitHub Project](../learners/reference.md#github-project).
- Know how to prioritise a list of requirements using [GitHub Project](../learners/reference.md#github-project) labels and fields.
- Learn about how we use [Epics](../learners/reference.md#epic) to represent larger bodies of work.

::::::::::::::::::::::::::::::::::::::::::::::::
--->

## 1.	Defining the Product
### 1.2.	Product Visioning
In Agile, projects don’t start with long requirement documents. Instead, they begin with a Product Vision. The Product Vision explains the purpose of the product, the value it should deliver, and the people it is intended to serve.

The Product Vision is usually introduced by the Product Owner at the start of a project to give everyone a shared sense of direction. It is owned by the Product Owner, but shaped together with stakeholders, customers, and business goals. The vision then acts as a guiding “north star”, helping the team stay focused throughout development.

A good Product Vision is built incrementally, with plenty of opportunities for inspection and adaptation as the product evolves. It is a stand-alone, transparent reference point that allows both stakeholders and the Scrum Team to clearly understand the product’s overall intention.

::::::::::::::::::::::::::::::::::::: challenge 

## Challenge 1: Understanding the Product (15 min)

### Step 1: Facilitator/PO Briefing (5 minutes)

- The Product Owner (PO) presents the **Product Vision** (using the provided vision document or in their own words).

#### Team Listening Task
While the PO shares the vision, the rest of the team listens actively and notes down:

1. What they think the _purpose of the product_ is.
2. What they think the _core value_ the product will deliver is.
3. Who the _end users_ are (people the product is intended to serve). Identify user types (personas).

### Step 2: Reflection & Feedback (10 minutes)

- Each team member shares their notes with the group and engages in a group discussion.
- The group discusses:
  - Whether the vision was clear.
  - Whether they can correctly identify the purpose, core value, and all user types/end users.
- At the end of the discussion, the team should agree on what they understood from the PO’s briefing about:
  - Purpose of the product
  - Core value it will deliver
  - End users
- Team members can ask questions to the **Facilitator acting as PO** to clarify anything.

:::::::::::::::::::::::::::::::::::::


## 2. Product Backlog Creation as User Story Mapping 

Once the Product Vision is clear — the why and who of the product — the next step is to move towards the what. We need a structured way of capturing the key insights about:

-	the people who will use the product,
-	their needs,
-	the possible solutions to meet those needs, and
-	the minimum viable product (MVP).
  
To do this, we use User Story Mapping.

User Story Mapping is a visual representation of the steps a customer takes when interacting with a product, from start to finish. It captures all the tasks a user would typically complete as part of their journey. It also acts as a backlog co-creation tool, allowing the Scrum Team and stakeholders to build the initial Product Backlog together.
This way, instead of a long list of tasks, the backlog starts as a shared map of how the product should deliver value, how to do release plan and guiding the team towards the first release or minimum viable product (MVP).

In Agile, the responsibility for creating the Product Backlog and writing user stories primarily lies with the Product Owner (PO). It is not necessary for a PO to create the backlog personally – he or she may instruct the development team and/or the Scrum Master to help him/her in defining the backlog items and in estimating them. 

Here, we want to make backlog creation a joint effort. This approach ensures genuine collaboration between the business, domain experts, and engineering, allowing the team to leverage the knowledge and expertise of all parties involved.

### 2.1. Structure of User Story Map

User story map consists of two main layers. The top layer (backbone) displays main user actions, while the bottom layer contains detailed breakdowns of these actions. 


![Structure of User Story Map](./fig/USM-Structure.png){alt='Structure of User Story Map.'}

**1. The Backbone**

The backbone forms the foundation with two key elements:

- **User Activities**: Main user actions.  
- **Steps (Epics)**: Major feature groups supporting activities.


**2. Release Slices / Horizontal Slicing**

Release Slices (or Horizontal Slicing) represent complete, usable features and make releases manageable:

- First slice contains MVP features.  
- Later slices include additional features.  
- Each slice delivers user value.  

> Your first slice (MVP) should focus on solving the **user’s core problem**.


**3. Horizontal Organization: Following the User’s Journey**

The horizontal layout maps the user flow:

- Activities arranged in user flow order.  
- Related Epics placed under activities.

### 2.1.1. Core Components of User Story Map Structure

The user story map is built on several key components that work together to create a comprehensive view of your product. 

-	User Personas
-	User Activities (Backbone)
-	Epics
-	User Stories 
-	Release Slices (Swimlanes)
  
We’re going to explore each part of the User Story Map and see how it helps us build a Product Backlog. To make things easier to follow, I’ll use a sample product — ‘The Rental Booking Product’ (similar to Booking.com or Airbnb) — just to show you how each step works. This is only for illustration. After each step, you’ll then practise by applying the same method to our real product, Smart City. By the end, you’ll have created your own initial Product Backlog as a User Story Map.

#### 2.1.1.1. User Personas

User personas are fictional representations of your actual users. They help teams deeply understand who they are building for.

**Example:** Consider a rental booking product, e.g., Booking.com/Airbnb:

The possible personas for rental booking product are listed below:

- Traveler/Guest  
- Host  
- Admin 

> The most important persona for The Rental Booking is usually the guest (the traveler) — because they are the primary driver of usage and revenue. Without guests booking, hosts and the platform itself don’t function.

Now that you have identified the different users of the product in **Challenge 1**, it’s time to make some tough decisions. In the real world, teams rarely have unlimited time, budget, or resources to satisfy everyone at once. Agile encourages us to focus on delivering the highest value first — which means deciding _whose needs matter most at the start._

::::::::::::::::::::::::::::::::::::: challenge 

## Challenge 2: Ranking the User Types / Personas for Smart City Product (5 mins)

As a team, **rank the identified users by importance**.

Decide:  

- Which user must we satisfy first for the product to deliver **real value**?  
- Consider trade-offs: If resources are limited, whose needs could reasonably be postponed until later without undermining the product’s **core purpose**?  
- Discuss and agree on a **shared ranking**.

:::::::::::::::::::::::::::::::::::::


#### 2.1.1.2. Define User Activities

As mentioned earlier, the backbone of the story map consists of the main things users do when interacting with the product. These high-level user activities form the structure. This is also called users’ Goals.

How to define effective user activities?

-	Focus on the user’s goals, not just features
-	Arrange activities horizontally in the order users would complete them
-	Group related activities together for better organisation

User activities create the “why” behind your development efforts, while the lower-level details fill in the “what” and “how.”

**Example:** For a rental booking product e.g., Booking.com/Airbnb 

![User Activities for rental booking product](./fig/USM-Activities.png){alt='User Activities for rental booking product.'} 

**💡Tip:** You can often infer User Activities from wireframes as a starting point, since wireframes show the main steps a user takes in the interface.

#### 2.1.1.3. Identify Epics (Steps) from User Activities

Under each user activity, you’ll identify the specific features (epics) required to support that activity.

-	Epics are large bodies of work that take multiple sprints to complete. Epics group related User Stories into higher-level feature areas (See the example shown in image below)
  
By identifying epics, you can:

-	Understand the full scope of work required
-	Prioritise development based on user value
-	Allocate resources more effectively

**Example:** For a rental booking product e.g., Booking.com/Airbnb 

![Activities, Epics, and User Stories for rental booking product](./fig/USM-ActivitiesAndEpicsAndUserStories.png){alt='Activities, Epics, and User Stories for rental booking product.'} 

The relationship between activities, epics, and user stories is the heart of your story map.

**💡Tip:**
-	Activities: Usually _noun_ phrases describing phases.
-	Epics: Usually _verb + object_, describing a goal.
-	User Stories: Usually _verb + object_, describing an action.


#### 2.1.1.4. Break Down Epics into User Stories

User stories capture specific features or requirements from the user’s perspective. They describe the “who, what, and why” of each piece of functionality.

When writing user stories follow rules below:

- **Use a consistent format User story structure** - `As a <user role>, I want <activity> so that <business value>`
- **Acceptance criteria** - Each User Story also has Acceptance Criterion defined, so that correctness of implementation of the user story is confirmed by passing the Acceptance Test that is based on the Acceptance Criteria.
- **INVEST** helps to remember a widely accepted set of criteria, or checklist, to assess the quality of a user story. 
  - I (Independent) 
  - N (Negotiable) 
  - V (Valuable) 
  - E (Estimable) 
  - S (Small) 
  - T (Testable)

**Example:** For a rental booking product e.g., Booking.com/Airbnb 

![User Stories for rental booking product](./fig/USM-StoryTemplateAcceptanceCriteria.png){alt='User Stories for rental booking product.'} 
 
Connecting user stories to the higher-level activities and epics on your map provides critical context. 


::::::::::::::::::::::::::::::::::::: challenge 

## Challenge 3: Create User Story Map for Smart City Product (15 Mins)
- In your teams, have a go at the P.O. role

### Step 1: Brainstorm User Activities
- Focus on the _top-priority user persona_ (from Challenge 2).  
- Identify the _big things_ this user needs to do (Activities).  
- Arrange Activities _left-to-right_ in chronological order , this creates the **“backbone”** of the story map.  


### Step 2: Break Activities into Epics
- For each _Activity_, define _Epics_ (bigger goals within the Activity).  


### Step 3: Break Epics into User Stories
- Write _User Stories_ (specific actions to achieve the epic) under each _Epic_.  
- Use the standard format as demonstrated above in Fig (need to be added). Make sure each story captures the who, what, and why from the user’s perspective.

### Step 4: Keep it simple
- At this point just write the title of the User Story as depicted in Figure (placeholder) and Avoid technical details and Acceptance Criteria at this stage, we will write the details after priositisation and release plan (section 2.1.1.5.). This builds the vertical dimension of the map (from abstract goals to concrete actions).

**Instructions**
- In-person participants: use Post-it notes on a wall/whiteboard.
- Online participants: use Trello (create “cards” to represent Post-its).
- Scrum Masters: Ensure that all members of the team are involved.

:::::::::::::::::::::::::::::::::::::


#### 2.1.1.5. Prioritisation of USer Stories & Release Planning 

As so far we have created our User Story Map and identified our User Activities, Epics, and User Stories, in this section we will learn:

- how to prioritise our User Stories, 
- create a release plan, 
- and plan our first release, also known as the **MVP**.

To support this, we use **Swimlanes**.  Swimlanes are horizontal bands that represent planned product releases or iterations. They allow us to visually organise the backlog and decide what to build first. By slicing the story map into swimlanes, we can separate the MVP features from those that can be delivered in later releases.

**1.	Prioritise stories using MoSCoW**
   
In order to identify which stories are most important and should be worked on first, we will prioritise them using MoSCoW labels.

- M (Must-have): These are the requirements needed for the project's success.
- S (Should-have): These are important requirements for the project but not necessary.
- C (Could-have): These requirements are “nice to have.” But don’t have as much impact as the others. 
- W (Won’t-have this time): These requirements aren’t a priority for the project.

**Example:** User Stories with MoSCoW labels for rental booking product

![Prioritised User Stories with MoSCoW labels for rental booking product](./fig/USM-MUSCOW-labelled.png){alt='Prioritised User Stories with MoSCoW labels for rental booking product.'} 


**2. Organise User Stories from Top to Bottom**

After prioritisng we will arrange the MoSCoW categories into swimlanes so each release delivers cohesive user value. The highest priority (Must-have labelled) stories will go into top lane.
- M (Must-have): Essential stories go in top swimlane.
- S (Should-have): Important stories go into next release.
- C (Could-have): Nice-to-have stories for future iterations go into lower swimlanes.
- W (Won’t-have this time): Out of scope for now, but may be revisited later 

**Example:** Organised User Stories with MoSCoW labels for rental booking product

![Organised User Stories with MoSCoW labels for rental booking product](./fig/USM-MUSCOW-labelled-arranged.png){alt='Organised User Stories with MoSCoW labels for rental booking product.'} 


**3. Plan Release**

Now that we’ve prioritised our stories and organised them into swimlanes, the next step is to think about how we release value to our users. Release planning is not only about finding the MVP — it’s about shaping a roadmap of incremental deliveries that keep adding value over time.

We’ll start by defining the MVP, which is the smallest set of stories that deliver the most critical functionality for our users. From there, we can layer in additional releases, each building on the last.

When planning releases, keep in mind:  
- Focus on the minimum set of stories that deliver meaningful value early.  
- Balance ambitions with available resources — aim for the smallest amount of work that still feels like a real product.  
- Remember that later releases should expand the product in ways that deepen value for users and broaden adoption.  

In short, release planning helps us make tough choices about what to deliver first, what to deliver next, and what can wait — ensuring the product grows in a way that’s both sustainable and valuable.


**Example:** Release planning for Rental Booking product

![Release planning for Rental Booking product](./fig/USM-Releases.png){alt='Release planning for Rental Booking product.'} 


By combining swimlanes with MoSCoW prioritisation, you can clearly see what to build first (MVP), what comes next, and what can be deferred and by structuring your story map into swimlanes, you can better align development to your product roadmap.







--------------------------------------


## Breaking Requirements Down into User Stories and Tasks
![Epics, Stories and Tasks](./fig/epics_stories_tasks.png){alt='Epics, stories and Tasks hierarchy.'}

Figure source: [https://www.atlassian.com/agile/project-management/epics-stories-themes](https://www.atlassian.com/agile/project-management/epics-stories-themes)

Next we can begin to consider how these high-level requirements can be translated into [Issues](../learners/reference.md#issue-github) residing in our [GitHub Project](../learners/reference.md#github-project). In [Scrum](../learners/reference.md#scrum), [Functional Requirements](../learners/reference.md#functional-requirements) are expressed as [User Stories](../learners/reference.md#user-story), requirements written from the perspective of an end-user.

#### A User Story Template and Some Examples
What defines a user story is how it is expressed. It uses a sentence template:

_"As a [persona], I [want to], [so that]."_

- As a postgrad, I want to collaborate with fellow students on the system to run analyses on the data.
- As a researcher, I want to calibrate our model by uploading existing data sets as text files. 
- As a manager, I want to be able to view my colleagues progress graphically, so I can better report our success and failures.

 Where possible, [Functional Requirements](../learners/reference.md#functional-requirements) must be written as user stories and recorded in the [Issue](../learners/reference.md#issue-github) tracker of the relevant repository. These should be marked as a user story using the label provided in the [department repo template](https://github.com/UoMResearchIT/RSE-Repository-Template). As well as user stories, all tasks (things that need to be done that cannot be expressed as a user story) must be recorded on [Backlog](../learners/reference.md#product-backlog-backlog) on the GitHub [Issue](../learners/reference.md#issue-github) tracker associated with the project. Issues must have clear titles and enough detail in their descriptions to make it clear what the [Definition of Done](../learners/reference.md#definition-of-done) looks like.

[Non-Functional Requirements](../learners/reference.md#non-functional-requirements) can be simply stated without any particular syntax.  
 
## Epics
Epics are large bodies of work that take multiple sprints to complete (e.g. the application needs to have a low memory footprint, or it needs to run fast). They could be considered "meta-issues" but should not be represented as [Issues](../learners/reference.md#issue-github) at all as they can span multiple repositories. (See the [Issue Hierarchies](../learners/handbook.md#issue-hierarchies) section of the handbook for more details on Managing Epics.) The departmental [GitHub project template](https://github.com/orgs/UoMResearchIT/projects/33) provides custom fields for assigning [Issues](../learners/reference.md#issue-github) to [Epics](../learners/reference.md#epic).

## Adding Stories, Tasks and Epics to our GitHub Project
The new [GitHub Project](../learners/reference.md#github-project) that you created during the [Set-Up](../episodes/github_setup.md) does not yet contain any [Issues](../learners/reference.md#issue-github). The next step is to add the high-level [User Stories](../learners/reference.md#user-story) and [Tasks](../learners/reference.md#task) that the [Product Owner](../learners/reference.md#product-owner) has created, to the [Product Backlog](../learners/reference.md#product-backlog-backlog). In practice, they are added as [Issues](../learners/reference.md#issue-github) to the new [GitHub Project](../learners/reference.md#github-project). These can also be assigned to larger [Epics](../learners/reference.md#epic) if required using the custom field.

::::::::::::::::::::::::::::::::::::: callout

An [Issue](../learners/reference.md#issue-github) in GitHub Projects is a generic term for [User Stories](../learners/reference.md#user-story) and [Tasks](../learners/reference.md#task) in the [Product Backlog](../learners/reference.md#product-backlog-backlog). In other words, a [Tasks](../learners/reference.md#task) and a [User Story](../learners/reference.md#user-story) are types of [Issues](../learners/reference.md#issue-github).

:::::::::::::::::::::::::::::::::::::

![The Product Backlog](./fig/product_backlog.png){alt='Product Backlog visualisation from slides'}

To add a new Issue, go to your [GitHub Project](../learners/reference.md#github-project), find the [Product Backlog](../learners/reference.md#product-backlog-backlog) view and then click on the '+' symbol next to "Add Item" text and click on "Create a New Issue". If adding an Issue directly in the project view like this you will see that it is created as a "draft" or note to begin with. You must convert these drafts into Issues as soon as possible. In the side panel displayed when the Issue is clicked you can select "Convert to Issue" to assign the Issue to a repository and enabled all the options. It may be necessary to create an [Issue-Only Repository](../learners/handbook.md#issue-only-repositories) to hold issues that wouldn't make sense living alongside code. You can aggregate Issues from multiple repositories in the same project and even ducplicate the auto-add workflow to automatically add issues from multiple repositories.

### Examples of User Stories for the Micro Project
Below is an example of some [User Stories](../learners/reference.md#user-story) that have been generated from the request document. These are written in the User Story style and map directly onto one of the stakeholder needs in the request document. They may all be considered to be part of an [Epic](../learners/reference.md#epic) called "Displaying Data on the UI".

| Req. # (from request doc) | Task Detail         |
| ------------- | ----------------------------------------------------------|
| 1             | As a user, I would like to see a list of venues in a table along with locations and capacities |
| 1             | As a user, I would like to see a list of pet owner names in a table along with their \n location and the maximum distance they are prepared to travel |
| 1             | As a user, I would like to see a list of pet names, types and owners' names in a table |


It is important to write clear titles and descriptions for all [Issues](../learners/reference.md#issue-github) being added. If you need to add an Issue quickly, you can begin with just a title, but other details should be added as early as possible. For example a good description that makes it clear what the Issue is about and what its [Definition of Done](../learners/reference.md#definition-of-done) is.

::::::::::::::::::::::::::::::::::::: challenge

## Challenge 2: 
- Acting as P.O. again, re-interpret your requirements from the previous challenge as user stories and add to your [GitHub Project](../learners/reference.md#github-project) for the Pet Show Planning front-end product.
- In your new GitHub Projects repository, use the "Add Item" button to add your new Stories and Tasks to the [Product Backlog](../learners/reference.md#product-backlog-backlog). Be sure to add clear titles and descriptions, with a clear [Definition of Done](../learners/reference.md#definition-of-done) for each one.
- There should already be a field, for each [Issues](../learners/reference.md#issue-github) called MuSCoW, with the options: "Must have", "Should have", "Could have" and "Won't have". Assign the appropriate "MuSCoW" value to each Issue. Feel free to ask the Stakeholders (represented by the course organisers) their thoughts about the level of priority for each Issue if you are unsure.

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: callout

It may be necessary to create an [Issue-Only Repository](../learners/handbook.md#issue-only-repositories) and aggregate [Issues](../learners/reference.md#issue-github) onto a single project backlog from multiple repositories to ensure the full scope of the project is visible. The [GitHub Project](../learners/reference.md#github-project) must be created at the organisation level from the department template (see [Setup](../episodes/setup.md)) and linked to all relevant repositories. Auto-add workflows for each member repository can be configured by duplicating the default workflow provided in the project template.

::::::::::::::::::::::::::::::::::::: 

## Further Prioritisation and Categorisation of Issues
It is up to the [Scrum Team](../learners/reference.md#scrum-team) how items in the [Product Backlog](../learners/reference.md#product-backlog-backlog) are prioritised and what system is used, and the [Product Owner](../learners/reference.md#product-owner) has the final say. Each [Issue](../learners/reference.md#issue-github) could be assigned a "priority", which shows its level of urgency and which can be a number, or text categories. The template project already has a "Priority" field with "High", "Medium" and "Low" values included. To further categorise Issues, descriptors could also be added as new labels, to the "Labels" field. 

- __To add further labels to the labels field__: 
Visit the repository connected to your [GitHub Project](../learners/reference.md#github-project), and select either "Pull Requests" or "Issues". In the top right-hand corner, select "Labels" to see a list of all existing labels, and then select "New Label". Note that labels live in a repository and are not syncrhonised across repositories in a project.

- __To view a list of all available fields__: 
Click on the "+" symbol at the right-hand end of the column headers, (in the "Product Backlog" view). This will show a drop-down menu of all "Visible fields" and "Hidden fields" and these can be toggled to change visibility. 

- __To add a new field__: 
The option to add a new field ("+ New Field") is also included in the drop-down menu of available fields, described above.

- __To edit or delete fields__: 
Click on the ellipse ("...") symbol next to the field's title, in the column header.

### How can we add Epics into our GitHub Project?
An [Epic](../learners/reference.md#epic) field already exists in the template project, but each [Scrum Team](../learners/reference.md#scrum-team) must replace the placeholder values with the relevant titles and descriptions for that project. When editing the Epic field's options in the [GitHub Project](../learners/reference.md#github-project) settings, each individual option should be given a short title but the description of the option can be used to express the Epic (using a user story sentence structure if necessary) or simply to add detail to what the Epic is about e.g. Title: "Implement UI"; Description: "As a user, I would like to interact with a graphic user interface, so non-technical people can use the software"

::::::::::::::::::::::::::::::::::::: challenge

## Challenge 3: 
- Try adding more labels to the "Labels" field to group [Issues](../learners/reference.md#issue-github). For example, your team could add labels like: "Map Feature", using the above instructions. 
- Have a go at editing the "Epic" field and replacing the placeholder values with one or two Epics relating to your project.
- Mark each new Issue with the relevant options in the "Label" and "Priority" fields. (Feel free to ask the Stakeholders (represented by the course organisers) their thoughts about the level of priority for each Issue.)
- If any Issues belong to [Epics](../learners/reference.md#epic), have a go at assigning that Epic to the Issue.

::::::::::::::::::::::::::::::::::::::::::::::::

Our [Product Backlog](../learners/reference.md#product-backlog-backlog) is now up to date with the latest set of requirements from the users broken down into "User Stories" and "Tasks" (and represented as [Issues](../learners/reference.md#issue-github) in GitHub). The first sprint is almost ready to begin, but first we need a [Sprint Planning](../learners/reference.md#sprint-planning) Meeting, to select a subset of these Issues to go into the [Sprint Backlog](../learners/reference.md#sprint-backlog), the set of items that will be worked on during this sprint. 

::::::::::::::::::::::::::::::::::::: keypoints 

- The RSE Request document forms the basis for gathering [Functional](../learners/reference.md#functional-requirements) and [Non-Functional](../learners/reference.md#non-functional-requirements) requirements.
- We can use the MuSCoW strategy to help Stakeholders to prioritise the list of requirements.
- Requirements are broken down into [User Stories](../learners/reference.md#user-story) and [Tasks](../learners/reference.md#task) which are added to the [GitHub Project](../learners/reference.md#github-project) as [Issues](../learners/reference.md#issue-github).
- The new Issues added to the [Product Backlog](../learners/reference.md#product-backlog-backlog) must to be prioritised, led by the [Product Owner](../learners/reference.md#product-owner).
- Issues can be categorised further by using a variety of fields, for example the "Labels" field.
- [Epics](../learners/reference.md#epic) are larger bodies of work, spanning multiple sprints (possibly multiple projects). A custom "Epic" field exists to allow Issues to be assigned to an owning Epic.

::::::::::::::::::::::::::::::::::::::::::::::::
