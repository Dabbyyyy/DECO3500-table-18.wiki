
# Design Process Overview

**KTCHN — Collaborative Cooking for University Students**  
**DECO3500 | Team 18 | Semester 2, 2026**

## Project Artefacts

- [GitHub Repository](https://github.com/Dabbyyyy/DECO3500-table-18)
- [Application Source Code](https://github.com/Dabbyyyy/DECO3500-table-18/tree/main/t18-project-code)
- [Setup and Usage Guide](https://github.com/Dabbyyyy/DECO3500-table-18/blob/main/t18-project-code/README.md)
- [Android APK](https://github.com/Dabbyyyy/DECO3500-table-18/blob/main/KTCHN.apk)
- [Tradeshow Poster and Promotional Materials](https://github.com/Dabbyyyy/DECO3500-table-18/tree/main/docs/assets/tradeshow%20promo%20material)

---

## 1. Design Opportunity

KTCHN is a collaborative cooking application designed to help university students coordinate meal preparation in shared kitchens.

Initially, we explored independent living, healthy eating, meal planning, and cultural food exchange. However, our research revealed a more specific challenge: students often struggle to organise responsibilities when cooking together.

Common issues included unclear task assignments, uneven workloads, limited equipment, and difficulty accessing recipes with occupied hands.

**Our design question:**

> How might we help university students coordinate cooking responsibilities and support each other while preparing a meal together?

Our goal was to improve coordination while maintaining natural face-to-face interaction.

## 2. Research and User Insights

Our literature research explored cooking as both a practical and social activity. Drawing on Paay et al. and Grimes and Harper, we considered how technology could support cooperation without interrupting social interaction.

We also conducted user interviews, including a second round involving three participants.

| Research Finding | Design Response |
|---|---|
| Cooking responsibilities were unclear | Task assignment and claiming |
| Experienced cooks completed more work | Task reassignment and assistance |
| Members worked at different speeds | Shared progress tracking |
| Phone recipes were difficult to use while cooking | Voice commands and text-to-speech |
| Food preferences varied | Individual cooking preferences |
| Equipment availability affected coordination | Equipment selection |

These findings shifted our focus from general cooking experiences to practical collaboration.

Our interview sample was small, so the findings informed our design rather than representing all university students.

## 3. Requirements and Design Theory

We developed [experience requirements](https://github.com/Dabbyyyy/DECO3500-table-18/blob/main/docs/design/requirements.md) covering shared cooking sessions, task coordination, individual instructions, group awareness, hands-free interaction, assistance, and kitchen constraints.

Two concepts guided our design:

**Groupware Time-Space Matrix:** KTCHN supports same-place, same-time collaboration, where students cook together while using separate devices.

**3C Collaboration Model:** Communication occurs through discussion and help requests, coordination through task assignments and progress tracking, and cooperation through preparing a shared meal.

These concepts helped us design an application that supports existing teamwork rather than replacing it.

## 4. Prototyping and Design Development

### 4.1 Low-Fidelity Prototype

We created an initial OneNote prototype exploring room joining, meal preferences, task selection, Cooking Mode, voice interaction, and group progress.

Some features, including kitchen scanning and personalised voice recognition, were simulated during early development.

**Figure 1 — Low-Fidelity Prototype**

<img width="596" alt="Low-fidelity prototype" src="https://github.com/user-attachments/assets/be4752b7-4945-42a1-b043-ef06f8a8f841" />

*Figure 1. Early sketches exploring task selection, Cooking Mode, and Group Progress.*

[View Full Low-Fidelity Prototype](https://github.com/Dabbyyyy/DECO3500-table-18/blob/main/docs/design/table%2018%20low%20fi%20prototype.pdf)

### 4.2 High-Fidelity Prototype

We developed our designs further in Figma, improving navigation, readability, visual consistency, and the cooking workflow.

[View Our Figma Prototype](https://www.figma.com/design/3OTwrEJZ7nNwccutJz0rSv/Table-18?node-id=0-1&p=f)

## 5. Evaluation and Design Iteration

We conducted internal walkthroughs with five team members on 15 and 18 September. These formative evaluations helped us identify usability issues and reconsider technically ambitious features.

| Initial Design | Final Decision | Reason |
|---|---|---|
| Nearby-friends map | Room-code joining | Simpler group connection |
| Mutual approval for task swapping | Direct task reassignment | Greater flexibility |
| Personalised voice recognition | Named voice helpers | More practical implementation |
| Automatic kitchen scanning | Manual equipment selection | Reduced technical complexity |

These changes allowed us to maintain the main collaborative cooking experience while considering usability and implementation constraints.

## 6. Working Prototype

KTCHN was developed using React, Firebase Realtime Database, and Capacitor for Android.

The main workflow includes:

1. **Room Joining:** Create or join a shared cooking session.
2. **Preferences:** Enter individual food preferences.
3. **Meal Selection:** Choose from recommended recipes.
4. **Task Setup:** Assign, claim, or reassign responsibilities.
5. **Cooking Mode:** Follow individual step-by-step instructions.
6. **Group Progress:** Track progress and request or offer help.
7. **Completion:** Finish the cooking session and interact with the shared meal feed.

Firebase synchronises shared cooking information across devices. Recipe recommendations use local data with rule-based filtering and scoring, while voice commands and text-to-speech support hands-free interaction.

[View Application Source Code](https://github.com/Dabbyyyy/DECO3500-table-18/tree/main/t18-project-code)

## 7. Tradeshow Evaluation

We demonstrated KTCHN at the Week 12 tradeshow using our prototype, printed interface screens, kitchen utensils, model ingredients, and research posters.

**Figure 2 — Tradeshow Setup**

<img width="600" alt="KTCHN tradeshow setup" src="https://github.com/user-attachments/assets/20989c01-30e1-49e7-8ba8-cd6c4fe61f1b" />

*Figure 2. Our tradeshow demonstration combined the digital prototype with physical cooking props.*

We collected feedback from Teams 10, 11, 12, 13, 16, and 17.

Reviewers recognised the usefulness of task sharing and progress visibility. However, they also questioned whether structured tasks improved social interaction and whether the shared meal feed supported our main design goal.

Additional concerns included voice reliability, different cooking abilities, late arrivals, and limited equipment. One reviewer experienced a failed voice timer command.

This feedback highlighted that working features do not necessarily demonstrate fair workloads or improved collaboration.

## 8. Limitations and Future Development

Our prototype has not been evaluated throughout a complete cooking session in a real kitchen.

Current limitations include voice recognition reliability, task fairness, equipment constraints, and uncertainty about how the application affects natural communication.

Future evaluation should involve students cooking together using separate devices, with observations and interviews examining coordination, workload, interruptions, and group interaction.

We also considered privacy, microphone consent, accessibility, dietary safety, and social pressure from progress tracking.

Further details are available in our [Ethical Considerations Wiki](https://github.com/Dabbyyyy/DECO3500-table-18/wiki/Ethical-Considerations).

## 9. Team Contributions

| Team Member | Contributions |
|---|---|
| **Aaradheya** | Literature research, Figma prototyping, poster and pitch |
| **Ashley** | Research analysis, Figma prototyping, poster and pitch |
| **Febriani Patricia** | App programming lead, frontend development, Firebase integration, testing, final design process and ethic WIKI  |
| **JJ** | User interviews, application development and design process documentation |
| **Waii Hiin** | User interviews, application development and collaborative features |

All members contributed to discussions, design decisions, and project refinement.

## Supporting Documentation

### Research
- [Literature Reviews](https://github.com/Dabbyyyy/DECO3500-table-18/tree/main/docs/research/literature%20review)
- [User Research and Interviews](https://github.com/Dabbyyyy/DECO3500-table-18/tree/main/docs/research/user%20research)
- [Research References](https://github.com/Dabbyyyy/DECO3500-table-18/blob/main/docs/references.md)

### Design and Evaluation
- [Experience Requirements](https://github.com/Dabbyyyy/DECO3500-table-18/blob/main/docs/design/requirements.md)
- [Low-Fidelity Prototype](https://github.com/Dabbyyyy/DECO3500-table-18/blob/main/docs/design/table%2018%20low%20fi%20prototype.pdf)
- [Evaluation Documentation](https://github.com/Dabbyyyy/DECO3500-table-18/blob/main/docs/research/user%20research/evaluation.md)
- [Meeting and Stand-Up Records](https://github.com/Dabbyyyy/DECO3500-table-18/tree/main/docs/assets/standup%20notes)

### Implementation and Promotion
- [Application README](https://github.com/Dabbyyyy/DECO3500-table-18/blob/main/t18-project-code/README.md)
- [Android APK](https://github.com/Dabbyyyy/DECO3500-table-18/blob/main/KTCHN.apk)
- [Tradeshow Materials](https://github.com/Dabbyyyy/DECO3500-table-18/tree/main/docs/assets/tradeshow%20promo%20material)

---

## Conclusion

KTCHN evolved from exploring general student cooking experiences into a collaborative application focused on task coordination, shared awareness, and hands-free interaction.

Research, prototyping, and evaluation helped us refine our design. Further testing is needed to determine how effectively KTCHN supports fair and meaningful collaboration in real kitchens.
