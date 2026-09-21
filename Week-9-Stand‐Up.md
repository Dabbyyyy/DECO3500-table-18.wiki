# 1. Project Overview

## Current Direction

Our project explores how social and mobile computing can support students living away from home when preparing meals collaboratively.

Based on our user research, our current design direction focuses on helping students coordinate collaborative cooking through shared cooking sessions, task division, individual cooking instructions, shared progress, timing support, and opportunities to help other participants.

---

## 2. Research Progress

### Research Completed

- Literature Research
- User Interviews
- Thematic Analysis
- Ethical Considerations
- Initial Synthesis of User Needs and Opportunities Within the Domain

### Key Findings

Our thematic analysis identified the following recurring issues:

- Cooking roles are often improvised in the moment.
- More experienced cooks can end up doing most of the work.
- Small kitchens and limited equipment can create crowding and timing issues.
- Following recipes on a phone can be difficult when users have messy and/or occupied hands.
- Different preferences can lead students to cook separately rather than negotiate a shared meal.
- All our (3) interview participants independently described a similar concept involving shared cooking sessions, individual tasks, progress tracking, and timing support.

Source: [Thematic Analysis](../research/user-research/thematic-analysis-round-2.pdf)

---

## 3. Experience Requirements

Based on our research, the current prototype is being developed around the following requirements:

| ID | Experience Requirement |
| --- | --- |
| R1 | Support multiple students participating in the same cooking session. |
| R2 | Provide an initial division of cooking tasks between participants. |
| R3 | Provide clear individual tasks while allowing participants to adjust or swap task assignments when necessary.|
| R4 | Allow participants to see the progress of the overall cooking session. |
| R5 | Provide individual cooking instructions for each participant. |
| R6 | Support hands-free interaction while cooking. |
| R7 | Support participants in helping one another after completing their own task. |
| R8 | Consider the physical constraints of shared kitchen environments. |
| R9 | Provide timely notifications or prompts when tasks or shared cooking milestones require attention. |
| R10 | Avoid unintended interaction between multiple participants' devices in the same physical kitchen. |


---

## 4. Prototype Progress

### High-Fidelity Prototype

A high-fidelity Figma prototype has now been developed for the currently confirmed pages and core interactions of the proposed experience.

The prototype represents the current visual and interaction design direction following our research, experience requirements, and earlier low-fidelity prototype work.

The prototype currently explores the following:

- Personalised cooking assistant interaction
- Cooking lobby
- Meal selection and preferences
- Task assignment and swapping
- Individual cooking instructions
- Hands-free interaction
- Helping other participants
- Shared group progress

Source: [Figma High-Fidelity Prototype](https://www.figma.com/design/3OTwrEJZ7nNwccutJz0rSv/Table-18)

### Low-Fidelity Prototype

We created an initial low-fidelity prototype in OneNote to explore the proposed cooking experience.

The prototype currently explores the following:

- Kitchen scanning and recommended cooking arrangements
- Personalised cooking assistant interaction
- Cooking lobby
- Meal selection and preferences
- Task assignment and swapping
- Individual cooking instructions
- Hands-free "Next step" interaction
- Helping other participants
- Shared group progress

Source: [Low-Fidelity Prototype](../design/low-fidelity-prototype/)

---

## Design Changes

Both the low and high fidelity prototypes led to several changes to the initial concept.

### Task Assignment

The prototype originally considered allowing users to claim tasks themselves. The current direction is to provide an initial division of tasks and allow participants to swap tasks when necessary.

### Voice Interaction

The original concept explored training the system to recognise each user's individual voice. This was reconsidered because of the technical complexity. The current direction explores allowing users to give their cooking assistant a custom name and directing voice commands towards that assistant.

### Joining a Cooking Session

The prototype currently identifies a gap in how users find and connect with their friends before entering the cooking lobby. A "Find Friends" interaction is being explored as a possible solution.

---

## Evaluation Progress

### Evaluation Focus

Both the prototypes are being evaluated to understand:

- Whether users understand the cooking lobby and session workflow.
- Whether users understand how tasks are assigned.
- Whether the task-swapping interaction makes sense.
- Whether users understand the shared progress view.
- Whether individual cooking instructions are clear.
- Whether hands-free interaction makes sense in the cooking context.
- Whether the "Help Others" interaction supports collaboration.
- Whether the kitchen-context concept is understandable.
- Which parts of the prototype require further refinement.

Source: [Prototype Evaluation](../evaluation/evaluation.md)

---

## Open Issues and Questions

The following issues remain under investigation:

- How should users find and invite friends to a cooking session?
- Should the "Find Friends" interaction use a map, a friend list, or another approach?
- How should initial cooking tasks be divided between participants?
- How much control should users have over automatically suggested task assignments?
- How should the system handle different kitchen layouts and physical constraints?
- How should voice interaction work when multiple people are speaking in the same kitchen?
- Which proposed features should be implemented and which should remain simulated?

---

## Current Prototype Development

### Currently Being Explored

- Shared cooking session
- Cooking lobby
- Meal selection
- Task assignment
- Individual cooking instructions
- Shared progress
- Task swapping
- Helping other participants
- Hands-free interaction

### Currently Simulated or Conceptual

- Kitchen scanning
- Physical kitchen arrangement recommendations
- Automated task generation
- Finding nearby friends

---

## 9. Team Contributions

| Team Member | Current Contribution |
| --- | --- |
| [Name] | [Contribution] |
| [Name] | [Contribution] |
| [Name] | [Contribution] |
| [Name] | [Contribution] |
| [Name] | [Contribution] |

---

## 10. Next Steps

- Conduct further high fidelity interactable prototype in Figma and evaluate it.
- Finalise the core interaction flow of the app.
- Determine which features are core to the proof-of-concept.
- Continue the initial development of the functional prototype in react.

---

## 11. Stand-up Outcome

This section will be updated after the Week 9 stand-up to record:

- Feedback received from teaching staff.
- Decisions made during the stand-up.
- Changes to the project direction.
- Issues identified.
- Agreed next steps.
- Responsibilities assigned to team members thereafter.