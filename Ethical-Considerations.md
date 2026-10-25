# Ethical Considerations

## Overview

ktchn is a collaborative cooking application designed to help university students coordinate cooking tasks, communicate with group members, and follow cooking instructions together.

As the application involves shared information, voice interactions, recipe recommendations, and real-time collaboration, several ethical considerations were identified throughout its design and development.

Our main priorities are **user privacy, informed consent, accessibility, fairness, physical safety, and responsible use of technology**.

---

## 1. User Privacy and Data Protection

### Ethical Concern

ktchn uses Firebase Realtime Database to synchronise information between group members, including names, cooking preferences, task assignments, and cooking progress.

Although this information is not necessarily highly sensitive, dietary requirements may reveal personal information about a user's health, religion, or lifestyle.

### Design Considerations

- Collect only information necessary for the cooking experience.
- Avoid requiring unnecessary personal details.
- Use room codes to organise group sessions rather than publicly displaying all users.
- Limit access to shared cooking information to the appropriate group members.
- Consider how cooking preferences and session information should be stored and deleted.

### Current Limitations and Future Improvements

The prototype uses Firebase for real-time synchronisation, but this alone does not guarantee that all information is securely protected.

Future development should review Firebase security rules, implement appropriate access controls, and establish clear data retention and deletion procedures.

---

## 2. Voice Recognition and User Consent

### Ethical Concern

ktchn includes a voice assistant that allows users to interact with cooking instructions without touching their devices.

However, microphone access introduces privacy concerns, as users may not fully understand when speech recognition is active or how their voice data is processed.

### Design Considerations

- Request microphone permission before using speech recognition.
- Provide a visible microphone control so users can recognise when voice interaction is activated.
- Allow users to navigate cooking instructions manually without relying on voice commands.
- Avoid collecting or storing voice recordings unnecessarily.
- Communicate the limitations of speech recognition clearly.

### Current Limitations and Future Improvements

Voice recognition is still experimental, particularly for timer commands and navigation between screens.

Future development should provide clearer listening indicators, explain whether speech is processed by external services, and improve the reliability of microphone activation.

---

## 3. Accessibility and Inclusive Design

### Ethical Concern

Users have different physical abilities, technical experience, language backgrounds, and levels of cooking knowledge.

An application that depends entirely on voice recognition or small touchscreen controls may exclude users with speech difficulties, hearing impairments, limited mobility, or different accents.

### Design Considerations

- Provide both voice and touchscreen interactions.
- Use clear labels and straightforward cooking instructions.
- Maintain readable text and appropriate colour contrast.
- Present tasks in smaller, manageable steps.
- Allow users to repeat instructions when needed.
- Consider users who are unfamiliar with cooking terminology.

### Current Limitations and Future Improvements

Although ktchn provides multiple interaction methods, accessibility has not been comprehensively evaluated.

Future improvements should include testing with users of different abilities, better support for speech recognition across accents, and further evaluation against WCAG accessibility guidelines.

---

## 4. Fairness in Task Assignment and Collaboration

### Ethical Concern

Collaborative cooking should encourage equal participation rather than placing most responsibilities on one group member.

Automatically or manually assigned tasks may create unfair workloads if differences in cooking experience, task difficulty, and physical ability are not considered.

### Design Considerations

- Make cooking responsibilities visible to all group members.
- Provide clear individual task instructions.
- Allow users to request help when they are struggling.
- Encourage group members to support each other.
- Consider cooking experience, task complexity, and individual preferences when dividing responsibilities.

### Current Limitations and Future Improvements

The current task assignment system supports shared responsibilities, but it does not guarantee that tasks are distributed fairly.

Future development could introduce more flexible task reassignment and consider each member's experience, available time, and preferred responsibilities.

---

## 5. Physical Safety in the Kitchen

### Ethical Concern

Unlike many digital applications, ktchn is intended to be used in a physical environment involving hot surfaces, sharp utensils, electrical appliances, and food preparation.

Poorly timed notifications, unclear instructions, or excessive screen interaction could distract users and increase the risk of accidents.

### Design Considerations

- Provide clear and concise cooking instructions.
- Reduce unnecessary interaction during active cooking.
- Use voice assistance to support hands-free interaction.
- Allow users to move through instructions at their own pace.
- Encourage communication when tasks involve shared equipment or limited kitchen space.
- Avoid presenting the application as a replacement for appropriate cooking knowledge and supervision.

### Current Limitations and Future Improvements

Voice-controlled timer commands are not yet fully functional, so users currently need to rely on manual timer controls.

Future development should improve timer reliability, provide clearer safety reminders, and test how users interact with the application in realistic cooking environments.

---

## 6. Dietary Requirements and Food Safety

### Ethical Concern

ktchn considers cooking preferences and dietary requirements when recommending meals.

Incorrect recommendations or incomplete ingredient information could create risks for users with food allergies, intolerances, or specific dietary restrictions.

