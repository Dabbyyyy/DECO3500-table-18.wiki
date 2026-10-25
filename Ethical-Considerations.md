# Ethical Considerations

## Overview

Since ktchn is designed to help students cook together, we need to consider more than just how the app works. We also need to think about how it affects users, especially when it comes to privacy, accessibility, safety, and fairness.

Our app includes features such as real-time group progress, task assignments, voice commands, recipe recommendations, and a shared meal feed. While these features aim to make collaborative cooking easier, they also introduce some ethical concerns that need to be considered.

This page explains the main ethical issues we identified, how we considered them in our design, and what could be improved in future development.

---

## 1. User Privacy and Data Protection

### Ethical Concern

ktchn uses Firebase Realtime Database to keep information updated between group members. This includes users' names, cooking preferences, assigned tasks, and cooking progress.

Although most of this information is not highly sensitive, some details, such as dietary requirements, could reveal personal information about someone's health, religion, or lifestyle.

We need to make sure that users' information is handled responsibly and is not unnecessarily shared with others.

### Design Considerations

- Only collect information that is needed for the cooking experience.
- Avoid asking users for unnecessary personal details.
- Use room codes so users can join specific cooking groups.
- Consider who should be able to access shared group information.
- Avoid keeping user information longer than necessary.

### Future Improvements

Although Firebase allows us to synchronise information between devices, we still need to make sure the data is properly protected.

In future development, we would review Firebase security rules, improve access controls, and consider automatically deleting old cooking sessions.

---

## 2. Voice Recognition and User Consent

### Ethical Concern

One of ktchn's main features is the voice cooking assistant, which allows users to interact with the app while cooking.

This can be useful when users have messy hands or are busy preparing ingredients. However, using voice recognition also raises privacy concerns because the app needs access to the device's microphone.

Users should understand when the microphone is being used and have control over whether they want to use voice commands.

### Design Considerations

- Ask for microphone permission before using voice recognition.
- Provide a microphone button so users can activate voice commands.
- Allow users to use touchscreen controls instead of voice commands.
- Avoid collecting or storing voice recordings unnecessarily.
- Make it clear when voice recognition is active.

### Current Limitations and Future Improvements

Voice recognition is still being developed, and some commands do not work consistently. For example, voice commands for starting, pausing, resuming, or resetting the cooking timer are not fully functional.

In future development, we would improve voice recognition accuracy, provide clearer feedback when the microphone is listening, and make sure users understand how their voice input is processed.

---

## 3. Accessibility and Inclusive Design

### Ethical Concern

Not everyone has the same cooking experience, technical knowledge, or physical abilities. Some users may also have difficulty using voice commands because of their accent, speech difficulties, or background noise.

Since ktchn is designed for collaborative cooking, we want the app to be accessible to different users rather than relying on only one way of interacting with it.

### Design Considerations

- Provide both voice commands and touchscreen controls.
- Use simple and clear cooking instructions.
- Keep the interface easy to understand.
- Use readable text and appropriate colour contrast.
- Break cooking instructions into smaller steps.
- Allow users to repeat instructions when needed.

### Future Improvements

Although we have considered accessibility in our design, more testing would be needed to understand how well the app works for different users.

Future improvements could include better voice recognition for different accents, larger interactive buttons, and further accessibility testing.

---

## 4. Fairness in Task Assignment

### Ethical Concern

One of the main problems we identified in collaborative cooking is that responsibilities are not always divided equally.

Sometimes one person ends up doing most of the cooking while others are unsure what they should be doing. However, simply assigning tasks does not always mean the workload is fair, especially when some tasks are more difficult or take longer than others.

### Design Considerations

- Clearly show which tasks are assigned to each group member.
- Provide individual cooking instructions.
- Allow users to request help when they are struggling.
- Encourage group members to support each other.
- Consider different cooking abilities and preferences when assigning tasks.

### Future Improvements

Our current task assignment system helps organise responsibilities, but it does not guarantee that everyone receives an equal workload.

In future development, we could improve the system by considering task difficulty, estimated completion time, and each member's cooking experience. We could also allow users to reassign tasks more easily during cooking.

---

## 5. Physical Safety in the Kitchen

### Ethical Concern

Unlike a typical mobile app, ktchn is used in a kitchen where users may be handling knives, hot pans, boiling water, and other cooking equipment.

If the app requires too much attention or provides unclear instructions, it could distract users from what they are doing and potentially create safety risks.

This is one of the reasons we wanted to explore hands-free interactions through the voice cooking assistant.

### Design Considerations

- Keep cooking instructions short and easy to follow.
- Reduce unnecessary screen interactions during cooking.
- Provide voice assistance to support hands-free use.
- Allow users to follow instructions at their own pace.
- Encourage communication when group members are sharing kitchen equipment.
- Avoid making users feel pressured to complete tasks too quickly.

### Current Limitations and Future Improvements

Although ktchn includes a cooking timer, its voice-controlled functions are not fully working yet. Users can still manage the timer through the on-screen controls.

In future development, we would improve the reliability of voice commands, add clearer safety reminders, and conduct more testing in actual cooking situations to identify possible distractions or risks.

---

## 6. Dietary Requirements and Food Safety

### Ethical Concern

ktchn allows users to select cooking preferences and dietary requirements when choosing a meal.

However, recipe recommendations may not always be suitable for everyone. This is particularly important for users with allergies, food intolerances, or strict dietary requirements.

Incorrect ingredient information could potentially put users at risk if they rely entirely on the app's recommendations.

### Design Considerations

