
# Design Process Overview

## 1. Introduction

**ktchn** is a collaborative cooking application developed by Table 18 for DECO3500 at the University of Queensland.

Our project explores how interactive technology can help university students coordinate cooking activities when preparing meals together in a shared kitchen.

Throughout the semester, we used research, interviews, prototyping, implementation, and evaluation to develop our design. Our main focus gradually shifted from general cooking habits to the specific challenges of **organising responsibilities, following instructions, and supporting each other during cooking**.

This page outlines our design process, key decisions, feedback, and lessons learned.

---

## 2. Identifying the Problem

### Initial Design Opportunity

We initially explored several issues related to university students and cooking:

- Adjusting to independent living.
- Developing healthier eating habits.
- Planning and preparing shared meals.
- Learning about different cultures through food.
- Coordinating cooking activities with other people.

After reviewing our research and interview findings, we decided to focus on **collaborative cooking coordination**.

### Our Main Problem

When students cook together, they may experience difficulties such as:

- Not knowing who is responsible for each task.
- Having one experienced cook do most of the work.
- Struggling to follow instructions while their hands are occupied.
- Sharing limited kitchen space and equipment.
- Not knowing when another group member needs assistance.

These challenges helped us identify an opportunity to support existing communication and teamwork rather than replace them.

### Our Design Goal

> How might we help university students coordinate cooking responsibilities and support each other while preparing a meal together?

Our goal was to make collaborative cooking more organised, accessible, and enjoyable without making the application the centre of the social experience.

---

## 3. Research and User Interviews

### 3.1 Literature Research

Our early research helped us understand cooking as both a practical and social activity.

Aaradheya's research explored the transition to independent living, cooking difficulties, and opportunities for students to learn from their friends.

Febriani's research focused on the social experience of cooking, including communication, cooperation, and physical interaction in shared kitchens.

Drawing on Paay et al. and Grimes and Harper, we considered how technology could support social cooking without interrupting the natural interaction between participants.

**Key takeaway:** Our application needed to provide useful coordination support while allowing users to continue communicating naturally.

### 3.2 User Interviews

We conducted interviews to understand how students currently cook together and what challenges they experience.

Our second round of interviews was synthesised across three participants.

| Research Finding | Design Implication |
|---|---|
| Cooking roles were often decided informally | Provide clearer task responsibilities |
| Experienced cooks sometimes completed more work | Support task distribution and reassignment |
| Limited kitchen equipment affected coordination | Consider available equipment during planning |
| Group members worked at different speeds | Provide shared progress visibility |
| Using phone recipes was difficult with messy hands | Explore hands-free interaction |
| Different food preferences affected meal choices | Include individual cooking preferences |

Although cultural food exchange was mentioned, it was not identified as a major unmet need in these interviews.

This encouraged us to focus on practical coordination during cooking rather than making cultural exchange our primary feature.

**Research limitation:** Our interview sample was small, so the findings informed our design direction rather than representing every university student's experience.

### 3.3 Experience Requirements

Based on our research, we developed experience requirements to guide the design.

Our application should:

1. Allow multiple students to participate in a shared cooking session.
2. Help users establish cooking responsibilities.
3. Support adjustments to task assignments.
4. Provide visibility of individual and group progress.
5. Give each member instructions relevant to their tasks.
6. Support hands-free access to cooking instructions.
7. Allow members to request or offer assistance.
8. Consider physical kitchen constraints, including space and equipment.

These requirements became the foundation for our prototypes and implementation.

---

## 4. Design Theories and Concepts

We used concepts from collaborative interaction design to understand how ktchn could support teamwork.

### Groupware Time-Space Matrix

ktchn primarily supports **same-place, same-time collaboration**.

Group members cook together in the same kitchen while interacting with the application on their own devices.

The application supports coordination, but the actual cooking and communication still happen in the physical environment.

### The 3C Collaboration Model

The 3C model helped us consider three important aspects of collaborative cooking.

| Concept | Application in ktchn |
|---|---|
| Communication | Members discuss meals, responsibilities, and assistance |
| Coordination | The app supports task assignments and cooking progress |
| Cooperation | Members prepare the same meal and help each other complete tasks |

**Awareness** connects these activities through the Group Progress feature, which allows members to understand what others are doing.

These concepts helped us design a system that supports teamwork rather than simply displaying a recipe.

---

## 5. Early Design and Prototyping

### 5.1 Low-Fidelity Prototype

We initially developed a low-fidelity prototype using OneNote.

The prototype explored the overall cooking journey, including:

- Creating and joining a cooking group.
- Selecting meal preferences.
- Choosing or claiming tasks.
- Following individual cooking instructions.
- Using voice controls.
- Helping other group members.
- Viewing shared progress.

At this stage, some interactions, including kitchen scanning and personalised voice controls, were simulated rather than implemented.

The low-fidelity prototype helped us identify gaps between screens and understand how users would move through the cooking process.

**Figure 1 — Low-Fidelity Prototype**