### Design Considerations

- Allow users to specify relevant dietary preferences.
- Present recipe information clearly.
- Avoid assuming that a recommended recipe is automatically safe for every group member.
- Encourage users to verify ingredients and food labels.
- Recognise that recipe recommendations may not account for cross-contamination or ingredient substitutions.

### Current Limitations and Future Improvements

Recipe recommendations should not be treated as verified medical or allergy advice.

Future improvements could include clearer allergen warnings, ingredient verification, and stronger validation of dietary requirements.

---

## 7. Responsible Use of AI and Recipe Recommendations

### Ethical Concern

ktchn uses recipe recommendation functionality and an experimental cooking assistant to support users during meal planning and preparation.

AI-generated or externally sourced information may sometimes be inaccurate, unsuitable, or inconsistent with user preferences.

### Design Considerations

- Allow users to review recipes before selecting them.
- Present recommendations as suggestions rather than guaranteed suitable choices.
- Avoid encouraging users to follow potentially unsafe instructions without checking them.
- Support user decision-making rather than replacing it.
- Provide understandable explanations for recipe recommendations where possible.

### Current Limitations and Future Improvements

Future development should improve recommendation accuracy, validate cooking instructions, and introduce clearer error handling when AI-generated responses are unavailable or incorrect.

---

## 8. Social Interaction and Group Awareness

### Ethical Concern

ktchn's Group Progress feature allows members to see each other's task status and completion progress.

Although this improves coordination, it could also create pressure or embarrassment for users who work more slowly or have less cooking experience.

### Design Considerations

- Use progress tracking to support cooperation rather than competition.
- Avoid ranking group members by speed or productivity.
- Allow users to request assistance without negative judgement.
- Encourage shared responsibility and supportive communication.
- Present progress information in a neutral and constructive way.

The purpose of group awareness is to help users coordinate their work, not to monitor or criticise individual performance.

---

## 9. Shared Meal Feed and User-Generated Content

### Ethical Concern

The shared meal feed introduces additional considerations around consent, respectful communication, and the visibility of user-generated content.

Ratings, captions, comments, and member tags could potentially be used to embarrass or exclude other users.

### Design Considerations

- Encourage respectful comments and interactions.
- Consider consent before tagging other group members.
- Avoid exposing unnecessary personal information.
- Make it clear who can view shared meal posts.
- Consider how users could edit, remove, or report inappropriate content.

### Current Limitations and Future Improvements

As the feed is part of a university prototype, moderation and privacy controls would need further development before wider public use.

Future versions should include reporting, content removal, and clearer controls over post visibility.

---

## 10. Ethical Considerations During User Testing

Ethical responsibilities also apply to how the application is evaluated.

User testing should follow these principles:

- **Informed consent:** Participants should understand the purpose of the testing before agreeing to participate.
- **Voluntary participation:** Participants should be able to withdraw without negative consequences.
- **Privacy:** Personal information and feedback should not be shared unnecessarily.
- **Respect:** Participants should not be judged based on their cooking experience or technical ability.
- **Physical safety:** Any practical cooking tests should consider the risks associated with equipment, food preparation, and the kitchen environment.
- **Responsible reporting:** Evaluation findings should reflect participant feedback accurately rather than selectively presenting positive results.

These principles should guide both current evaluation activities and future testing.

---

## 11. Summary of Ethical Priorities

| Ethical Consideration | Design Response | Further Development |
|---|---|---|
| **Privacy and Security** | Shared cooking rooms and limited information collection | Firebase security review, access controls, and data deletion |
| **Voice Recognition** | Microphone controls and manual alternatives | Clearer consent and reliable listening behaviour |
| **Accessibility** | Step-by-step instructions and multiple interaction methods | Broader accessibility testing |
| **Fair Participation** | Visible responsibilities and help requests | More flexible and balanced task assignment |
| **Kitchen Safety** | Simplified cooking instructions and timer controls | Improved hands-free reliability and safety testing |
| **Dietary Safety** | Dietary preferences in meal recommendations | Allergen verification and clearer warnings |
| **Responsible AI** | User-controlled recipe selection | Better recommendation accuracy and validation |
| **Group Awareness** | Shared progress and assistance features | Reduce pressure and improve supportive feedback |
| **Shared Meal Feed** | Group-oriented sharing and interactions | Consent, moderation, and privacy controls |

---

## Conclusion

Ethical considerations are an important part of ktchn because the application combines digital interaction with real-world collaborative cooking.

Our design aims to support cooperation, accessibility, user autonomy, and safety while reducing confusion during shared cooking activities.

Although the current prototype addresses several of these concerns through its interface and interaction design, further development is needed to strengthen privacy protection, voice recognition reliability, food safety, and accessibility.

By identifying these limitations, we can ensure that future improvements focus not only on adding functionality but also on creating a safer, fairer, and more inclusive collaborative cooking experience.