- Allow users to specify dietary requirements.
- Consider these preferences when recommending meals.
- Present recipe information clearly.
- Encourage users to check ingredients before cooking.
- Avoid assuming that every recommended recipe is safe for all group members.

### Future Improvements

In future development, we could improve how dietary requirements are checked against recipe ingredients.

We could also add clearer allergen warnings and provide more information about possible ingredient substitutions or cross-contamination risks.

---

## 7. Recipe Recommendations and User Choice

### Ethical Concern

ktchn provides recipe recommendations based on the group's cooking preferences, dietary requirements, and cooking difficulty.

However, the recommended recipes may not always match everyone's preferences. For example, a suggested meal might not suit a member's dietary requirements or might be too difficult for the group's cooking experience.

Because of this, we need to make sure users can review the recommendations and make their own decisions rather than relying entirely on the app.

### Design Considerations

- Allow users to review recommended recipes before selecting one.
- Consider group members' cuisine preferences and dietary requirements.
- Provide clear recipe information to help users make decisions.
- Treat recommendations as suggestions rather than guaranteed matches.
- Allow the group to choose which meal they want to cook.

### Future Improvements

We would like to improve the accuracy of recipe recommendations, especially when matching different dietary requirements, cuisine preferences, and cooking difficulty.

Future development could also include better ingredient filtering, clearer explanations of why certain recipes are recommended, and more options for users to adjust their preferences if the suggested meals are not suitable.

---

## 8. Social Interaction and Group Awareness

### Ethical Concern

The Group Progress feature allows users to see what other members are doing and how much of their cooking task they have completed.

While this can improve communication and coordination, it could also make some users feel pressured if they are progressing more slowly than others.

We do not want the app to make cooking feel like a competition or make less experienced cooks feel uncomfortable.

### Design Considerations

- Focus on teamwork rather than individual performance.
- Avoid ranking users based on how quickly they complete tasks.
- Allow users to request help without feeling judged.
- Make group progress visible to improve coordination.
- Encourage users to support members who need assistance.

### Future Improvements

We could improve how progress is displayed so it focuses more on what the group needs to complete together, rather than how quickly each individual is working.

We could also introduce more supportive notifications when someone needs help.

---

## 9. Shared Meal Feed and User-Generated Content

### Ethical Concern

ktchn includes a shared meal feed where users can post their completed meals, add captions, give ratings, and interact through likes and comments.

Although this feature is intended to make the experience more social and enjoyable, it also raises concerns about privacy, consent, and inappropriate content.

For example, users might tag other group members without asking them or leave comments that make someone uncomfortable.

### Design Considerations

- Encourage respectful interactions between users.
- Consider consent when tagging group members.
- Avoid sharing unnecessary personal information.
- Consider who can view posts and comments.
- Allow users to have control over their shared content.

### Future Improvements

Since ktchn is still a university prototype, the shared meal feed would need additional privacy and moderation features before being used by a larger audience.

Future improvements could include reporting inappropriate content, removing posts or comments, and giving users more control over who can see their content.

---

## 10. Ethical Considerations During User Testing

Ethical considerations are also important when testing ktchn with participants.

Since our project focuses on how people interact during collaborative cooking, we need to make sure participants feel comfortable and understand what they are being asked to do.

The main considerations include:

- **Informed Consent:** Participants should understand the purpose of the testing and agree to take part.
- **Voluntary Participation:** Participants should be able to stop participating at any time.
- **Privacy:** Personal information and feedback should be handled responsibly.
- **Respect:** Participants should not be judged based on their cooking experience or technical abilities.
- **Physical Safety:** Testing activities should consider the risks of using cooking equipment.
- **Accurate Reporting:** Feedback should be reported fairly, including both positive and negative findings.

These considerations help make sure that our evaluation process is respectful and does not put unnecessary pressure on participants.

---

## 11. Summary of Ethical Priorities

| Ethical Consideration | Design Response | Future Development |
|---|---|---|
| **Privacy and Security** | Use room codes and only collect necessary information | Improve Firebase security, access controls, and data deletion |
| **Voice Recognition** | Provide microphone controls and touchscreen alternatives | Improve voice accuracy, user consent, and timer commands |
| **Accessibility** | Use clear instructions and multiple interaction methods | Conduct more accessibility testing |
| **Fair Task Assignment** | Show individual responsibilities and allow help requests | Improve task distribution and reassignment |
| **Kitchen Safety** | Provide simplified instructions and manual timer controls | Improve hands-free interactions and safety features |
| **Dietary Safety** | Consider dietary preferences when recommending meals | Add allergen warnings and improve ingredient checking |
| **Recipe Recommendations** | Allow users to review recipes and make their own choices | Improve recommendation accuracy, ingredient filtering, and preference matching |
| **Group Awareness** | Show shared progress and allow users to offer help | Improve supportive feedback and reduce pressure |
| **Shared Meal Feed** | Support meal sharing and group interactions | Add moderation, consent, and privacy controls |

---

## Conclusion

Overall, the main ethical considerations for ktchn are privacy, accessibility, fairness, and safety. Since the app is designed to support people cooking together, we need to make sure it does not create additional problems, such as unfair task distribution, privacy risks, or unnecessary distractions in the kitchen.

Throughout the design process, we tried to address these concerns by providing clear task instructions, shared progress tracking, help requests, and different ways for users to interact with the app.

However, there are still areas that need improvement, particularly voice recognition, data protection, accessibility, and food safety. These would be important priorities for future development to make ktchn more reliable, inclusive, and suitable for wider use.