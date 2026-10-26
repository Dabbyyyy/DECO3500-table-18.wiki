
# Design Process Overview

**KTCHN — Collaborative Cooking for University Students**  
**DECO3500 Social & Mobile Computing | Team 18 | Semester 2, 2026**


## Project Artefacts

- [GitHub Repository](https://github.com/Dabbyyyy/DECO3500-table-18)
- [Prototype Source Code](https://github.com/Dabbyyyy/DECO3500-table-18/tree/main/t18-project-code)
- [Setup and Usage Guide](https://github.com/Dabbyyyy/DECO3500-table-18/blob/main/README.md)
- [Android APK](https://github.com/Dabbyyyy/DECO3500-table-18/blob/main/KTCHN.apk)
- [Tradeshow Conference Poster](https://github.com/Dabbyyyy/DECO3500-table-18/blob/main/docs/assets/tradeshow%20promo%20material/DECO3500%20A2%20Confrence%20Poster.png)
- [Tradeshow Brochures and Promotional Materials](https://github.com/Dabbyyyy/DECO3500-table-18/tree/main/docs/assets/tradeshow%20promo%20material)

---

## 1. Design Opportunity

KTCHN is a collaborative cooking application designed to help university students prepare meals together. Our initial research explored independent living, healthy eating, meal planning, and cultural food exchange. However, we identified a more specific challenge: students often struggle to coordinate responsibilities during shared cooking.

Common difficulties included unclear task assignments, uneven workloads, limited equipment, and accessing recipes with occupied hands.

**Our design opportunity:**

> How might we help university students coordinate cooking tasks and support each other while preparing a shared meal?

Our goal was to support collaboration without replacing natural face-to-face communication.

## 2. Research and User Insights

We conducted literature research and interviews to understand students' shared cooking experiences.

Our literature reviews highlighted cooking as both a practical and social activity. Drawing on Paay et al. and Grimes and Harper, we considered how technology could support cooperation without interrupting social interaction.

Our second interview round involved three participants and identified several challenges:

- Cooking responsibilities were often decided informally.
- Experienced cooks sometimes completed most of the work.
- Limited equipment affected coordination.
- Different cooking speeds made progress difficult to track.
- Using phone recipes was inconvenient with messy hands.

These findings encouraged us to prioritise task coordination, individual instructions, shared progress, and hands-free interaction rather than cultural exchange.

The small interview sample informed our design direction but did not represent all students.

## 3. Requirements and Design Theory

Based on our findings, we developed [experience requirements](https://github.com/Dabbyyyy/DECO3500-table-18/blob/main/docs/design/requirements.md) covering shared sessions, task management, individual instructions, group progress, hands-free interaction, and assistance between members.

Two collaborative computing concepts guided our approach:

- **Groupware Time-Space Matrix:** KTCHN supports same-place, same-time collaboration, where students cook together using separate devices.
- **3C Collaboration Model:** Communication, coordination, and cooperation are supported through shared meal decisions, task management, and progress awareness.

These concepts helped us design technology that supports existing teamwork.

## 4. Prototyping and Design Development

### Low-Fidelity Prototype

We created our initial prototype using OneNote to explore room joining, meal preferences, task selection, individual instructions, voice interaction, helping others, and group progress.

Some proposed features, including kitchen scanning and personalised voice recognition, were simulated during early evaluation.

[View Low-Fidelity Prototype](https://github.com/Dabbyyyy/DECO3500-table-18/blob/main/docs/design/table%2018%20low%20fi%20prototype.pdf)

**Figure 1 — Low-Fidelity Prototype**

<img width="817" height="597" alt="image" src="https://github.com/user-attachments/assets/4c71d075-729f-4aae-87fe-c4611f5a691a" />

*Figure 1. Early sketches exploring task selection, cooking instructions, and group progress.*

### High-Fidelity Prototype

We then developed higher-fidelity interface designs using Figma, improving navigation, readability, visual hierarchy, and consistency between screens.

**Figure 2 — High-Fidelity Prototype**

<img width="361" height="725" alt="image" src="https://github.com/user-attachments/assets/72a4bbab-d2ec-45eb-9b81-1a6d6d5dabc7" />

*Figure 2. High-fidelity interface designs showing KTCHN's main workflow.*

## 5. Evaluation and Design Iteration

We conducted internal walkthroughs with five team members on 15 and 18 September. These formative reviews helped us reconsider several design decisions.

Initially, we explored automatic task allocation with mutually approved swapping. The implementation instead supports initial task distribution, claiming, releasing, and reassignment.

We replaced personalised voice recognition with named voice helpers because individual voice training was technically challenging.

We also replaced a proposed nearby-friends map with room codes to simplify joining a shared cooking session.

These changes reflect how our design evolved through evaluation and technical considerations.

## 6. Working Prototype

Our prototype was developed using React, Firebase Realtime Database, and Capacitor for Android.

The main workflow includes:

1. Creating or joining a cooking room.
2. Entering individual cooking preferences.
3. Selecting a recommended meal.
4. Assigning or claiming cooking tasks.
5. Following individual cooking instructions.
6. Tracking group progress and helping others.
7. Completing the cooking session.

The recommendation system uses local recipe data and rule-based filtering. Firebase synchronises shared information across devices, while voice commands and text-to-speech support hands-free interaction.

**Figure 3 — Working Prototype**


<p align="center">
  <img width="400" src="https://github.com/user-attachments/assets/55269435-e205-4e80-a1ae-e09f660d38a6" alt="Task Setup" />
</p>

<p align="center">
  <img width="650" src="https://github.com/user-attachments/assets/e374aa0a-9da8-406a-91b2-5a75bbf0ac09" alt="Cooking Mode" />
</p>

<p align="center">
  <img width="650" src="https://github.com/user-attachments/assets/487ac50c-dfd3-499e-9c9a-2446a13d3c38" alt="Group Progress" />
</p>

<p align="center">
  <img width="400" src="https://github.com/user-attachments/assets/a989e6e0-ab73-4489-aeaf-e2d2b2de3575" alt="Meal Feed" />
</p>




*Figure 3. Implemented interfaces supporting task coordination and shared cooking progress.*

## 7. Tradeshow Evaluation

At the Week 12 tradeshow, we demonstrated KTCHN using the prototype, printed screens, kitchen utensils, model ingredients, and research posters.

We collected feedback from Teams 10, 11, 12, 13, 16, and 17.

Reviewers recognised the usefulness of task sharing and progress visibility. However, they questioned whether structured coordination improved social interaction and whether the shared meal feed was essential.

Other concerns included voice reliability, uneven cooking skills, late arrivals, and limited equipment. One reviewer reported a failed voice timer command.

**Figure 4 — Tradeshow Setup**

<img width="655" height="501" alt="image" src="https://github.com/user-attachments/assets/130e6152-09d6-45aa-9ff3-944d613472c2" />

*Figure 4. KTCHN's tradeshow demonstration with physical cooking props.*

This feedback highlighted that task completion does not necessarily demonstrate fairness or meaningful collaboration.

## 8. Limitations and Future Development

KTCHN has not been evaluated throughout a complete cooking session in a real kitchen.

Future testing should examine task fairness, communication, interruptions, voice reliability, and whether KTCHN improves coordination compared with ordinary conversation.

Ethical considerations include microphone consent, dietary information, accessibility, photographs, and social pressure from progress tracking.

Touchscreen alternatives remain important when voice interaction fails, while progress indicators should encourage assistance rather than judge slower members.

KTCHN therefore remains a proof-of-concept rather than a fully validated solution.

## 9. Team Contributions

| Team Member | Contributions |
|---|---|
| **Aaradheya** | Conducted literature research, developed Figma prototypes, and contributed to the poster and pitch. |
| **Ashley** | Analysed research findings, developed Figma prototypes, and contributed to the poster and pitch. |
| **Febriani Patricia** | Led app programming, developed frontend features, supported Firebase integration, conducted testing and UI improvements, and final design process wiki. |
| **JJ** | Conducted user interviews, contributed to app development, and documented the design process. |
| **Waii Hiin** | Conducted user interviews, contributed to app development, and supported collaborative feature implementation. |

All members participated in discussions, design decisions, and project refinement.


## 10. Supporting Documentation

Additional research, design materials, and evaluation evidence are available in our GitHub repository.

### Research
- [Literature Reviews](https://github.com/Dabbyyyy/DECO3500-table-18/tree/main/docs/research/literature%20review)
- [User Research and Interviews](https://github.com/Dabbyyyy/DECO3500-table-18/tree/main/docs/research/user%20research)
- [Interview Questions](https://github.com/Dabbyyyy/DECO3500-table-18/blob/main/docs/research/user%20research/Interview%20Questions%20for%20Domain%20%28OLD%29.docx)
- [Research References](https://github.com/Dabbyyyy/DECO3500-table-18/blob/main/docs/research/references.md)

### Design Development
- [Experience Requirements](https://github.com/Dabbyyyy/DECO3500-table-18/blob/main/docs/design/requirements.md)
- [Low-Fidelity Prototype](https://github.com/Dabbyyyy/DECO3500-table-18/blob/main/docs/design/table%2018%20low%20fi%20prototype.pdf)
- [Groupware Time-Space Matrix](https://github.com/Dabbyyyy/DECO3500-table-18/blob/main/docs/assets/images/Groupware%20time%20space%20matrix.png)
- [3C Collaboration Model](https://github.com/Dabbyyyy/DECO3500-table-18/blob/main/docs/assets/images/3C%20MODEL.png)

### Evaluation and Ethics
- [Evaluation Documentation](https://github.com/Dabbyyyy/DECO3500-table-18/blob/main/docs/research/user%20research/evaluation.md)
- [Ethical Considerations Wiki](https://github.com/Dabbyyyy/DECO3500-table-18/wiki/Ethical-Considerations)

### Stand-Up and Meeting Records
- [Meeting Notes — 21 August](https://github.com/Dabbyyyy/DECO3500-table-18/blob/main/docs/assets/standup%20notes/DECO3500%20Meeting%20Notes%2021.8.docx)
- [Meeting Notes — 6 September](https://github.com/Dabbyyyy/DECO3500-table-18/blob/main/docs/assets/standup%20notes/DECO3500%20Meeting%20Notes%2006.09.docx)
- [Meeting Notes — 24 October](https://github.com/Dabbyyyy/DECO3500-table-18/blob/main/docs/assets/standup%20notes/DECO3500%20Meeting%20Notes%2024.10.docx)

### Prototype and Promotional Materials
- [Application Source Code](https://github.com/Dabbyyyy/DECO3500-table-18/tree/main/t18-project-code)
- [Android APK](https://github.com/Dabbyyyy/DECO3500-table-18/blob/main/KTCHN.apk)
- [Conference Poster](https://github.com/Dabbyyyy/DECO3500-table-18/blob/main/docs/assets/tradeshow%20promo%20material/DECO3500%20A2%20Confrence%20Poster.png)
- [Tradeshow Promotional Materials](https://github.com/Dabbyyyy/DECO3500-table-18/tree/main/docs/assets/tradeshow%20promo%20material)

---

## Conclusion

KTCHN evolved from a broad exploration of student cooking habits into a collaborative application focused on task coordination, shared awareness, and hands-free interaction.

Research, prototyping, evaluation, and implementation helped refine our design and identify its limitations. Further real-kitchen testing is needed to understand how effectively KTCHN supports fair and meaningful collaboration.
