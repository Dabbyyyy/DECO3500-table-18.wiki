# 1. Project Overview

## Current Direction

Our project explores how social and mobile computing can support a group of friends who are physically together when preparing a shared meal.

The current concept focuses on friends joining the same cooking lobby, choosing one dish to prepare together, and dividing the recipe into different cooking tasks. Each participant receives their own task and instructions, while still being able to see the overall progress of the shared meal.

Rather than each person preparing a separate dish, everyone contributes to different parts of the same recipe. Once all tasks are completed, the different components come together as one finished meal for the group to eat together.

* * *

## 2. Research and Problem Refinement

### Initial Problem Space

Our initial problem space was broader and explored how food could help students living away from home connect socially and develop healthier habits.

Early concepts included:

* Shared meal planning
* Cooking together
* Healthy meal preparation
* Cultural food sharing
* Kitchen scheduling
* Shared dining

As our research progressed, we found that the strongest problems occurred during the actual collaborative cooking process rather than general scheduling or meal planning.

### Key Research Findings

Our thematic analysis identified several recurring problems:

* Cooking roles are often decided in the moment rather than before cooking starts.
* The person who knows the recipe best often ends up doing most of the work.
* Small kitchens and limited equipment can create crowding and timing problems.
* Following instructions on a phone can be difficult when users' hands are occupied or messy.
* Participants need better awareness of what other people are doing during the cooking process.
* Participants wanted clearer task division, progress tracking, and timing support.

These findings led us to narrow the design opportunity towards improving coordination while friends are physically cooking together.

### Refined Design Opportunity

Our current design opportunity focuses on:

> How might we support a group of friends preparing the same meal together by helping them divide tasks, coordinate their progress, follow individual instructions, and complete the meal collaboratively?

* * *

## 3. Concept Development

### Shared Cooking Experience

The current concept is designed around one shared cooking session.

A group of friends who are physically in the same place join the same cooking lobby and choose one dish to prepare together.

The selected recipe is divided into different cooking tasks. For example:

* One participant prepares the rice.
* One participant prepares the chicken.
* One participant prepares the vegetables.

Although each participant works on an individual task, all of the tasks contribute towards the same final dish.

The application supports the group by providing:

* A shared cooking lobby
* Friend invitations
* Meal selection
* Initial task assignment
* Task swapping
* Individual cooking instructions
* Hands-free voice interaction
* Shared group progress
* Timing prompts
* Opportunities to help other participants

When the cooking process is complete, the group shares and eats the finished meal together.

* * *

## 4. Prototype Evolution

### Low-Fidelity Prototype

An initial low-fidelity prototype was developed to explore the main interactions of the collaborative cooking experience.

The low-fidelity prototype explored:

* Kitchen layout considerations
* Personalised voice recognition
* Cooking lobby
* Meal selection and preferences
* Task claiming and swapping
* Individual cooking instructions
* Hands-free "Next step" interaction
* Helping other participants
* Shared group progress

The early prototype helped us understand how users might move from joining a cooking session to completing different parts of the same recipe.

It also revealed several interactions that needed to be simplified or changed.

### High-Fidelity Prototype

Following the low-fidelity prototype, a high-fidelity prototype was developed in Figma.

The current prototype further develops:

* Personalised cooking assistant
* Cooking lobby
* Nearby friend invitations
* Meal selection
* Automatic initial task assignment
* Mutual task swapping
* Individual cooking instructions
* Named-assistant voice commands
* Shared cooking progress
* Helping other participants

The high-fidelity prototype reflects the changes made after reviewing the earlier design and considering usability and technical feasibility.

* * *

## 5. Design Changes

Both the low-fidelity and high-fidelity prototypes led to several important changes to the original concept.

### Task Claiming → Task Assignment and Swapping

#### Original Design

The original prototype allowed participants to view the available cooking tasks and claim the task they wanted.

For example, if the shared meal contained rice, chicken, and vegetables, participants could choose which part they wanted to prepare.

#### Problem Identified

We became concerned that allowing everyone to choose their own task could create another decision-making problem.

Multiple users might want the same task, while other tasks could remain unclaimed. The group could also spend too much time deciding who should do what before the cooking process begins.

This would recreate the coordination problem identified during our user research.

#### Current Design

The system now provides an initial task assignment to each participant.

For example:

* Daniel → Rice
* Priya → Chicken
* Friend 3 → Vegetables

Participants are not permanently locked into their assigned tasks.

If two participants prefer each other's tasks, one participant can send a swap request. The task swap only happens when both participants agree.

This provides clear responsibilities from the beginning while still allowing users to have control over their cooking task.

* * *

### Personal Voice Recognition → Custom Assistant Name

#### Original Design

The original concept used personalised voice recognition.

Each participant would create a voice profile so that the application could learn and recognise the voice of its owner.

This was designed because several friends would be cooking in the same physical space, with each person using the application on their own device.

Users would then be able to say:

> "Next"

or

> "Next step"

to move through their cooking instructions without pressing a button.

#### Problem Identified

We realised that training the application to recognise each user's individual voice would introduce unnecessary technical complexity.

The shared kitchen environment also creates another problem because several users may be speaking at the same time.

