---
title: "Sprint Review and Retrospective"
teaching: 20
exercises: 0
---
<!---

:::::::::::::::::::::::::::::::::::::: questions 

- How do we conduct Sprint Review meetings?
- How do we conduct Sprint Retrospective meetings?
- What do these meetings achieve?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Use Sprint Review meetings to demonstrate the Sprint [Increment](../learners/reference.md#increment) to the Stakeholders
- Have experience of and understand the task of [Backlog Refinement](../learners/reference.md#backlog-refinement).
- Demonstrate how positive and negative retrospective feedback can be used to improve the Scrum process.

::::::::::::::::::::::::::::::::::::::::::::::::

--->

## 5.1. Introduction
In this episode, you will learn how to prepare for and conduct a [Sprint Review Meeting](../learners/reference.md#sprint-review), and then how to conduct a [Sprint Retrospective Meeting](../learners/reference.md#sprint-retrospective) meeting, in order to improve the process for future Sprints.


## 5.2. Sprint Review Meetings

A sprint review meeting is a fundamental ceremony in Agile development, specifically within the Scrum framework. It marks the end of a sprint typically a time-boxed period of two to four weeks, during which the development team delivers a potentially shippable increment of product functionality.

In a sprint review, the Scrum Team and stakeholders gather to review and demonstrate the work completed during the sprint. This provides an opportunity to showcase the features developed, gather feedback, and ensure alignment with the product vision and requirements.
Anyone can be the facilitator of the Sprint Review; they can be a member of the Scrum Team, one of the stakeholders, or someone not involved in the project at all. Often, the Product Owner facilitates the Sprint Review since they are the stakeholder representatives for the Scrum Team during the Sprint and they are often best at speaking the customer’s language


![The Sprint Review meeting](./fig/sprint_review_meeting.png){alt='Sprint Review Meeting visualisation from slides'}

## 5.3. Conducting a sprint review
Before conducting a sprint review meeting, you need to plan the review in advance. For example, decide which items will be reviewed and discussed. Remember: only work that has met the Definition of Done can be included in the sprint review.

::::::::::::::::::::::::::::::::::::: challenge 

## Challenge - Prepare for a Sprint Review

In your teams,

1.	Review Sprint Backlog
   
   - Look at all stories or features completed during the sprint.
   - Identify which ones meet the Definition of Done and are ready for review.

2.	Select Stories for the Review
   
   - Choose stories to showcase in the meeting.

3.	Plan the Demo Sequence
   
   - Decide the order in which stories will be presented.
   - Assign team members to demonstrate each story.

::::::::::::::::::::::::::::::::::::


Now that you have planned your sprint review meeting, the next step is to understand the key activities involved. A typical sprint review includes:

1.	Demonstration of completed work
2.	Feedback collection
3.	Alignment with the sprint goal
4.	Alignment with the product vision
5.	Celebration of achievements
6.	Identification of improvements

We will explore each of these steps in detail and guide you through practical exercises where necessary to experience the sprint review process firsthand.

### 5.3.1.	Demonstration of completed work 

The development team demonstrates the features completed during the sprint to key stakeholders, including the product owner, customers, and other relevant parties.

### 5.3.2.	Feedback collection 

Stakeholders provide feedback on the demonstrated features, enabling the team to adjust and prioritise work effectively in subsequent sprints.

::::::::::::::::::::::::::::::::::::: challenge 

## Challenge: “Demo & Feedback Verification”

**Note:** Entire team you are in the Sprint Review Meeting now!!

**Step 1:** Demonstrate Completed Work

- Present the increment built during the sprint.
- For each story in the sprint backlog:
  
    i.	State the sprint goal it fulfils
    ii.	Demonstrate the designed features
    iii.	Refer to the existing acceptance criteria from the backlog to show how the story is done

**Step 2:** Verify, Collect, and Process Feedback

- Stakeholders (Product Owner in this training) check whether each story meets its acceptance criteria:  
 - All criteria met → success confirmed
 - Some criteria not met → note bugs
 - New ideas or enhancements
- The team records any bugs or enhancements on Post-its.
- Enhancements are added directly to the Product Backlog / USM.
- Bugs are handled as follows:
 - If the bug arises because the story did not meet its acceptance criteria, write it on the same Post-it if there is space, or use a new Post-it attached to the original story, labeled as “bug,” and move the story back to the Product Backlog.
 - If the story met its acceptance criteria, but a new bug is discovered, the story can still be marked as done. The bug should be added as a separate item in the Product Backlog for prioritisation during backlog refinement by the Product Owner.
   
**Important:** Do not prioritise or plan bugs or enchantments in the sprint review; this happens during backlog refinement.


Scenario 1: Bug because Acceptance Criteria Not Met
Story:
•	“Build a LEGO bridge that can hold 2 minifigures.”
Acceptance Criteria / DoD:
1.	Bridge holds 2 minifigures
2.	Bridge is stable and does not collapse
Sprint Review:
•	The team places 2 minifigures, and the bridge collapses.
Action:
•	Story is not done.
•	Log a bug: “Bridge collapses under 2 minifigures”
•	Attach bug Post-it to the original story and move it to the Product Backlog.
 
Scenario 2: Bug after Story Meets Acceptance Criteria
Story:
•	“Build a LEGO tower 10 bricks tall and stable.”
Acceptance Criteria:
1.	Tower is 10 bricks tall
2.	Tower stands without wobbling
3.	Tower can withstand a gentle tap
Sprint Review:
•	Story meets all criteria → story done
•	While demonstrating, a stakeholder bumps the table and the tower topples.
Action:
•	Story remains done
•	Log a new bug: “Tower topples if table is bumped”
•	Add bug as a separate backlog item for future prioritisation by the Product Owner
6.	Sprint Goal Achievement
7.	Alignment with product vision: The sprint review ensures the work completed aligns with the overall product vision and objectives. It helps validate that the development efforts and sprint goals are moving in the right direction.
Objective: Evaluate the sprint goal progress and alignment with product vision.
Instructions:
1.	Review all completed stories in the sprint review.
2.	Decide the overall sprint goal status:
o	Fully achieved: All stories related to the sprint goal are complete and meet their acceptance criteria.
o	Partially achieved: Some stories are complete, but one or more stories related to the sprint goal are incomplete or have unresolved bugs.
o	Not achieved: Most or all stories for the sprint goal are incomplete or fail to meet acceptance criteria.
3.	Check if the completed work supports the product vision.
4.	Note any gaps for discussion and future backlog refinement/Sprint Planning.

### 5.3.3. Celebration of achievements: 

It provides an opportunity to celebrate the development team's accomplishments and acknowledge their hard work and dedication.

CHALLENGE: “Spotlight Moment”
Each team member must point out one thing another teammate built that they think is impressive (big or small).
Rules:
•	You may only appreciate someone else
•	You must be specific: “I liked how you designed the door hinge” instead of “good job”

### 5.3.4. Identification of improvements: 

Through discussions and observations during the sprint review, areas for improvement in the development process can be identified and addressed in future iterations.

In short, the sprint review promotes collaboration, transparency, and continuous improvement within the Agile development framework. It fosters a culture of open communication, collaborative working sessions, and shared responsibility for the product's success.




::::::::::::::::::::::::::::::::::::: challenge 
## Challenge 1: Prepare for the Sprint Review

- As a team, decide upon whether the code-base provides sufficient functionality to produce a demonstration for Stakeholders.
- If you are producing a demo, create a software release following the instructions above.
 The outcome of this should be an identifiable release, with auto-generated release notes and an associated tag appropriately formatted. See [this example](https://github.com/UoMResearchIT/DisasterPlan/releases/tag/Prod_v1.0.0.3).
- If not, prepare any other work that is demonstrable to Stakeholders. For example, C4 diagrams, other design work and/or and decisions taken with the process followed that helped you decide.

::::::::::::::::::::::::::::::::::::




::::::::::::::::::::::::::::::::::::: keypoints 

- [Sprint Review Meetings](../learners/reference.md#sprint-review) give the [Scrum Team](../learners/reference.md#scrum-team) the chance to demonstrate the latest [Product Increment](../learners/reference.md#increment).
- They are useful for checking the product is meeting the current requirements and to assist with refining the Backlog.
- [Sprint Retrospective](../learners/reference.md#sprint-retrospective) meetings are a safe space for [Developers](../learners/reference.md#developer) to provide feedback on ways of working and improve the process.

::::::::::::::::::::::::::::::::::::::::::::::::
