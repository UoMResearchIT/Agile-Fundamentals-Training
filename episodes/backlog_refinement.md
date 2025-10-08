---
title: "Backlog Refinement"
teaching: 10
exercises: 0
---

<!---
:::::::::::::::::::::::::::::::::::::: questions 

- How do we refine the backlog?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Be able to add new tasks, based on changes in requirements and priorities from the Stakeholder(s).

::::::::::::::::::::::::::::::::::::::::::::::::
--->

## Introduction
To recap from our first sprint, the [Product Owner](../learners/reference.md#product-owner) (P.O.) represents the needs of the stakeholders and is responsible for creating and maintaining the [Product Backlog](../learners/reference.md#product-backlog). The Product Owner defines the end-user requirements and works with the [Development Team](../learners/reference.md#development-team) and the Scrum Master to help define, estimate, and refine the backlog items. These requirements are captured and prioritised as [User Stories](../learners/reference.md#user-story), which the Development Team helps refine into smaller, actionable pieces during backlog refinement. Estimations are often added at this stage with input from the Development Team; however, some teams prefer to do detailed effort estimation during Sprint Planning. In this course, we will be performing estimations in Sprint Planning.

Agile ways of working encourage a mindset where change is expected and embraced. In [Scrum](../learners/reference.md#scrum), this flexibility is supported by continuously updating the backlog throughout the project. Each Sprint delivers the next [Increment](../learners/reference.md#increment) of the product. This ongoing review and improvement of backlog items is known as Backlog Refinement. It ensures that the backlog stays relevant, prioritised, and ready for upcoming sprints.

Backlog refinement usually takes place before each Sprint Planning meeting, typically every two weeks. Most teams spend around 30 minutes reviewing the backlog. The [Product Owner](../learners/reference.md#product-owner) leads this activity and may also refine the backlog at any time — for example, when new feedback comes in from customers or the business.

The main goals of backlog refinement are to:

1. Keep the product backlog prioritised so the most important items are at the top.
2. Break large stories into smaller, more manageable pieces.
3. Ensure top-priority stories are clearly defined, with actionable acceptance criteria, and are ready for Sprint Planning.

Backlog refinement meetings are usually run by the [Product Owner](../learners/reference.md#product-owner), with support from the Scrum Master and at least one member of the [Development Team](../learners/reference.md#development-team). Not every team member needs to attend, but it is important to have someone technical present — such as a lead developer or architect to provide input on technical feasibility and help ensure stories are well-defined and ready for development.


::::::::::::::::::::::::::::::::::::: challenge 

## Challenge 1: Refine your Backlogs

**Goal:** Ensure all current User Stories for existing users are up-to-date, prioritised, and ready for Sprint Planning.

In your teams:

1. Look through all existing User Stories in the product backlog (represented as a User Story Map) and see if you need to add any further ones based on what you now understand of the product, any challenges, or new requirements (e.g., clarifications or missing details in existing user journeys).
2. Make sure every User Story is correctly grouped under the right Epic.
3. Reassess Priorities (Check whether priority levels need to change):
   - This might be based on any User Stories that have been added. 
   - It may be based on things you learnt during the previous Sprint.
   - It may be based on external factors or new risks you have identified.
4. Refine and Prepare for Sprint Planning:
   - Split large or unclear User Stories into smaller, actionable tasks.
   - For the top-priority User Stories, ensure details and acceptance criteria are added and clear.
  
**Instructions**

Scrum Masters: Ensure that all members of the team are involved.

:::::::::::::::::::::::::::::::::::::


## Extending the MVP 

Throughout this course, our goal has been to work toward a Minimum Viable Product (MVP), also referred to as the first release — the smallest version of the product that still delivers real, usable value.

So far, your backlog and first-release/MVP have focused on the top-priority user, identified earlier in [Challenge 2: Ranking the User Types / Personas for Smart City Product](../episodes/requirements.md#challenge-2-ranking-the-user-types--personas-for-smart-city-product-5-minutes) (in the Product Discovery chapter) — the one whose needs matter most when resources are limited. This approach ensured that the first iteration of your product could deliver core value quickly.

However, a truly functional MVP must also include the minimum features needed for all essential users to make the system work end-to-end.

**For example**, _a Rental Booking product can’t operate with only the guest’s features — it must also include the host’s basic functionality to complete the booking process._

In this next step, you’ll extend your existing Product Backlog represented as User Story Map to cover the next-highest-priority user identified earlier in your Product Discovery phase. This helps your MVP evolve into a balanced product that supports the entire ecosystem of essential users.


::::::::::::::::::::::::::::::::::::: challenge 

## Challenge 2: Extend and Refine your MVP for other Personas (If needed)

**Goal:** Add new User Stories for essential users not yet covered, ensuring the MVP supports all users

In your teams:

1. Review MVP Coverage

   - Ask: does the current MVP still support all essential users and complete the main user journeys?
   - Identify any missing interactions or dependencies that would prevent the MVP from functioning end-to-end.

2. Decide Whether to Extend

   - If gaps exist or priorities have shifted, move to the next-highest-priority user identified earlier in [Challenge 2: Ranking the User Types / Personas for Smart City Product](../episodes/requirements.md#challenge-2-ranking-the-user-types--personas-for-smart-city-product-5-minutes) (Product Discovery chapter).
   - Extend your User Story Map by adding this user’s activities, epics, and new user stories.

3. Prioritise New Stories

   - Apply MoSCoW labels to all new stories, organise them from high priority (Must-have) to low priority (Won’t-have), and decide which stories belong in the MVP.
   - For any stories added to the MVP, refine them by writing clear descriptions and acceptance criteria using the Gherkin syntax (Given / When / Then) to prepare them for Sprint Planning.
  
**Instructions**

Scrum Masters: Ensure that all members of the team are involved.

:::::::::::::::::::::::::::::::::::::


::::::::::::::::::::::::::::::::::::: callout

There are a number of terms used to mean __[Backlog Refinement](../learners/reference.md#backlog-refinement)__. 

Others are __"Backlog Enhancement"__, __"Backlog Grooming"__ or __"Backlog Pruning"__. 

::::::::::::::::::::::::::::::::::::: 


Our [Product Backlog](../learners/reference.md#product-backlog) is once more up to date with the latest set of requirements from the [Stakeholder(s)](../learners/reference.md#stakeholder) broken down into [Issues](../learners/reference.md#issue-github). We are now ready to do the [Sprint Planning meeting](../learners/reference.md#sprint-planning), where we will select the next subset of Issues to go into the [Sprint Backlog](../learners/reference.md#sprint-backlog). 


::::::::::::::::::::::::::::::::::::: keypoints 
- Adding and prioritising [Issues](../learners/reference.md#issue-github) is an ongoing task, known as [Backlog Refinement](../learners/reference.md#backlog-refinement). (AKA "Backlog Enhancement", "Backlog Grooming" or "Backlog Pruning".)
- The Backlog needs to be fully refined and up-to-date before each [Sprint Planning](../learners/reference.md#sprint-planning) session begins.
- The MVP should provide the minimum functionality needed to support all essential users, ensuring the product works as a complete system.

::::::::::::::::::::::::::::::::::::::::::::::::