However, hands-free interaction is still important because users may have wet, oily, or occupied hands while cooking.

#### Current Design

Instead of requiring the application to recognise its owner's voice, each user can give their own cooking assistant a custom name.

The assistant name acts as a wake phrase before a command.

For example, Daniel could name his assistant:

> Milo

Daniel would then say:

> "Milo, next!"

Another participant could name their assistant:

> Luna

They would say:

> "Luna, next!"

Each device listens for its own assistant name before responding to the following command.

The interaction therefore changes from:

**Recognise who is speaking → perform the command**

to:

**Recognise the assistant name → perform the command**

This allows multiple participants to use hands-free controls in the same kitchen without requiring the application to memorise and recognise each person's voice.

It also allows users to personalise their own cooking assistant.

* * *

### Basic Cooking Lobby → Map-Based Friend Invitation

#### Original Design

The original cooking lobby showed the participants who had already joined the cooking session.

However, the prototype did not clearly show how users would find and invite their friends into the lobby.

#### Current Design

The cooking lobby now includes a **+ button** for inviting friends.

When the user presses the + button, the application opens a map showing nearby users.

The purpose of this feature is not to connect users with strangers.

It helps users find friends who are physically nearby and invite them into the same cooking lobby.

The interaction is:

1. User enters or creates a cooking lobby.
2. User presses the **+ button**.
3. The nearby-user map opens.
4. The user finds their nearby friends.
5. The user sends an invitation.
6. Their friends accept and join the same cooking lobby.

This supports the main concept of friends who are already physically together joining one shared cooking session.

* * *

## 6. Current Interaction Flow

The current cooking experience follows this general flow:

1. A user creates or enters a cooking lobby.
2. The user presses the **+ button** to invite friends.
3. The application displays nearby friends on a map.
4. Friends are invited and join the same cooking lobby.
5. The group chooses one dish to cook together.
6. The recipe is divided into different cooking tasks.
7. The system gives each participant an initial task assignment.
8. Participants can request to swap tasks with another participant.
9. The swap occurs only if both participants agree.
10. Each participant receives instructions for their individual part of the recipe.
11. Each participant can give their cooking assistant a custom name.
12. During cooking, users can say their assistant's name followed by a command, such as **"Milo, next!"**, to move through their instructions without touching the phone.
13. The application updates the overall progress of the shared meal.
14. Participants can see how the other cooking tasks are progressing.
15. Participants who finish their own task can help another group member, begin cleaning, or prepare the table.
16. The different cooking components are completed and combined into the final dish.
17. The group eats the completed meal together.

* * *

## 7. Design Rationale

### Clear Task Division

Providing an initial task assignment reduces uncertainty before cooking begins.

Instead of requiring participants to negotiate every responsibility themselves, everyone immediately knows what they are responsible for.

### Flexible Task Swapping

Although tasks are initially assigned, participants still have control.

Mutual task swapping allows users to change responsibilities when both participants agree without removing the structure provided by the initial assignment.

### Individual Cooking Guidance

Each participant receives instructions specifically related to their own task.

This helps less experienced cooks participate without depending constantly on the person who knows the recipe best.

### Named Cooking Assistants

Custom assistant names allow several devices to use voice interaction within the same kitchen.

Users can move through their cooking instructions without touching their phones while reducing the possibility of another participant accidentally triggering their device.

### Shared Group Progress

Participants can see how the overall meal is progressing rather than only seeing their own individual task.

This helps the group understand how the different parts of the recipe are coming together.

### Friend-Based Cooking Lobby

The lobby is designed for friends who are physically together rather than strangers.

The nearby-user map supports inviting those friends into the same session before they begin preparing the shared dish.

### Supporting Social Interaction

The application is intended to support the cooking activity rather than replace communication between friends.

Technology provides structure when needed, while the main experience remains cooking, communicating, and eating together.

* * *

## 8. Current Limitations and Future Considerations

Several parts of the current concept still require further testing and refinement.

These include:

* Determining how nearby friends should be detected.
* Considering privacy when displaying nearby users on the map.
* Preventing unrelated users from appearing as available friends.
* Determining how initial cooking tasks should be assigned.
* Considering cooking experience when assigning tasks.
* Handling situations where a task swap is rejected.
* Preventing two participants in the same lobby from choosing the same assistant name.
* Testing how reliably named voice commands work when several people are speaking.
* Considering different kitchen layouts and limited equipment.
* Determining which interactions will be fully functional and which will be simulated in the prototype.

These areas can be explored further through prototype evaluation and user testing.

* * *

## 9. Current Design Direction

The current design focuses on supporting a group of friends who are physically together and want to prepare one shared meal.

The application provides structure through:

* Nearby friend invitations
* Shared cooking lobbies
* One shared meal selection
* Initial task assignment
* Mutual task swapping
* Individual cooking instructions
* Custom named cooking assistants
* Hands-free voice commands
* Shared cooking progress
* Timing support
* Opportunities to help other participants

The overall goal is to make collaborative cooking easier to coordinate while keeping the activity social.

Rather than one experienced person managing the entire cooking process, the application helps divide the shared recipe so that everyone can contribute towards preparing the meal together and then share the completed meal afterwards.