<img width="596" height="482" alt="image" src="https://github.com/user-attachments/assets/be4752b7-4945-42a1-b043-ef06f8a8f841" />

*Early sketches showing task selection, Cooking Mode, and Group Progress. These represent an initial concept rather than the final interface.*

### 5.2 Moving to Figma

After exploring the initial workflow, we developed the interaction and visual design in Figma.

This allowed us to improve:

- Navigation between screens.
- Visual hierarchy and readability.
- Task selection and assignment.
- Cooking instruction layouts.
- Group progress presentation.
- Consistency between components.

The Figma prototype helped us communicate the design more clearly and prepare for implementation.

[View Our Figma Prototype](https://www.figma.com/design/3OTwrEJZ7nNwccutJz0rSv/Table-18?node-id=0-1&p=f)

---

## 6. Prototype Evaluation and Design Iteration

We conducted internal walkthroughs with five team members on **15 and 18 September**.

These evaluations were informed by our interviews and literature research.

They were formative internal reviews, not independent usability tests.

### Key Design Decisions

| Initial Idea or Issue | Design Decision | Reason |
|---|---|---|
| Users needed to negotiate responsibilities before cooking | Introduce initial task allocation | Reduce confusion at the start of cooking |
| Users might want different responsibilities | Explore task swapping and reassignment | Preserve flexibility and user choice |
| Personalised voice recognition was technically ambitious | Use selectable, named voice helpers | Make voice interaction more practical to implement |
| The joining process was unclear | Explore a nearby-friends map | Help users understand how to connect with others |

Not all early ideas were included in the final implementation.

For example, the nearby-friends map was replaced with a simpler room-code system, and the proposed mutually approved task-swapping process became a more direct task reassignment approach.

These changes reflect how our design evolved as we considered usability and technical feasibility.

---

## 7. Developing the Working Prototype

After evaluating our early designs, we developed ktchn as a React application with Firebase Realtime Database and an Android build.

### 7.1 Main Application Workflow

The current prototype follows this general journey:

1. **Create or Join Room** — Users create a shared cooking session or join using a room code.
2. **Cooking Preferences** — Members enter their individual food preferences.
3. **Meal Selection** — The group reviews recommended meals and selects a recipe.
4. **Task Setup** — Cooking responsibilities are assigned or claimed.
5. **Cooking Mode** — Each member follows their individual cooking instructions.
6. **Group Progress** — Members check progress and request or offer assistance.
7. **Cooking Completion** — Members finish their assigned tasks and complete the session.
8. **Shared Meal Feed** — Users can interact with completed meal posts.

### 7.2 Key Implementation Decisions

| Feature | Implementation |
|---|---|
| Shared cooking sessions | Room codes and Firebase synchronisation |
| Meal recommendations | Local recipe database with rule-based filtering and scoring |
| Cooking responsibilities | Task assignment, claiming, releasing, and reassignment |
| Individual instructions | Step-by-step Cooking Mode |
| Group awareness | Shared progress and help requests |
| Hands-free interaction | Named voice commands and text-to-speech |
| Kitchen constraints | Equipment selection |
| Android prototype | React application packaged using Capacitor |

### 7.3 Changes from Earlier Designs

During implementation, we adjusted several features.

**Room Joining**

We replaced the proposed nearby-friends map with room codes because they provide a more straightforward way to connect devices within a cooking group.

**Task Assignment**

The current system supports initial task distribution and allows users to claim, release, or reassign tasks.

This is different from our earlier idea of requiring mutual approval for every swap.

**Kitchen Equipment**

Instead of automatically scanning the kitchen, users can indicate available equipment.

This makes kitchen constraints easier to represent within the prototype.

**Voice Interaction**

Users can navigate cooking instructions using named voice commands, with touchscreen controls available as an alternative.

However, voice recognition and timer commands still have reliability limitations.

These decisions helped us maintain the main collaborative cooking workflow while working within the project's development constraints.

---

## 8. Tradeshow Evaluation and Feedback

We presented ktchn at the DECO3500 tradeshow using our prototype, printed interface screens, kitchen utensils, model ingredients, and research posters.

The physical props helped communicate how the application would be used in a shared cooking environment.

**Figure 2 — Tradeshow Setup**

<img width="692" height="515" alt="image" src="https://github.com/user-attachments/assets/20989c01-30e1-49e7-8ba8-cd6c4fe61f1b" />

*Our tradeshow setup combined the digital prototype with cooking-related props to demonstrate the intended experience.*

### Feedback Received

Our evaluation record included feedback from Teams **10, 11, 12, 13, 16, and 17**.

| Feedback Theme | What We Learned |
|---|---|
| Task sharing | Reviewers recognised the value of clearer responsibilities |
| Group progress | Progress visibility was seen as a useful coordination feature |
| Social interaction | Reviewers questioned whether structured tasks encouraged meaningful interaction |
| Shared meal feed | Some questioned its relationship to the main cooking experience |
| Real-time synchronisation | Reviewers wanted clearer demonstrations of updates across devices |
| Voice interaction | Reliability remained a concern, including a failed voice timer command |
| Kitchen constraints | Late arrivals, different skill levels, flat batteries, and shared equipment needed consideration |

### Reflection on Feedback

The tradeshow helped us identify the difference between demonstrating a working feature and proving that it improves the cooking experience.

For example, showing task assignments does not automatically mean the workload is fair.

Similarly, displaying group progress does not necessarily mean everyone feels supported or included.

This feedback encouraged us to think more critically about how the application would work during a real cooking session.

---

## 9. Design Challenges and Limitations

### 9.1 Balancing Structure and Flexibility

One of our main design challenges was deciding how much structure the app should provide.

Task assignment can make responsibilities clearer, but cooking is not always predictable.

Members may have different skill levels, complete tasks at different speeds, or need assistance.

Our current initial task distribution does not measure fairness based on cooking ability or actual workload.

Although reassignment provides flexibility, further evaluation is needed to understand how groups negotiate responsibilities.

### 9.2 Voice Recognition Reliability

Voice interaction is useful when users have occupied hands.

However, background noise, different accents, and device limitations can affect recognition.

Our prototype provides touchscreen controls as an alternative, but the voice interaction still needs further improvement.

### 9.3 Physical Kitchen Constraints

Real kitchens have limited space, equipment, and working surfaces.

Our prototype considers available equipment, but it has not been fully evaluated during an entire real cooking session.

### 9.4 Social Interaction

Our intention was to support communication rather than replace it.

However, we still need to understand whether ktchn improves collaboration compared with students simply discussing responsibilities without an app.

This remains an important question for future evaluation.

---

## 10. Ethical Considerations

We also considered ethical issues that could affect the experience of collaborative cooking.

These include:

- **Privacy:** Protecting user information and cooking preferences.
- **Microphone consent:** Making voice interaction optional and understandable.
- **Accessibility:** Providing touchscreen alternatives to voice commands.
- **Task fairness:** Avoiding assumptions that an equal number of tasks means equal effort.
- **Food safety:** Making dietary and ingredient information clear.
- **Social pressure:** Ensuring progress tracking encourages assistance rather than judging slower members.
- **Shared content:** Considering privacy and consent when sharing meal posts.

These considerations influenced our design decisions and identified areas for further improvement.

For more information, see our [Ethical Considerations Wiki](https://github.com/Dabbyyyy/DECO3500-table-18/wiki/Ethical-Considerations).

---

## 11. Future Development and Evaluation

Our main priority for future development is to evaluate ktchn during a complete cooking session in a real shared kitchen.

A future study could involve students cooking together using separate devices and comparing the experience with their usual coordination methods.

We would like to investigate:

- Whether task assignment reduces confusion.
- Whether group members feel their responsibilities are fair.
- How often users need to request assistance.
- Whether voice commands work reliably during cooking.
- How equipment and kitchen space affect collaboration.
- Whether progress visibility feels supportive or creates pressure.
- Whether ktchn improves social interaction or introduces unnecessary interruptions.

Observation and follow-up interviews could help us understand these issues.

**This real-kitchen study is proposed future work and has not yet been completed.**

---

## 12. Team Contributions

The project involved contributions from different team members across research, design, development, and evaluation.

| Area | Contributors |
|---|---|
| User interviews | JJ and Waii Hiin |
| Research analysis | Ashley, Aaradheya, and Febriani Patricia |
| Figma prototyping | Ashley and Aaradheya |
| Poster and pitch preparation | Ashley and Aaradheya |
| Application development | Febriani Patricia, JJ, and Waii Hiin |
| Testing | Febriani Patricia |
| Design process overview | JJ |

The team collaborated throughout the semester to develop and refine ktchn.

---

## 13. Supporting Documentation

The following materials provide further information about our research, design decisions, and implementation.

### Research
- Literature research summaries.
- Second-round interview analysis.
- Research readings and references.

### Design Development
- Experience requirements.
- OneNote low-fidelity prototype.
- Figma designs.
- Week 9 progress documentation.

### Evaluation
- Prototype evaluation.
- Tradeshow feedback.
- Ethical considerations.

### Implementation
- [GitHub Repository](https://github.com/Dabbyyyy/DECO3500-table-18)
- [Application README](https://github.com/Dabbyyyy/DECO3500-table-18/blob/main/t18-project-code/README.md)
- [Android APK](https://github.com/Dabbyyyy/DECO3500-table-18/blob/main/KTCHN.apk)

---

## Conclusion

Our design process began with a broad exploration of student cooking habits and gradually developed into a more focused collaborative cooking application.

Through research, prototyping, implementation, and evaluation, we identified opportunities to support task coordination, individual instructions, hands-free interaction, and shared progress.

The current prototype demonstrates these ideas through a connected cooking experience. However, further testing is required to determine how effectively ktchn supports fairness, communication, and collaboration during real cooking activities.

Our project highlights the importance of designing technology that supports existing social interaction rather than unnecessarily replacing it.
